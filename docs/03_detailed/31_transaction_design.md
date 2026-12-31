# トランザクション設計

## 1. 対象機能

| No. | 機能ID | 機能名 | 概要 |
| --- | --- | --- | --- |
| 1 | FR-01 | アカウント登録 | 新規アカウントの作成と同時に、初期設定（確認モード: AUTO）およびメイン日記帳を自動作成する。 |
| 2 | FR-02 | ログイン（利用日時更新） | 認証成功時に `users.last_login_at` を更新し、管理者くんの台詞判定（3日以上経過等）に利用する。 |
| 3 | FR-07 | 画像添付（アップロード・削除） | `uploads/images/` へのファイル保存・削除と `attachments` テーブルの状態管理（再試行含む・TX開始地点と検証順序の整合）を行う。 |
| 4 | FR-08 | メモ作成・編集（自動保存） | API-008・009 のメモ保存（本体・自動削除設定・タグ関連付け/解除）を同一TXで処理し、楽観ロック（`version`）で競合検知を行う。 |
| 5 | FR-09 | メモの手動削除 | メモの論理削除時に削除日時・保存期限・削除理由（`MANUAL_DELETE`）を同一トランザクションで設定し、版番号整合を維持する。 |
| 6 | FR-10 | メモのゴミ箱・復元／完全削除 | `purge_requested_at` を用いた完全削除開始・復元整合性確保、ゴミ箱からの復元（永続化・`deletion_reason` クリア・版番号整合）および物理削除を行う。 |
| 7 | FR-11 | 自動削除メモ（カウント開始・解除・期限到達） | 編集画面離脱時のカウント開始・更新、自動削除解除による永続メモ化、および期限到達時の全体設定に応じた状態遷移を行う。 |
| 8 | FR-12 | 自動削除前の確認 | 対象メモID集合の一致確認・再検証のうえ、「残す」「消す」の回答確定および `deletion_reason`・`confirmation_status`・`purge_requested_at`・`version` に応じた状態遷移を行う。 |
| 9 | FR-13 | 確認モード切り替え | ユーザー設定行の先行ロック・更新と、`CONFIRM→AUTO` 変更時の期限切れ自動削除メモのゴミ箱移動（`AUTO_DELETE`）を行う。 |
| 10 | FR-15 | タグ分類 | メモへのタグ紐付けの追加・変更（メモ保存TX内または版番号整合を伴う更新）、およびタグ自体の削除を行う。 |
| 11 | FR-17 | 日記作成・編集（自動保存） | 日記記事の保存（JPA `@Version` による楽観ロック・削除済みガード・複合FK整合）を行い、新規作成時のみJST基準の記録日・報酬・アーカイブ解放判定を実行する。また、日記側ホーム表示時に未通知報酬の通知および通知済み状態の更新を行う。 |
| 12 | FR-18 | 日記の手動削除 | サブ日記（`book_type = 'SUB'`）およびメイン・サブ日記記事単体の論理削除（`deleted_with_book` 制御）を行う。 |
| 13 | FR-19 | 日記のゴミ箱・復元／完全削除 | サブ日記およびメイン・サブ日記記事単体の復元・完全削除を行う。サブ日記の完全削除時は、`deleted_with_book` の値に関係なく配下の記事をすべて削除対象とし、`purge_requested_at` によって削除処理の開始・再開状態を管理する。 |
| 14 | FR-25 | 古紙の自動削除 | 投稿から24時間経過した古紙を `discarded_papers` から直接物理削除する。 |
| 15 | FR-27 | 古紙の一括削除 | 対象ユーザーの投稿済み古紙レコードのうち期限内のものを一括物理削除する（自動削除済みは対象外）。 |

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

**補足事項**

メールアドレスの重複チェックは事前確認として実施するが、同時登録による競合を防ぐため、`users` テーブルのメールアドレスにはDB側のUNIQUE制約を必須とする。最終的な重複判定はDBのUNIQUE制約で保証し、制約違反時は409 Conflictを返却する。

### 2-2. FR-02：ログイン（利用日時更新）

1. 認証処理（パスワード照合）を完了させる（失敗時はDB更新を行わず認証エラーを返却）。
2. 認証成功後、対象 `user_id` の `users.last_login_at` を現在時刻（UTC/TIMESTAMPTZ基準、表示・判定はJST変換）へ更新する。
3. 更新前の `last_login_at` を用いて、管理者くんの台詞表示条件（初回／3日以上経過／通常）をアプリ側で判定し、セッションを発行する。

### 2-3. FR-07：画像添付（アップロード・削除）

- **【アップロード時（API-044）】**
  - **DBトランザクション開始前**
    1. 添付先のメモまたは日記記事の所有者・状態を確認する。
    2. 画像の形式・実データを検証する。
    3. HEIC／HEIFの場合はJPEGへ変換する。
    4. 保存する画像の容量が10MB以下であることを確認する（HEIC／HEIFは変換後の容量で判定）。
    5. 画像ファイルをサーバー内の指定保存先（`uploads/images/` 配下：メモ `uploads/images/memo/`、メイン日記 `uploads/images/diary/`、サブ日記 `uploads/images/sub-diary/`）に保存する。
  - **DBトランザクション内**
    1. DBトランザクションを開始する。
    2. 添付先のメモまたは日記記事を行ロック（`FOR UPDATE`）する。
    3. 所有者・削除状態・期限・完全削除開始状態（`purge_requested_at`）を再確認する。
    4. 削除待ち（`PENDING`）・削除失敗中（`FAILED`）およびゴミ箱内の画像も含めて添付枚数を再確認する。
    5. 上限4枚を超えない場合のみ `attachments` へメタデータ（`file_delete_status = 'ACTIVE'`）をINSERTする。
    6. コミットする。
  - **DB登録失敗時**
    - DB更新をロールバックし、今回保存した画像ファイルのみを削除する。

