# トランザクション設計

## 1. 対象機能

| No. | 機能ID | 機能名 | 概要 |
| --- | --- | --- | --- |
| 1 | FR-01 | アカウント登録 | 新規アカウントの作成と同時に、初期設定（確認モード: AUTO）およびメイン日記帳を自動作成する。 |
| 2 | FR-02 | ログイン（利用日時更新） | 認証成功時に `users.last_used_at` を更新し、管理者くんの台詞判定（3日以上経過等）に利用する。 |
| 3 | FR-07 | 画像添付（アップロード・削除） | 外部ストレージへのファイル保存・削除と `attachments` テーブルの状態管理（再試行含む）を整合させる。 |
| 4 | FR-08 | メモ作成・編集（自動保存） | メモ本文の保存と楽観ロック（`version`）による競合検知を行う。 |
| 5 | FR-10 | メモのゴミ箱・復元／完全削除 | ゴミ箱からの復元（永続化）および物理削除（関連タグ・添付画像の非同期削除連携含む）を行う。 |
| 6 | FR-11 | 自動削除メモ（カウント開始・解除） | 編集画面離脱時のカウント開始・更新、および自動削除解除による永続メモ化を行う。 |
| 7 | FR-12 | 自動削除前の確認 | 期限切れメモに対する「残す（永続化）」「消す（ゴミ箱移動）」の一括・個別回答および状態更新を反映する。 |
| 8 | FR-13 | 確認モード切り替え | 全体設定（`user_settings`）の更新と、CONFIRM→AUTO変更時の期限切れ自動削除メモのゴミ箱移動を行う。 |
| 9 | FR-15 | タグ分類 | メモへのタグ紐付けの追加・変更（差分更新）、およびタグ自体の削除を行う。 |
| 10 | FR-17 | 日記作成・編集（自動保存） | 日記記事の保存（削除済みガード・複合FK整合）と同時に、JST基準の記録日・当月報酬・過去アーカイブの解放判定と登録を行う。 |
| 11 | FR-18 | 日記の手動削除 | サブ日記（`book_type = 'SUB'`）の論理削除時に、所属する未削除記事も一括でゴミ箱へ移動する。 |
| 12 | FR-19 | 日記のゴミ箱・復元／完全削除 | サブ日記の復元（`deleted_with_book = TRUE` の記事のみ復元）および物理削除（添付画像の非同期削除連携含む）を行う。 |
| 13 | FR-27 | 古紙の一括削除 | 対象ユーザーの投稿済み古紙レコードを全件物理削除する。 |

---

## 2. 処理の流れ

### 2-1. FR-01：アカウント登録

1. パスワードのハッシュ化を行う（ハッシュ化はDBトランザクション外で実施）。
2. DBトランザクションを開始し、入力されたメールアドレスの重複チェックを行う。
3. `users` テーブルにユーザー情報を登録する。
4. 発行された `user_id` を用いて、`user_settings` テーブルに初期設定（`auto_delete_confirmation_mode = 'AUTO'`）を登録する。
5. 同じ `user_id` で、`diary_books` テーブルにメイン日記（`book_type = 'MAIN'`）を登録する。
6. 各INSERTが成功した場合にCOMMITする。
7. 認証セッション（ログイン状態）を発行し、メモ側ホーム画面へ遷移する。

※メールアドレスの重複チェックは事前確認として実施するが、同時登録による競合を防ぐため、`users` テーブルのメールアドレスにはDB側のUNIQUE制約を必須とする。最終的な重複判定はDBのUNIQUE制約で保証し、制約違反時は409 Conflictを返却する。

### 2-2. FR-02：ログイン（利用日時更新）

1. 認証処理（パスワード照合）を完了させる（失敗時はDB更新を行わず認証エラーを返却）。
2. 認証成功後、対象 `user_id` の `users.last_used_at` を現在時刻（UTC/TIMESTAMPTZ基準、表示・判定はJST変換）へ更新する。
3. 更新前の `last_used_at` を用いて、管理者くんの台詞表示条件（初回／3日以上経過／通常）をアプリ側で判定し、セッションを発行する。

### 2-3. FR-07：画像添付（アップロード・削除）

- **【アップロード時】**
  1. ファイル形式・容量（10MB上限）・枚数上限（4枚上限：ゴミ箱内・削除待ちを含む紐づき件数で判定）を検証し、HEICの場合はJPEGへ変換する。
  2. 外部ストレージへ画像ファイルを保存する。
  3. 親レコード（`memos` または `diary_entries`）を行ロック（`FOR UPDATE`）して枚数上限を再確認し、`attachments` へメタデータ（`file_delete_status = 'ACTIVE'`）をINSERTする。

- **【画像個別削除時】**
  1. `attachments` の対象レコードを `file_delete_status = 'PENDING'`、`delete_requested_at = NOW()` にUPDATEする。
  2. トランザクション外（非同期ワーカー）で外部ストレージ上のファイルを削除する。
  3. 削除成功後、`attachments` レコードを物理削除する。失敗時は `file_delete_status = 'FAILED'`、`delete_retry_count = delete_retry_count + 1`、`next_delete_retry_at` を設定して再試行対象とする。

### 2-4. FR-08：メモ作成・編集（自動保存）

1. クライアントから送信されたメモ内容と、編集開始時点（または直前保存時）の `version`（バージョン情報）を受け取る。
2. 既存メモの更新時は、`memo_id`、`user_id`、`deleted_at IS NULL`、`version` を条件に更新を実行する。同時に `version = version + 1` としてバージョンを更新する。
3. 更新件数が0件の場合、他端末による更新（競合）または削除済みかを判定する。
4. 新規作成時は `memos` テーブルへINSERTする（`version` はDB側のデフォルト値 `0` を使用する）。

※楽観ロックには `version BIGINT NOT NULL DEFAULT 0` の専用カラムを使用する。`updated_at` は更新日時の管理に使用し、競合判定には使用しない。

### 2-5. FR-10：メモのゴミ箱・復元／完全削除

- **【復元時】**
  1. 対象メモ（`deleted_at IS NOT NULL` かつ保存期限内）を取得する。
  2. `deleted_at`、`trash_expires_at` をNULLにし、`memo_type = 'PERMANENT'`、自動削除関連カラム（`auto_delete_days`、`countdown_started_at`、`delete_expires_at`、`confirmation_mode`）をNULLクリア、`confirmation_status = 'NOT_REQUIRED'` に更新する。

- **【完全削除（物理削除）時】**
  1. 対象メモに紐づく `attachments` の状態を確認する。
  2. 削除未完了の添付画像（`file_delete_status IN ('ACTIVE', 'PENDING', 'FAILED')`）が存在する場合、外部ストレージ削除要求として `file_delete_status = 'PENDING'`、`delete_requested_at = NOW()` に更新し、物理削除は保留する。
  3. 削除未完了の `attachments` レコードが存在しない（ストレージ削除完了後に `attachments` 行が削除済みである）メモのみ、`memo_tags` と `memos` を物理削除する。

### 2-6. FR-11：自動削除メモ（カウント開始・更新・解除）

- **【カウント開始・更新時】**
  1. 自動削除が有効な状態でメモの編集画面を離れた時点を、カウント開始時刻とする。
  2. 編集画面の離脱を検知できない場合は、最後の保存完了時刻をカウント開始時刻とする。
  3. 対象メモ（`user_id`、`deleted_at IS NULL`）について、`memo_type = 'AUTO_DELETE'`、`auto_delete_days`（1または3）、`countdown_started_at`、`delete_expires_at`、`confirmation_status = 'NOT_REQUIRED'` を更新する。
  4. 既に自動削除が設定されているメモを再編集した場合も、編集画面を離れた時点を新たなカウント開始時刻とし、削除期限を再計算する。
  5. 削除期限は、カウント開始時刻に設定期間（24時間または72時間）を加算して算出する。なお、設定期間を変更する場合は、一度自動削除を解除してから再設定する。

- **【自動削除解除時】**
  1. `memo_type = 'PERMANENT'` に戻し、`auto_delete_days`、`countdown_started_at`、`delete_expires_at` をNULLクリアし、`confirmation_status = 'NOT_REQUIRED'` に更新する。