- **【画像個別削除時（API-046）】**
  1. `attachments` の対象レコードを `file_delete_status = 'PENDING'`、`delete_requested_at = NOW()` にUPDATEする（添付先の `purge_requested_at` は設定しない）。
  2. トランザクション外（非同期ワーカー）で `uploads/images/` 配下のファイルを削除する。
  3. 削除成功後、`attachments` レコードを物理削除する。失敗時は `file_delete_status = 'FAILED'`、`delete_retry_count = delete_retry_count + 1`、`next_delete_retry_at` を設定して再試行対象とする。
  4. 画像単体削除時は添付先（`memos` / `diary_books` / `diary_entries`）を物理削除しない。

- **【画像削除完了後・サーバー再起動時】**
  1. 関連画像の削除完了後は、添付先に `purge_requested_at` が設定されており、かつ削除対象の関連画像が残っていない場合のみ添付先を物理削除する。
  2. サブ日記フォルダ（`diary_books`）の場合は、配下の記事をすべて物理削除した後にフォルダを物理削除する。配下の記事には、フォルダ削除時に一緒にゴミ箱へ移動した記事だけでなく、事前に個別削除されていた記事も含む。
  3. サーバー再起動後も `purge_requested_at` を参照し、未完了の完全削除処理を再開する。

### 2-4. FR-08：メモ作成・編集（自動保存）

1. クライアントから送信されたメモ内容・自動削除設定・タグ指定と、受信した `version`（`Long`）を受け取る。
2. API-008・009 による1回の保存要求に含まれる以下のDB更新を、**同一トランザクション**内で処理する（いずれかが失敗した場合は保存要求全体をロールバック）。
   - メモ本体の作成・更新（既存更新時は `memo_id`、`user_id`、`deleted_at IS NULL` を確認し、受信した `version` と取得したEntityの `version` を照合する）
   - 自動削除設定の更新
   - 指定されたタグの関連付け・解除（タグ付け替えのみの更新も含む）
   - `version` の更新（`version BIGINT NOT NULL DEFAULT 0` を使用し、JPAの `Long` 型 `@Version` で管理。アプリケーション側での手動加算と重複させない）
3. 照合後に他の更新が入った場合も保存時（コミット／FLUSH時）に競合を検知し、更新をロールバックして `409 Conflict` を返す。更新件数が0件の場合も競合または削除済みとして扱う。
4. 新規作成時は `memos` テーブルへINSERTする（`version` はDB側のデフォルト値 `0` を使用する）。
5. 成功時は最新の `version` を返却する。なお、編集画面離脱時の期限確定処理やタグ自体の削除など別操作は個別のトランザクションでよい。

※楽観ロックには `version BIGINT NOT NULL DEFAULT 0`（JPA `@Version`）を使用する。`updated_at` は更新日時の管理に使用し、競合判定には使用しない。

### 2-5. FR-09：メモの手動削除

1. 対象メモの所有権・未削除状態（`deleted_at IS NULL`）および送信された `version`（古い編集要求の検出用）を確認する。
2. 同一トランザクション内で `deleted_at = NOW()`、`trash_expires_at = NOW() + 30日`、`deletion_reason = 'MANUAL_DELETE'` を更新する。JPQL/SQLによる直接UPDATEを行う場合は `version = version + 1` を明示し、版番号の整合性を維持する。

### 2-6. FR-10：メモのゴミ箱・復元／完全削除

- **【復元時（個別復元・一括復元に共通）】**
  1. 対象メモを行ロック（`SELECT ... FOR UPDATE`）し、以下の条件を確認する。
     - ログインユーザー本人のデータである。
     - ゴミ箱に存在する（`deleted_at IS NOT NULL`）。
     - 保存期限内である（`trash_expires_at > NOW()`）。
     - `purge_requested_at IS NULL` である。
  2. 同一トランザクション内で以下を更新する（直接UPDATEの場合は `version = version + 1` を明示し、古い編集要求を検出できるようにする）。
     - `memo_type = 'PERMANENT'`
     - `deleted_at = NULL`
     - `trash_expires_at = NULL`
     - `deletion_reason = NULL`
     - `auto_delete_days = NULL`
     - `countdown_started_at = NULL`
     - `delete_expires_at = NULL`
     - `confirmation_status = 'NOT_REQUIRED'`

- **【完全削除（物理削除）開始時】**
  1. 対象メモを行ロック（`SELECT ... FOR UPDATE`）する。
  2. 所有者・削除状態を再確認し、既に復元されているデータ（`deleted_at IS NULL`）は削除対象から除外する。
  3. 同一トランザクション内で `purge_requested_at = NOW()` を設定する。
  4. 関連画像を削除待ち（`file_delete_status = 'PENDING'`、`delete_requested_at = NOW()`）に更新する。画像が存在しない場合は、同一トランザクション内で `memo_tags` と `memos` の物理削除を完了してよい。
  5. コミットする。画像削除完了後の添付先物理削除は 2-3 の手順に従う。

### 2-7. FR-11：自動削除メモ（カウント開始・更新・解除・期限到達）

- **【カウント開始・更新時】**
  1. 自動削除が有効な状態でメモの編集画面を離れた時点を、カウント開始時刻とする。
  2. 編集画面の離脱を検知できない場合や保存失敗時は、最後の保存完了時刻をカウント開始時刻とする（未決まとめ C-1 ①）。
  3. 対象メモ（`user_id`、`deleted_at IS NULL`）について、`memo_type = 'AUTO_DELETE'`、`auto_delete_days`（1または3）、`countdown_started_at`、`delete_expires_at`、`confirmation_status = 'NOT_REQUIRED'` を更新する（メモ保存TXに含まれない単独の期限確定処理は別TXで実行可能）。
  4. 既に自動削除期限が設定されているメモを再編集した場合、保存されている自動削除期限は更新しない。
  5. 削除期限は、カウント開始時刻に設定期間（24時間または72時間）を加算して算出する。なお、設定期間を変更する場合は、一度自動削除を解除してから再設定する。

- **【自動削除解除時】**
  1. `memo_type = 'PERMANENT'` に戻し、`auto_delete_days`、`countdown_started_at`、`delete_expires_at` をNULLクリアし、`confirmation_status = 'NOT_REQUIRED'` に更新する。

- **【期限到達時】**
  1. 競合防止のため、対象ユーザーの `user_settings` 行を先にロック（`SELECT ... FOR UPDATE`）し、期限切れ処理時点の `auto_delete_confirmation_mode` を取得する。
  2. `AUTO` の場合：対象メモを主キー昇順でロックし、同一トランザクション内で `deleted_at = NOW()`、`trash_expires_at = NOW() + 30日`、`deletion_reason = 'AUTO_DELETE'` を設定してゴミ箱へ移動する。
  3. `CONFIRM` の場合：対象メモを主キー昇順でロックし、`confirmation_status = 'PENDING'` を設定する（回答確定まで論理削除は行わない）。

### 2-8. FR-12：自動削除前の確認

1. 確認画面で提示した対象メモIDの集合と、ユーザーが「残す」「消す」を回答したメモIDの集合が一致することを確認する（不一致時は確定せずエラー返却。全件揃うまで完了扱いにしない：未決まとめ C-2 ①）。
2. 対象 `memos` を主キー昇順で `SELECT ... FOR UPDATE` によりロックし、所有者・最新の状態・`memo_type`・`confirmation_status`・`deletion_reason`・保持期限（`trash_expires_at`）・完全削除開始状態（`purge_requested_at`）を再確認する。
3. 「残す」選択メモ：再確認した状態に応じて以下のように処理する（更新時は `version` 整合／直接UPDATEの場合は `version = version + 1`）。
   - 回答待ち（`memo_type = 'AUTO_DELETE'`・`confirmation_status = 'PENDING'`・未削除）：`memo_type = 'PERMANENT'`、`auto_delete_days = NULL`、`countdown_started_at = NULL`、`delete_expires_at = NULL`、`deletion_reason = NULL`、`confirmation_status = 'CONFIRMED_KEEP'` に更新する。
   - `AUTO_DELETE` による削除済み（ゴミ箱存在・保存期限内・`purge_requested_at IS NULL`）：永続メモとして復元し、`memo_type = 'PERMANENT'`、`deleted_at = NULL`、`trash_expires_at = NULL`、`deletion_reason = NULL`、`auto_delete_days = NULL`、`countdown_started_at = NULL`、`delete_expires_at = NULL`、`confirmation_status = 'CONFIRMED_KEEP'` に更新する。
   - `MANUAL_DELETE` による削除済み：復元せず、削除済みである旨を通知する。
   - 完全削除済み・完全削除処理中（`purge_requested_at IS NOT NULL`）：復元しない（復元不可である旨を通知する）。
4. 「消す」選択メモ：再確認した最新状態に応じて以下のように処理する（未決まとめ C-2 ②）。
   - 回答待ち（`memo_type = 'AUTO_DELETE'`・`confirmation_status = 'PENDING'`・`deleted_at IS NULL`・`purge_requested_at IS NULL`）：同一トランザクション内で `deleted_at = NOW()`、`trash_expires_at = NOW() + 30日`、`deletion_reason = 'CONFIRM_DELETE'`、`confirmation_status = 'CONFIRMED_DELETE'`（直接UPDATE時は `version = version + 1`）に更新する。
   - 既に `AUTO_DELETE` によってゴミ箱へ移動済み（`deleted_at IS NOT NULL`・`deletion_reason = 'AUTO_DELETE'`・`purge_requested_at IS NULL`）：処理済みとして扱い、`deleted_at`、`trash_expires_at`、`deletion_reason` は変更しない。
   - 上記の新たなゴミ箱移動条件を満たさないメモ（別端末で回答確定済み、手動削除済み、完全削除済み・完全削除処理中など）：古い回答による状態の上書きは行わず、最新状態を維持する。

### 2-9. FR-13：確認モード切り替え

1. 競合防止のため、対象ユーザーの `user_settings` 行を先にロック（`SELECT ... FOR UPDATE`）し、`auto_delete_confirmation_mode` を更新する。
2. `CONFIRM` から `AUTO` へ変更された場合、当該ユーザーの回答待ち（`memo_type = 'AUTO_DELETE'`、`delete_expires_at <= NOW()`、`deleted_at IS NULL`）のメモを主キー昇順でロックし、同一トランザクション内で `deleted_at = NOW()`、`trash_expires_at = NOW() + 30日`、`deletion_reason = 'AUTO_DELETE'` を設定してゴミ箱へ移動する。

### 2-10. FR-15：タグ分類（メモへの紐付け更新／タグ削除）

- **【メモのタグ紐付け更新】**
  1. 対象メモの所有権（`user_id`）および受信した `version` を確認する（API-008・009 の保存要求に含まれる場合は 2-4 のメモ保存と同一トランザクションで処理する）。
  2. `memo_tags` から外されたタグを削除し、追加されたタグをINSERTする（または該当 `memo_id` の関連を全削除して再INSERTする）。タグ付け替えのみの更新でも `version` を更新し、古い編集要求による上書きを防止する。

- **【タグ削除】**
  1. 対象 `tag_id` に紐づく `memo_tags` レコードを削除する（別操作として個別トランザクションで実行可能）。
  2. `tags` から対象レコードを物理削除する。