### 2-7. FR-12：自動削除前の確認

1. ユーザーが「残す」「消す」を選択した対象メモIDリストを受け取る。
2. 対象 `memos` を主キー昇順で `SELECT ... FOR UPDATE` によりロックし、現在の `deleted_at` および `delete_expires_at` を確認する。
3. 「残す」選択メモ：`memo_type = 'PERMANENT'`、自動削除関連カラム（`auto_delete_days`、`countdown_started_at`、`delete_expires_at`、`confirmation_mode`）をNULLクリア、`confirmation_status = 'CONFIRMED_KEEP'` に更新する。ゴミ箱移動済み（`deleted_at IS NOT NULL`）の場合は `deleted_at = NULL`、`trash_expires_at = NULL` も同時に戻す。
4. 「消す」選択メモ：未削除（`deleted_at IS NULL`）の場合は `deleted_at = NOW()`、`trash_expires_at = NOW() + 30日`、`confirmation_status = 'CONFIRMED_DELETE'` に更新する。既にゴミ箱移動済みの場合は `confirmation_status = 'CONFIRMED_DELETE'` の整合のみ確認し、重複移動は行わない。

### 2-8. FR-13：確認モード切り替え

1. `user_settings` の `auto_delete_confirmation_mode` を更新する（メモ個別の `memos.confirmation_mode` は参照・適用しない）。
2. `CONFIRM` から `AUTO` へ変更された場合、当該ユーザーの回答待ち（`memo_type = 'AUTO_DELETE'`、`delete_expires_at <= NOW()`、`deleted_at IS NULL`）のメモを主キー昇順でロックし、ゴミ箱へ移動する（`deleted_at = NOW()`、`trash_expires_at = NOW() + 30日`）。

### 2-9. FR-15：タグ分類（メモへの紐付け更新／タグ削除）

- **【メモのタグ紐付け更新】**
  1. 対象メモの所有権（`user_id`）を確認する。
  2. `memo_tags` から外されたタグを削除し、追加されたタグをINSERTする（または該当 `memo_id` の関連を全削除して再INSERTする）。

- **【タグ削除】**
  1. 対象 `tag_id` に紐づく `memo_tags` レコードを削除する。
  2. `tags` から対象レコードを物理削除する。

### 2-10. FR-17：日記作成・編集（自動保存）

1. 対象ユーザーの `users` レコードを `SELECT ... FOR UPDATE` でロックし、ユーザー単位の排他制御を行う。
2. `diary_books` の所有権（`user_id`、`diary_book_id`）および未削除状態を確認する。
3. 新規作成時は `diary_entries` へINSERTする。更新時は `deleted_at IS NULL` および楽観ロック（`updated_at`）を条件にUPDATEする（ゴミ箱内記事・他ユーザー記事は更新不可）。
4. 新規作成時のみ、JST基準の当日日付（`(now() AT TIME ZONE 'Asia/Tokyo')::date`）で `diary_record_days` へ `ON CONFLICT DO NOTHING` で登録する。
5. 同一トランザクション内で、JST基準の当月範囲（月初日〜翌月初日未満）の `diary_record_days` 件数を集計する。
6. `diary_reward_contents` を参照し、到達した条件（1日・7日・15日）の未解放報酬を `diary_reward_unlocks` に `ON CONFLICT DO NOTHING` でINSERTする。
7. 記録日数が15日以上かつ未解放であれば、`diary_archive_unlocks` に `ON CONFLICT DO NOTHING` でINSERTする。

※ユーザー単位の排他制御により、同一ユーザーの複数端末から同時に日記が作成された場合でも、記録日数の集計と報酬・アーカイブの解放判定が順番に実行されることを保証する。

### 2-11. FR-18：日記の手動削除（サブ日記削除）

1. 対象日記帳が `book_type = 'SUB'` かつ `deleted_at IS NULL` であることを確認する（`MAIN` はアプリ層・DB境界ともに拒否）。
2. `diary_books` を論理削除（`deleted_at = NOW()`、`trash_expires_at = NOW() + 30日`）する。
3. 所属する `diary_entries` のうち `deleted_at IS NULL` の記事を一括で論理削除し、`deleted_with_book = TRUE` を設定する（個別削除済み記事は対象外）。