### 2-11. FR-17：日記作成・編集（自動保存）

【日記保存時】

1. 対象ユーザーの `users` レコードを `SELECT ... FOR UPDATE` でロックし、ユーザー単位の排他制御を行う。
2. `diary_books` の所有権（`user_id`、`diary_book_id`）および未削除状態を確認する。
3. 新規作成時は `diary_entries` へINSERTする（`version` はDBデフォルト `0`）。更新時は `deleted_at IS NULL` を確認し、受信した `version` と取得したEntityの `version`（`Long` 型 `@Version`）を照合してUPDATEする（ゴミ箱内記事・他ユーザー記事は更新不可）。照合後の競合も保存時に検知し、ロールバックして `409 Conflict` を返し、成功時は最新 `version` を返却する。
4. **新規作成時のみ**、JST基準の当日日付（`(now() AT TIME ZONE 'Asia/Tokyo')::date`）で `diary_record_days` へ `ON CONFLICT DO NOTHING` で登録し、同一トランザクション内でJST基準の当月範囲の件数を集計して、`diary_reward_contents` に基づく報酬解放（`diary_reward_unlocks`）および15日以上のアーカイブ解放（`diary_archive_unlocks`）を判定・登録する。

報酬を解放する場合は、`diary_reward_unlocks` に `notified_at = NULL`（未通知状態）で登録する。日記保存時点では通知済みとして扱わず、通知済み状態への更新は行わない。

**既存記事の編集時は記事の更新のみとし、記録日数の加算・報酬解放・アーカイブ解放の判定は行わない。**

【日記側ホーム（SC-14）表示時の報酬通知】

1. SC-14の表示時に、ログインユーザー本人の `diary_reward_unlocks` から `notified_at IS NULL` の報酬を取得する。
2. 取得した未通知報酬を利用者に通知表示する。
3. **利用者への通知表示が完了した後**、日記保存とは別のDBトランザクションを開始し、通知対象の `diary_reward_unlocks` を通知済み状態に更新する（`notified_at = NOW()`）。
4. 更新時は `notified_at IS NULL` のレコードのみを対象とし、既に通知済みのレコードについては通知日時を上書きしない。
5. 通知済み状態への更新に失敗した場合は当該更新トランザクションのみをロールバックする。既に保存された日記記事および報酬の解放状態には影響を与えない。

※ユーザー単位の排他制御により、同一ユーザーの複数端末から同時に日記が作成された場合でも、記録日数の集計と報酬・アーカイブの解放判定が順番に実行されることを保証する。

### 2-12. FR-18：日記の手動削除（サブ日記削除・記事単体削除）

- **【サブ日記フォルダ削除】**
  1. 対象日記帳が `book_type = 'SUB'` かつ `deleted_at IS NULL` であることを確認する（`MAIN` はアプリ層・DB境界ともに拒否）。
  2. `diary_books` を論理削除（`deleted_at = NOW()`、`trash_expires_at = NOW() + 30日`）する。
  3. 所属する `diary_entries` のうち `deleted_at IS NULL` の記事を一括で論理削除し、`deleted_with_book = TRUE` を設定する（既に個別削除されている記事の `deleted_at`・`trash_expires_at`・`deleted_with_book` は変更しない）。

- **【日記記事単体削除（メイン日記・サブ日記共通）】**
  1. 対象記事の所有者および `deleted_at IS NULL` を確認する。
  2. `deleted_at = NOW()`、`trash_expires_at = NOW() + 30日`、`deleted_with_book = FALSE` を更新する。

### 2-13. FR-19：日記のゴミ箱・復元／完全削除

- **【サブ日記フォルダの復元時（個別復元・一括復元に共通）】**
  1. 対象 `diary_books` 行を `SELECT ... FOR UPDATE` でロックし、所有者・ゴミ箱存在・保存期限内・`purge_requested_at IS NULL` を確認する。
  2. 所属する `diary_entries` のうち `deleted_with_book = TRUE` の記事を主キー昇順でロックする。
  3. 対象記事の所有者・ゴミ箱存在（`deleted_at IS NOT NULL`）・保存期限内（`trash_expires_at > NOW()`）を確認し、`purge_requested_at IS NULL` であることを確認する。復元対象記事のいずれかに `purge_requested_at IS NOT NULL` が設定されている場合は、フォルダおよび配下記事の復元を行わず、トランザクションをロールバックして完全削除処理中である旨を返却する。
  4. 対象記事に紐づく `attachments` を主キー昇順でロックする。
  5. すべてのロック取得と状態確認が完了した後、`diary_books` の `deleted_at`、`trash_expires_at` をNULLに戻す。
  6. 所属する `diary_entries` のうち `deleted_with_book = TRUE` の記事のみ `deleted_at = NULL`、`trash_expires_at = NULL`、`deleted_with_book = FALSE` に戻す（個別削除済み記事は対象外）。

- **【日記記事単体の復元時（メイン日記・サブ日記共通）】**
  1. 親 `diary_books` 行を `SELECT ... FOR UPDATE` でロックし、所有者・未削除状態（`deleted_at IS NULL`）・`purge_requested_at IS NULL` を確認する。
  2. 対象 `diary_entries` 行を `SELECT ... FOR UPDATE` でロックし、所有者・ゴミ箱存在・保存期限内・`purge_requested_at IS NULL` を確認する。
  3. 対象記事に紐づく `attachments` を主キー昇順でロックする。
  4. すべてのロック取得と状態確認が完了した後、`deleted_at = NULL`、`trash_expires_at = NULL`、`deleted_with_book = FALSE` に更新する。

- **【完全削除（物理削除）開始時（フォルダ・記事単体共通）】**
  1. **サブ日記フォルダの場合**
     - 対象 `diary_books` 行を先にロックする。
     - 所有者・削除状態（`deleted_at IS NOT NULL`）を確認する。
     - 所属する `diary_entries` を `deleted_with_book` の値に関係なくすべて取得し、`diary_entry_id` の主キー昇順で行ロックする。
     - 個別削除済みの記事（`deleted_with_book = FALSE`）も含め、当該フォルダに所属するすべての記事を完全削除対象とする。
  2. **日記記事単体の場合**
     - 親 `diary_books` 行を先にロックする。
     - 続いて対象 `diary_entries` 行をロックする。
     - 他の記事は削除対象に含めない。
  3. ロック取得後、対象レコードの所有者・削除状態を再確認する。既に復元されているデータ（`deleted_at IS NULL`）は新たな完全削除対象から除外する。
  4. **`purge_requested_at` の設定・確認**
     - 新たに完全削除を開始する対象レコード（`purge_requested_at IS NULL`）には、同一トランザクション内で `purge_requested_at = NOW()` を設定する。
     - 既に `purge_requested_at IS NOT NULL` のレコードは、完全削除処理が開始済みであるため、既存の値を維持する。既存の削除開始日時を上書きしない。
     - フォルダ完全削除時は、配下の記事に既に `purge_requested_at` が設定されている場合も削除対象から除外せず、既存の完全削除処理を引き継いで完了させる。
  5. 対象記事およびフォルダに紐づく `attachments` を主キー昇順でロックする。
  6. 関連画像の削除状態を確認し、未削除の画像（`file_delete_status = 'ACTIVE'`）は削除待ち（`file_delete_status = 'PENDING'`、`delete_requested_at = NOW()`）に更新する。既に `PENDING` または `FAILED` の画像は既存の削除要求日時・再試行状態を維持し、重複して削除開始処理を初期化しない。
  7. 画像が存在しない、または関連画像の物理削除がすべて完了している場合は、同一トランザクション内で対象記事および関連データの物理削除を完了してよい。サブ日記フォルダの場合は、配下のすべての記事と関連データを物理削除した後にフォルダを物理削除する。
  8. コミットする。画像削除が必要な場合は、非同期ワーカーで削除を実行し、削除完了後に添付先の物理削除を行う。サーバー再起動後も既存の `purge_requested_at` を参照して未完了処理を再開する。

※サブ日記フォルダの完全削除では、配下の記事の `deleted_with_book` の値によって削除対象を限定しない。フォルダ削除時に一緒にゴミ箱へ移動した記事と、フォルダ削除前に個別削除されていた記事の両方を削除する。一方、サブ日記フォルダの復元では従来どおり `deleted_with_book = TRUE` の記事のみを復元する。

### 2-14. FR-25：古紙の自動削除

1. 投稿から24時間経過した古紙を対象に、`discarded_papers` から直接物理削除する（画像添付非対応のため 2-3 の2段階画像削除フローは適用しない）。

### 2-15. FR-27：古紙の一括削除

1. 認証済みユーザーの `user_id` を条件とし、削除期限未到達（自動削除済みでない）の `discarded_papers` レコードを一括で物理削除する（未決まとめ H-2 ①）。

---

## 3. トランザクション設計