### 2-12. FR-19：日記のゴミ箱・復元／完全削除

- **【サブ日記の復元時】**
  1. `diary_books` の `deleted_at`、`trash_expires_at` をNULLに戻す。
  2. 所属する `diary_entries` のうち `deleted_with_book = TRUE` の記事のみ `deleted_at = NULL`、`trash_expires_at = NULL`、`deleted_with_book = FALSE` に戻す。

- **【完全削除（物理削除）時】**
  1. 対象記事（サブ日記の場合は配下全記事）に紐づく `attachments` の状態を確認する。
  2. 削除未完了の添付画像（`file_delete_status IN ('ACTIVE', 'PENDING', 'FAILED')`）が存在する場合、`file_delete_status = 'PENDING'`、`delete_requested_at = NOW()` に更新し、物理削除は保留する。
  3. 削除未完了の `attachments` レコードが存在しない記事のみ `diary_entries` を物理削除し、配下記事がなくなったサブ日記を `diary_books` から物理削除する。

### 2-13. FR-27：古紙の一括削除

1. 認証済みユーザーの `user_id` を条件に、`discarded_papers` テーブルから全レコードを一括で物理削除する。

---

## 3. トランザクション設計

| 機能ID | 開始地点 | 更新対象 | 成功時 | DB Rollback条件 | 業務／HTTPエラー返却 |
| --- | --- | --- | --- | --- | --- |
| FR-01 | パスワードハッシュ化完了後、メールアドレス重複チェック直前 | `users`、`user_settings`、`diary_books`（各INSERT） | COMMITし、認証セッションを発行。 | DBエラー、一意制約違反、例外発生時。 | 409 Conflict（メール重複） / 500 Internal Server Error |
| FR-02 | 認証成功後の `last_used_at` 更新直前 | `users`（UPDATE: `last_used_at`） | COMMITし、台詞判定結果とセッションを返却。 | DBエラー、例外発生時。 | 401 Unauthorized（認証失敗時はDB未更新） / 500 |
| FR-07 | 外部ストレージI/O外・親行ロック後の `attachments` 操作直前 | `attachments`（INSERT / UPDATE / DELETE） | COMMIT。アップロード失敗時は補償として外部ストレージの孤児ファイルを削除。 | DBエラー、制約違反、例外発生時（削除失敗時は別TXで `FAILED` 更新）。 | 400 Bad Request（形式・容量・4枚上限超過） / 500 |
| FR-08 | `memos` へのINSERTまたはUPDATE実行直前 | `memos`（INSERT / UPDATE） | COMMITし、最新の `version` を返却。 | DBエラー、例外発生時。 | 409 Conflict（競合） / 404 Not Found（削除済み等） |
| FR-10 | 復元または物理削除のDB更新開始直前 | 復元：`memos`（UPDATE）<br>完全削除（未完了画像あり）：`attachments`（UPDATE）<br>完全削除（完了済・画像なし）：`memo_tags`、`memos`（DELETE） | COMMIT。画像削除要求時は非同期ワーカーで削除実行。 | DBエラー、外部キー制約違反、例外発生時。 | 404 Not Found / 409 Conflict（画像削除待ちで物理削除不可） |
| FR-11 | カウント開始・更新または解除のDB更新直前 | `memos`（UPDATE: 種別・期限・状態） | COMMITし、更新後状態を返却。 | DBエラー、例外発生時。 | 400 Bad Request / 404 Not Found |
| FR-12 | 対象メモの行ロック取得直前 | `memos`（UPDATE: 永続化/論理削除、`confirmation_status`） | 全対象メモ反映後にCOMMITし、確認画面を閉じる。 | 一部でもDBエラー・例外が発生した場合。 | 409 Conflict / 500 Internal Server Error |
| FR-13 | `user_settings` 更新開始直前 | `user_settings`（UPDATE）、`memos`（UPDATE ※CONFIRM→AUTO時のみ） | COMMITし、設定変更完了を返却。 | DBエラー、例外発生時。 | 400 Bad Request / 500 Internal Server Error |
| FR-15 | `memo_tags` / `tags` 更新開始直前 | 紐付け：`memo_tags`（DELETE/INSERT）<br>削除：`memo_tags`、`tags`（DELETE） | COMMIT。 | 複合FK違反、DBエラー、例外発生時。 | 400 Bad Request / 404 Not Found |
| FR-17 | 対象ユーザーの `users` 行ロック取得直前 | `users`（SELECT FOR UPDATE）、`diary_entries`（INSERT/UPDATE）、`diary_record_days`、`diary_reward_unlocks`、`diary_archive_unlocks`（INSERT） | COMMITし、新規解放された報酬・アーカイブ情報を返却。 | DBエラー、制約違反、例外発生時。 | 409 Conflict（競合） / 403 Forbidden（対象外日記帳） |
| FR-18 | サブ日記の論理削除開始直前 | `diary_books`（UPDATE）、`diary_entries`（UPDATE） | COMMIT。 | DBエラー、例外発生時。 | 400 Bad Request（MAIN削除不可） / 404 Not Found |
| FR-19 | 復元または完全削除のDB更新開始直前 | 復元：`diary_books`、`diary_entries`（UPDATE）<br>完全削除（未完了画像あり）：`attachments`（UPDATE）<br>完全削除（完了済・画像なし）：`diary_entries`、`diary_books`（DELETE） | COMMIT。 | DBエラー、外部キー制約違反、例外発生時。 | 404 Not Found / 409 Conflict（画像削除待ちで物理削除不可） |
| FR-27 | `discarded_papers` DELETE実行直前 | `discarded_papers`（DELETE） | COMMITし、削除完了を返却。 | DBエラー、例外発生時。 | 500 Internal Server Error |