| 機能ID | 開始地点 | 更新対象 | 成功時 | DB Rollback条件 | 業務／HTTPエラー返却 |
| --- | --- | --- | --- | --- | --- |
| FR-01 | パスワードハッシュ化完了後、メールアドレス重複チェック直前 | `users`、`user_settings`、`diary_books`（各INSERT） | COMMITし、認証セッションを発行。 | DBエラー、一意制約違反、例外発生時。 | 409 Conflict（メール重複） / 500 Internal Server Error |
| FR-02 | 認証成功後の `last_login_at` 更新直前 | `users`（UPDATE: `last_login_at`） | COMMITし、台詞判定結果とセッションを返却。 | DBエラー、例外発生時。 | 401 Unauthorized（認証失敗時はDB未更新） / 500 |
| FR-07 | アップロード：親行ロック直前（検証・HEIC変換・10MB判定・`uploads/images/` 保存後）<br>削除：`attachments` 更新直前 | `attachments`（INSERT / UPDATE / DELETE） | COMMIT。アップロード失敗時はロールバックし、今回保存した画像ファイルのみを削除。 | DBエラー、制約違反、4枚上限超過、例外発生時（削除失敗時は別TXで `FAILED` 更新）。 | 400 Bad Request（形式・容量・4枚上限超過） / 500 |
| FR-08 | `memos` 保存要求の開始直前（API-008・009） | `memos`（INSERT / UPDATE・`version`）、自動削除設定、`memo_tags`（DELETE/INSERT） | COMMITし、最新の `version` を返却。 | DBエラー、楽観ロック競合、タグ関連付け失敗、例外発生時。 | 409 Conflict（競合） / 404 Not Found（削除済み等） |
| FR-09 | 手動削除のDB更新開始直前 | `memos`（UPDATE: `deleted_at`、`trash_expires_at`、`deletion_reason = 'MANUAL_DELETE'`、版番号整合） | COMMIT。 | DBエラー、例外発生時。 | 404 Not Found / 409 Conflict（競合） |
| FR-10 | 対象行ロック取得直前 | 復元：`memos`（UPDATE: 永続化・`deletion_reason = NULL`・版番号整合）<br>完全削除開始：`memos`（UPDATE: `purge_requested_at`）、`attachments`（UPDATE: `PENDING`）または画像なし時 `memo_tags`/`memos`（DELETE） | COMMIT。画像削除要求時は非同期ワーカーで削除実行。 | DBエラー、外部キー制約違反、例外発生時。 | 404 Not Found / 409 Conflict（競合・完全削除中・復元不可） |
| FR-11 | カウント開始・更新・解除または期限到達処理のDB更新開始直前 | `user_settings`（SELECT FOR UPDATE ※期限到達時）、`memos`（UPDATE: 種別・期限・状態・`deletion_reason`） | COMMITし、更新後状態を返却。 | DBエラー、例外発生時。 | 400 Bad Request / 404 Not Found |
| FR-12 | 対象メモID集合の一致確認後、行ロック取得直前 | `memos`（UPDATE: 永続化/論理削除、`deletion_reason`、`confirmation_status`、版番号整合） | 全件回答が揃い全対象メモ反映後にCOMMITし、確認画面を閉じる。 | 一部でもDBエラー・競合・例外が発生した場合（全件未完了扱い）。 | 400 Bad Request（対象集合不一致） / 409 Conflict / 500 Internal Server Error |
| FR-13 | `user_settings` 行ロック取得直前 | `user_settings`（SELECT FOR UPDATE / UPDATE）、`memos`（UPDATE ※CONFIRM→AUTO時のみ、`deletion_reason = 'AUTO_DELETE'`） | COMMITし、設定変更完了を返却。 | DBエラー、例外発生時。 | 400 Bad Request / 500 Internal Server Error |
| FR-15 | `memo_tags` / `tags` 更新開始直前（メモ保存内はFR-08と同一TX） | 紐付け：`memo_tags`（DELETE/INSERT）・`memos`（`version` 更新）<br>削除：`memo_tags`、`tags`（DELETE） | COMMIT。 | 複合FK違反、楽観ロック競合、DBエラー、例外発生時。 | 400 Bad Request / 404 Not Found / 409 Conflict |
| FR-17 | 日記保存：対象ユーザーの `users` 行ロック取得直前<br>報酬通知：SC-14表示後、通知済み状態の更新直前 | 日記保存：`users`（SELECT FOR UPDATE）、`diary_entries`（INSERT/UPDATE・`version`）、新規時のみ `diary_record_days`・`diary_reward_unlocks`（INSERT：`notified_at = NULL`）・`diary_archive_unlocks`（INSERT）<br>報酬通知：`diary_reward_unlocks`（UPDATE：`notified_at IS NULL` のレコードのみ `notified_at = NOW()`） | 日記保存：COMMITし、最新 `version`（および新規作成時は解放された報酬・アーカイブ情報）を返却。<br>報酬通知：通知済み状態の更新をCOMMITする。 | 日記保存：DBエラー、楽観ロック競合、制約違反、例外発生時。<br>報酬通知：DBエラー、例外発生時（通知済み状態の更新のみロールバック）。 | 日記保存：409 Conflict（競合） / 403 Forbidden（対象外日記帳）<br>報酬通知：500 Internal Server Error（通知済み状態の更新失敗） |
| FR-18 | サブ日記または記事単体の論理削除開始直前 | `diary_books`（UPDATE）、`diary_entries`（UPDATE: `deleted_with_book` 制御） | COMMIT。 | DBエラー、例外発生時。 | 400 Bad Request（MAIN削除不可） / 404 Not Found |
| FR-19 | 対象行ロック取得直前 | 復元：`diary_books`、`diary_entries`（UPDATE）<br>完全削除開始：`diary_books` / `diary_entries`（UPDATE: `purge_requested_at`）、`attachments`（UPDATE: `PENDING`）および画像削除完了後の `diary_entries`・関連データ・`diary_books`（DELETE） | COMMIT。画像削除要求時は非同期ワーカーで削除実行。サブ日記フォルダの完全削除では、配下の全記事（`deleted_with_book` の値に関係なく）と関連画像の削除完了後にフォルダを物理削除する。 | DBエラー、外部キー制約違反、例外発生時。 | 404 Not Found / 409 Conflict（完全削除中・復元不可） |
| FR-25 | 古紙期限切れバッチのDELETE実行直前 | `discarded_papers`（DELETE: 24時間経過分） | COMMIT。 | DBエラー、例外発生時。 | 500 Internal Server Error |
| FR-27 | `discarded_papers` DELETE実行直前 | `discarded_papers`（DELETE: 期限内対象のみ） | COMMITし、削除完了を返却。 | DBエラー、例外発生時。 | 500 Internal Server Error |

---

## 4. 処理フロー