---

## 4. 処理フロー

- **FR-01**：`パスワードハッシュ化(TX外)` → `[BEGIN]` → `メールアドレス重複チェック` → `users INSERT` → `user_settings INSERT` → `diary_books(MAIN) INSERT` → `[COMMIT]` → `セッション発行`（※例外時：`[ROLLBACK]`、UNIQUE制約違反時：409 Conflict）
- **FR-02**：`認証検証` → `[BEGIN]` → `users UPDATE(last_used_at)` → `[COMMIT]` → `台詞判定/セッション発行`（※例外時：`[ROLLBACK]`）
- **FR-07（UP）**：`検証/HEIC変換` → `外部ストレージPUT` → `[BEGIN]` → `親行FOR UPDATE` → `枚数確認` → `attachments INSERT` → `[COMMIT]`（※DB失敗時：`[ROLLBACK]` + `外部ストレージDELETE`）
- **FR-07（DEL）**：`[BEGIN]` → `attachments UPDATE(PENDING)` → `[COMMIT]` → `非同期ストレージDELETE` → (成功) `attachments DELETE` / (失敗) `FAILED・リトライ更新`
- **FR-08**：`[BEGIN]` → `memos UPDATE(id, user_id, deleted_at IS NULL, version)` → `version = version + 1` → `件数確認` → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-10**：`[BEGIN]` → `未完了attachments確認` → (あり) `attachments UPDATE(PENDING)` / (なし) `memo_tags DELETE` → `memos DELETE` → `[COMMIT]`（※復元は `memos UPDATE`）
- **FR-11**：`[BEGIN]` → `memos UPDATE(AUTO_DELETE/PERMANENT設定)` → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-12**：`[BEGIN]` → `対象memos FOR UPDATE(PK昇順)` → `残す/消す分岐UPDATE(confirmation_status含む)` → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-13**：`[BEGIN]` → `user_settings UPDATE` → (CONFIRM→AUTO時) `期限切れ自動削除memosを一括UPDATE` → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-15**：`[BEGIN]` → `memo_tags DELETE` → `memo_tags INSERT`（または `tags DELETE`） → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-17**：`[BEGIN]` → `users FOR UPDATE(ユーザー単位の排他制御)` → `diary_books所有権・削除状態確認` → `diary_entries INSERT/UPDATE(deleted_at IS NULL)` → (新規時) `diary_record_days INSERT(JST当日, ON CONFLICT DO NOTHING)` → `JST当月件数SELECT` → (条件達成時) `diary_reward_unlocks INSERT` → (15日達成時) `diary_archive_unlocks INSERT` → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-18**：`[BEGIN]` → `diary_books(SUB) UPDATE(論理削除)` → `配下未削除diary_entriesを一括UPDATE(deleted_with_book=TRUE)` → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-19**：`[BEGIN]` → `diary_books UPDATE(復元)` → `deleted_with_book=TRUEのdiary_entries UPDATE(復元)` → `[COMMIT]`（※完全削除はFR-10準拠）
- **FR-27**：`[BEGIN]` → `discarded_papers DELETE (WHERE user_id = ?)` → `[COMMIT]`（※例外時：`[ROLLBACK]`）