- **FR-01**：`パスワードハッシュ化(TX外)` → `[BEGIN]` → `メールアドレス重複チェック` → `users INSERT` → `user_settings INSERT` → `diary_books(MAIN) INSERT` → `[COMMIT]` → `セッション発行`（※例外時：`[ROLLBACK]`、UNIQUE制約違反時：409 Conflict）
- **FR-02**：`認証検証` → `[BEGIN]` → `users UPDATE(last_login_at)` → `[COMMIT]` → `台詞判定/セッション発行`（※例外時：`[ROLLBACK]`）
- **FR-07（UP）**：`添付先所有者・状態確認` → `形式・実データ検証` → `HEIC→JPEG変換` → `10MB以下判定` → `uploads/images/保存` → `[BEGIN]` → `親行FOR UPDATE` → `状態・purge再確認` → `枚数再確認(4枚上限)` → `attachments INSERT` → `[COMMIT]`（※DB失敗時：`[ROLLBACK]` + `今回保存ファイルのみ削除`）
- **FR-07（DEL）**：`[BEGIN]` → `attachments UPDATE(PENDING)` → `[COMMIT]` → `非同期uploads/images/削除` → (成功) `attachments DELETE` / (失敗) `FAILED・リトライ更新`（※添付先 `purge_requested_at` あり・残画像なし時のみ添付先物理削除）
- **FR-08**：`[BEGIN]` → `memos INSERT/UPDATE(@Version照合)` → `自動削除設定UPDATE` → `memo_tags差分更新(version更新含む)` → `[COMMIT]`（※競合・例外時：`[ROLLBACK]` / 409 Conflict）
- **FR-09**：`[BEGIN]` → `memos UPDATE(deleted_at, trash_expires_at, deletion_reason='MANUAL_DELETE', 版番号整合)` → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-10**：`[BEGIN]` → `memos FOR UPDATE` → (復元：`purge_requested_at IS NULL`・期限確認後 `memos UPDATE(版番号整合)` / 完全削除：`purge_requested_at` 設定 → 画像あり `attachments UPDATE(PENDING)`・なし `memo_tags/memos DELETE`) → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-11**：`[BEGIN]` → (期限到達時) `user_settings FOR UPDATE` → `AUTO/CONFIRM分岐` → `memos UPDATE(AUTO_DELETE/PERMANENT/PENDING/AUTO_DELETEゴミ箱移動)` → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-12**：`対象ID集合一致確認` → `[BEGIN]` → `対象memos FOR UPDATE(PK昇順)` → `状態・deletion_reason・保持期限・purge再確認` → `残す/消す分岐UPDATE(confirmation_status・版番号整合含む)` → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-13**：`[BEGIN]` → `user_settings FOR UPDATE & UPDATE` → (CONFIRM→AUTO時) `期限切れ自動削除memosを一括UPDATE(deletion_reason='AUTO_DELETE')` → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-15**：`[BEGIN]` → `memo_tags DELETE` → `memo_tags INSERT`・`memos version更新`（または別TXで `tags DELETE`） → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-17（日記保存）**：`[BEGIN]` → `users FOR UPDATE（ユーザー単位の排他制御）` → `diary_books所有権・削除状態確認` → `diary_entries INSERT/UPDATE（deleted_at IS NULL, @Version照合）` → （新規時のみ）`diary_record_days INSERT` → `JST当月件数SELECT` → `diary_reward_unlocks INSERT（notified_at = NULL）` → `diary_archive_unlocks INSERT` → `[COMMIT]`（※競合・例外時：`[ROLLBACK]` / 409 Conflict）
- **FR-17（報酬通知）**：`SC-14表示` → `本人の未通知報酬SELECT（notified_at IS NULL）` → `利用者へ通知表示` → `[BEGIN]` → `対象diary_reward_unlocks UPDATE（notified_at IS NULL の場合のみ notified_at = NOW()）` → `[COMMIT]`（※更新失敗時：通知済み状態の更新TXのみ `[ROLLBACK]`。日記保存・報酬解放状態には影響しない）
- **FR-18**：`[BEGIN]` → (フォルダ：`diary_books(SUB) UPDATE` → 未削除記事 `deleted_with_book=TRUE` / 単体：記事 `deleted_with_book=FALSE`) → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-19（フォルダ復元）**：`[BEGIN]` → `diary_books FOR UPDATE` → `deleted_with_book=TRUE の diary_entries FOR UPDATE(PK昇順)` → `attachments FOR UPDATE(PK昇順)` → `所有者・削除状態・保存期限・purge_requested_at再確認` → `diary_books復元` → `deleted_with_book=TRUE の diary_entriesのみ復元` → `[COMMIT]`（※復元対象記事に完全削除処理中のものが存在する場合：[ROLLBACK] / 409 Conflict）
- **FR-19（記事単体復元）**：`[BEGIN]` → `親diary_books FOR UPDATE` → `対象diary_entries FOR UPDATE` → `attachments FOR UPDATE(PK昇順)` → `所有者・削除状態・保存期限・purge_requested_at再確認` → `対象記事復元` → `[COMMIT]`（※例外時：[ROLLBACK]）
- **FR-19（フォルダ完全削除）**：`[BEGIN]` → `diary_books FOR UPDATE` → `削除対象となる配下の全diary_entries FOR UPDATE(PK昇順、deleted_with_bookによる絞り込みなし・復元済み記事は除外)` → `attachments FOR UPDATE(PK昇順)` → `所有者・削除状態再確認` → `未設定のpurge_requested_atのみ設定（既存値は維持）` → `ACTIVE画像をPENDINGへ更新（既存PENDING/FAILEDの状態・再試行情報は維持）` → `[COMMIT]` → （非同期ワーカー）`PENDING/FAILED画像の削除・attachments行削除` → `purge_requested_atが設定された配下記事と関連データの物理削除` → `配下の完全削除対象記事がすべて削除済みで、削除待ち画像が残っていない場合にdiary_books物理削除`（※画像削除未完了時は再試行し、サーバー再起動後も既存の `purge_requested_at` を参照して処理を再開する）
- **FR-19（記事単体完全削除）**：`[BEGIN]` → `親diary_books FOR UPDATE` → `対象diary_entries FOR UPDATE` → `attachments FOR UPDATE(PK昇順)` → `所有者・削除状態再確認` → `未設定のpurge_requested_atのみ設定（既存値は維持）` → `ACTIVE画像をPENDINGへ更新（既存PENDING/FAILEDの状態・再試行情報は維持）` → `[COMMIT]` → （非同期ワーカー）`PENDING/FAILED画像の削除・attachments行削除` → `対象diary_entriesと関連データの物理削除`（※画像削除未完了時は再試行し、サーバー再起動後も既存の `purge_requested_at` を参照して処理を再開する）
- **FR-25**：`[BEGIN]` → `discarded_papers DELETE (created_at <= NOW() - 24h)` → `[COMMIT]`（※例外時：`[ROLLBACK]`）
- **FR-27**：`[BEGIN]` → `discarded_papers DELETE (WHERE user_id = ? AND 期限内)` → `[COMMIT]`（※例外時：`[ROLLBACK]`）