---

## 5. 考慮事項・補足

1. **トランザクション分離レベル**
   - PostgreSQLのデフォルトである `READ COMMITTED` を基本とし、競合が起きやすい処理は楽観ロック（`version`）または行ロック（`SELECT ... FOR UPDATE`）で補完する。

2. **デッドロック防止・ロック順序統一**
   - ロック取得順序は `users` / `diary_books` → `memos` / `diary_entries` → `memo_tags` / `attachments` とし、同一テーブル内の複数行は主キー（`memo_id` / `diary_entry_id` / `attachment_id`）昇順で取得する。期限切れ削除バッチも同じ順序に従う。

3. **外部リソースとの分離**
   - パスワードハッシュ化、HEIC→JPEG変換、外部ストレージI/OはDBトランザクション外で実行し、ロック保持時間を短縮する。

4. **添付画像の状態管理・枚数上限**
   - 物理削除完了時に `attachments` 行を削除する運用を前提とし、完全削除可否は「`file_delete_status IN ('ACTIVE', 'PENDING', 'FAILED')` のレコードが存在しないこと」で判定する。
   - 添付上限4枚はゴミ箱内・削除待ち（`PENDING`/`FAILED`）を含めた紐づき件数でカウントする。

5. **JST基準の月次集計境界**
   - 記録日・当月集計はサーバーTZに依存せず、JST基準の月初〜翌月初日未満（例：`record_date >= date_trunc('month', (now() AT TIME ZONE 'Asia/Tokyo'))::date AND record_date < (date_trunc('month', (now() AT TIME ZONE 'Asia/Tokyo')) + interval '1 month')::date`）で算出する。

6. **冪等性の担保と全体設定の優先**
   - `diary_record_days`、`diary_reward_unlocks`、`diary_archive_unlocks` のINSERTは `ON CONFLICT DO NOTHING` を用いる。
   - 確認モードは `user_settings.auto_delete_confirmation_mode` の全体設定のみを適用し、`memos.confirmation_mode` は参照しない。

7. **物理削除バッチ（期限切れ処理）**
   - 30日経過したゴミ箱データや24時間経過した古紙の自動削除バッチも、添付画像の `PENDING` 更新 → ストレージ削除 → `attachments` 行削除 → 親レコード物理削除の2段階フローを踏む。

8. **Spring Bootトランザクション管理方針**
   - Service層の `public` メソッドを基本境界とし、`@Transactional(rollbackFor = Exception.class)` を付与する（既定の `Propagation.REQUIRED` を使用）。
   - パスワードハッシュ化、HEIC→JPEG変換、外部ストレージI/Oはトランザクション外のコンポーネントへ分離し、DB接続・ロックの長期保持を防ぐ。
   - ストレージ削除失敗時の `FAILED` 記録やリトライ回数更新、監査ログなど親TXの成否と切り離したい更新は別Serviceへ分離し、`Propagation.REQUIRES_NEW` を適用する。
   - 同一クラス内の `private` / 内部メソッド呼び出しによるAOPプロキシバイパスを避けるため、トランザクション境界を跨ぐ処理は別Beanへ委譲する。
   - 楽観ロック競合（`ObjectOptimisticLockingFailureException` 等）や業務例外はロールバック対象を整理したうえで、ControllerAdviceでHTTPステータス（409/403/404等）へマッピングする。