---

## 5. 考慮事項・補足

1. **トランザクション分離レベル**
   - PostgreSQLのデフォルトである `READ COMMITTED` を基本とし、競合が起きやすい処理は楽観ロック（`version BIGINT NOT NULL DEFAULT 0` / JPA `Long` 型 `@Version`）または行ロック（`SELECT ... FOR UPDATE`）で補完する。

2. **デッドロック防止・ロック順序統一**
   - ロック取得順序は `user_settings` / `users` / `diary_books` → `memos` / `diary_entries` → `memo_tags` / `attachments` とし、同一テーブル内の複数行は主キー（`memo_id` / `diary_entry_id` / `attachment_id`）昇順で取得する。確認モード変更と期限切れ処理の競合を防ぐため、双方で同じ `user_settings` 行を先にロックしてから対象メモを処理する。期限切れ削除バッチも同じ順序に従う。
   - 日記関連の処理では、`diary_books` → `diary_entries` → `attachments` の順にロックを取得する。日記記事単体の復元・完全削除時も、メイン日記・サブ日記の区別なく親の `diary_books` を先にロックする。添付画像のロックが必要な場合は、対象の日記記事のロック取得後に行う。
   - サブ日記フォルダの完全削除時は、配下の全記事を `deleted_with_book` の値に関係なくロック対象とし、`diary_entry_id` の主キー昇順で取得する。個別削除済みの記事もロック順序から除外しない。

3. **ローカルファイル保存とDBトランザクションの分離**
   - パスワードハッシュ化、画像形式・実データ検証、HEIC→JPEG変換、10MB容量判定、サーバーローカルの `uploads/images/` 配下への保存・削除はDBトランザクション外で実行し、ロック保持時間を短縮する。

4. **添付画像の状態管理・枚数上限**
   - 物理削除完了時に `attachments` 行を削除する運用を前提とし、完全削除可否は「添付先に `purge_requested_at` が設定され、かつ `file_delete_status IN ('ACTIVE', 'PENDING', 'FAILED')` のレコードが存在しないこと」で判定する。
   - 添付上限4枚はゴミ箱内・削除待ち（`PENDING`/`FAILED`）を含めた紐づき件数でカウントする。
   - 完全削除処理の再開時は、既に `PENDING` または `FAILED` となっている添付画像の削除要求日時・再試行回数・次回再試行日時などの状態を維持し、既存の削除処理を引き継ぐ。

5. **JST基準の月次集計境界**
   - 記録日・当月集計はサーバーTZに依存せず、JST基準の月初〜翌月初日未満（例：`record_date >= date_trunc('month', (now() AT TIME ZONE 'Asia/Tokyo'))::date AND record_date < (date_trunc('month', (now() AT TIME ZONE 'Asia/Tokyo')) + interval '1 month')::date`）で算出する。

6. **冪等性の担保と全体設定の優先**
   - `diary_record_days`、`diary_reward_unlocks`、`diary_archive_unlocks` のINSERTは `ON CONFLICT DO NOTHING` を用いる。
   - 確認モードは `user_settings.auto_delete_confirmation_mode` の全体設定のみを適用する。

7. **未決事項の扱い（30日境界・復元後の並び順）**
   - ゴミ箱の30日経過の時刻境界（D-2/E-2/D-3/E-3）および復元後の `updated_at`・並び順（D-2 ②）は「改めて検討」のため、現行の30日・主キー昇順ロック設計を維持しつつ、合意後に判定クエリと定期処理（バッチ）へ反映する。

8. **物理削除バッチ（期限切れ処理）**
   - 30日経過したゴミ箱データ（`memos` / `diary_books` / `diary_entries`）は、完全削除開始（`purge_requested_at` 設定・`attachments` の `PENDING` 更新）→ `uploads/images/` ファイル削除 → `attachments` 行削除 → 親レコード物理削除のフローを踏む。
   - サブ日記フォルダの期限切れ処理では、配下の記事を `deleted_with_book` の値に関係なくすべて削除対象とする。フォルダ削除時に一緒にゴミ箱へ移動した記事だけでなく、フォルダ削除前に個別削除されていた記事も対象に含める。
   - 記事単体の期限切れ処理では対象記事のみを削除し、同じ日記帳に所属する他の記事は削除しない。
   - 既に `purge_requested_at` が設定されているレコードは、値を上書きせず既存の削除処理を再開する。画像が `PENDING` または `FAILED` の場合も既存の削除状態・再試行情報を維持する。
   - サーバー再起動後も `purge_requested_at` を参照して未完了処理を再開する。
   - 24時間経過した古紙（`discarded_papers`）は画像添付非対応のため、`discarded_papers` から直接物理削除する。

9. **Spring Bootトランザクション管理方針**
   - Service層の `public` メソッドを基本境界とし、`@Transactional(rollbackFor = Exception.class)` を付与する（既定の `Propagation.REQUIRED` を使用）。
   - パスワードハッシュ化、HEIC→JPEG変換、ローカルファイル（`uploads/images/`）I/Oはトランザクション外のコンポーネントへ分離し、DB接続・ロックの長期保持を防ぐ。
   - ファイル削除失敗時の `FAILED` 記録やリトライ回数更新、監査ログなど親TXの成否と切り離したい更新は別Serviceへ分離し、`Propagation.REQUIRES_NEW` を適用する。
   - 同一クラス内の `private` / 内部メソッド呼び出しによるAOPプロキシバイパスを避けるため、トランザクション境界を跨ぐ処理は別Beanへ委譲する。
   - 楽観ロック競合（`ObjectOptimisticLockingFailureException` 等）や業務例外はロールバック対象を整理したうえで、ControllerAdviceでHTTPステータス（409/403/404等）へマッピングする。
