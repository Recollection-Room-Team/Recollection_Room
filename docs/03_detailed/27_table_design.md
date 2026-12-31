# テーブル設計

## 1. テーブル一覧

| No. | テーブル名 | テーブル概要 |
|---|---|---|
| 1 | users | ユーザーアカウント情報を管理する |
| 2 | user_settings | ユーザーごとの設定情報を管理する |
| 3 | admin_dialogues | 管理者くんの台詞・ヘルプ情報を管理する |
| 4 | memos | メモ情報を管理する |
| 5 | tags | ユーザーごとのタグ情報を管理する |
| 6 | memo_tags | メモとタグの関連情報を管理する |
| 7 | diary_books | メイン日記・サブ日記の情報を管理する |
| 8 | diary_entries | 日記の記事情報を管理する |
| 9 | diary_record_days | 日記を記録した日付を管理する |
| 10 | attachments | メモ・日記に添付する画像情報を管理する |
| 11 | discarded_papers | 古紙の情報を管理する |
| 12 | diary_reward_contents | 月ごとの日記達成報酬の内容を管理する |
| 13 | diary_reward_unlocks | ユーザーごとの報酬解放状況を管理する |
| 14 | diary_archive_unlocks | ユーザーごとのアーカイブ解放状況を管理する |
| 15 | diary_memory_views | ユーザーごとの過去の想起表示履歴を管理する |

## 2. テーブル詳細

### 2-1. users（ユーザーアカウント）

ユーザーのアカウント情報と最終ログイン日時を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | user_id | BIGINT | 不可 | ○ |  |  | IDENTITY | ユーザーID |
| 2 | email | VARCHAR(255) | 不可 |  |  | ○ |  | メールアドレス |
| 3 | password_hash | VARCHAR(255) | 不可 |  |  |  |  | ハッシュ化したパスワード |
| 4 | account_status | VARCHAR(20) | 不可 |  |  |  |  | アカウント状態 |
| 5 | last_login_at | TIMESTAMP | 可 |  |  |  | NULL | 最終ログイン日時 |
| 6 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 登録日時 |
| 7 | updated_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 更新日時 |

**制約・補足**

- `email` は重複不可とする。
- `account_status` でアカウントの状態を管理する。
- `last_login_at` はログイン成功時に更新する。
- 最終ログイン日時は、3日以上利用が空いた場合の管理者くんの台詞表示判定に使用する。
- パスワードはハッシュ化して保存する。

### 2-2. user_settings（ユーザー設定）

ユーザーごとの自動削除に関する設定を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | user_setting_id | BIGINT | 不可 | ○ |  |  | IDENTITY | ユーザー設定ID |
| 2 | user_id | BIGINT | 不可 |  | users.user_id | ○ |  | ユーザーID |
| 3 | auto_delete_confirmation_mode | VARCHAR(20) | 不可 |  |  |  | 'AUTO' | 自動削除前の確認方法（AUTO／CONFIRM） |
| 4 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 作成日時 |
| 5 | updated_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 更新日時 |

**制約・補足**

- `auto_delete_confirmation_mode` は `AUTO` または `CONFIRM` のいずれかとする。
- 確認モード（おまかせ／確認する）は利用者ごとの全体設定のみとし、メモは本設定を参照する。
- ユーザー登録時に初期設定を作成する。
- 初期設定は「おまかせ（AUTO）」とする。
- 設定変更はユーザーごとに保存する。

### 2-3. admin_dialogues（管理者くん台詞・ヘルプ）

管理者くんが表示する台詞やヘルプ情報を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | dialogue_id | BIGINT | 不可 | ○ |  |  | IDENTITY | 台詞データID |
| 2 | dialogue_type | VARCHAR(20) | 不可 |  |  |  |  | データ区分（DIALOGUE／HELP） |
| 3 | dialogue_key | VARCHAR(100) | 不可 |  |  | ○ |  | 台詞・ヘルプを識別するキー |
| 4 | display_condition | VARCHAR(50) | 不可 |  |  |  |  | 表示条件 |
| 5 | dialogue_text | TEXT | 不可 |  |  |  |  | 表示する台詞・ヘルプ本文 |
| 6 | display_order | INTEGER | 不可 |  |  |  | 0 | 表示順 |
| 7 | is_active | BOOLEAN | 不可 |  |  |  | TRUE | 有効状態 |
| 8 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 作成日時 |
| 9 | updated_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 更新日時 |

**制約・補足**

- `dialogue_type` は `DIALOGUE` または `HELP` とする。
- `display_condition` には初回ログインや3日以上利用が空いた場合などの表示条件を保持する。
- 表示条件の判定はアプリケーション側で行い、DBには条件に対応する台詞・ヘルプ情報を登録する。
- 台詞やヘルプの追加・変更は、処理ロジックを変更せずに行えるようにする。

### 2-4. memos（メモ）

ユーザーが作成するメモ情報を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | memo_id | BIGINT | 不可 | ○ |  |  | IDENTITY | メモID |
| 2 | user_id | BIGINT | 不可 |  | users.user_id |  |  | 所有者ID |
| 3 | title | VARCHAR(255) | 可 |  |  |  | NULL | メモのタイトル |
| 4 | content | TEXT | 不可 |  |  |  |  | メモ本文 |
| 5 | memo_type | VARCHAR(20) | 不可 |  |  |  | 'PERMANENT' | メモ種別（PERMANENT／AUTO_DELETE） |
| 6 | auto_delete_days | INTEGER | 可 |  |  |  | NULL | 自動削除までの日数（1日／3日） |
| 7 | countdown_started_at | TIMESTAMP | 可 |  |  |  | NULL | 自動削除のカウント開始日時 |
| 8 | delete_expires_at | TIMESTAMP | 可 |  |  |  | NULL | 自動削除期限 |
| 9 | confirmation_status | VARCHAR(30) | 不可 |  |  |  | 'NOT_REQUIRED' | 削除確認状態 |
| 10 | deletion_reason | VARCHAR(20) | 可 |  |  |  | NULL | 削除理由（AUTO_DELETE／MANUAL_DELETE／CONFIRM_DELETE） |
| 11 | deleted_at | TIMESTAMP | 可 |  |  |  | NULL | ゴミ箱への移動日時 |
| 12 | trash_expires_at | TIMESTAMP | 可 |  |  |  | NULL | ゴミ箱の保存期限 |
| 13 | purge_requested_at | TIMESTAMP | 可 |  |  |  | NULL | 完全削除処理の開始日時 |
| 14 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 作成日時 |
| 15 | updated_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 更新日時 |
| 16 | version | BIGINT | 不可 |  |  |  | 0 | 更新回数を管理するバージョン番号。楽観的ロックに使用する。 |

**制約・補足**

- `memo_type` は `PERMANENT` または `AUTO_DELETE` とする。
- メモごとに設定できる項目は自動削除のON・OFFおよび削除期間（24時間・72時間）とし、メモごとの個別確認モードは設けない。
- 削除前の確認方法は、期限切れ処理時点の `user_settings.auto_delete_confirmation_mode` を参照する。
- `auto_delete_days` は1または3とする（外部IFの `durationHours`（24時間／72時間）と対応させる）。
- 永続メモの場合、自動削除に関するカラムはNULLとする。
- 自動削除メモの場合、カウント開始日時と削除期限を設定する。
- 自動削除のカウント開始日時は、自動削除が有効な状態でメモの編集画面を離れた時点とする。
- 編集画面の離脱を検知できない場合は、最後の保存完了時刻をカウント開始日時とする。
- 既に自動削除が設定されているメモを再編集した場合、カウント開始日時および削除期限は変更しない。
- 削除期限は、カウント開始日時に設定期間（24時間または72時間）を加算して算出する。
- 自動削除期間を変更する場合は、一度自動削除を解除してから再設定する。
- `confirmation_status` は `NOT_REQUIRED`（確認不要）、`PENDING`（確認待ち）、`CONFIRMED_KEEP`（残すことを確認済み）、`CONFIRMED_DELETE`（削除することを確認済み）のいずれかとする。
- 「確認する」モードの場合、既に削除期限に到達している未回答メモをメモ側ホーム画面を開いた際にまとめて確認する（期限到達前は対象外、前日以前も対象、回答確定まではゴミ箱へ移動せず通常の一覧・詳細から除外）。
- 期限切れメモへの「残す」「消す」は全件の回答がそろった時点でまとめて自動確定する（別途確定ボタンなし、途中離脱時は未確定として次回全件再表示）。
- `deletion_reason` はゴミ箱移動時に設定し、復元時にはNULLに戻す（`AUTO_DELETE`：おまかせによる自動削除、`MANUAL_DELETE`：利用者による手動削除、`CONFIRM_DELETE`：確認画面で「消す」を選択した場合、NULL：ゴミ箱に移動していない状態）。別端末削除後に「残す」を選択した場合は、`AUTO_DELETE` のみ永続メモとして復元し、`MANUAL_DELETE` は復元せず削除済み通知、完全削除済みは復元不可通知とする。「おまかせ」変更でゴミ箱移動済みのメモに「消す」を選択した場合は処理済みとして扱う（手動削除済み・完全削除済み／処理中は対象外）。
- `purge_requested_at` はNULLを完全削除未開始、日時設定を完全削除処理中とする。完全削除処理中のデータは復元不可とし、関連画像の削除完了後に物理削除する。サーバー再起動後も完全削除処理を再開できるようにする。画像単体の削除時には設定しない。
- 自動削除を解除した場合、`memo_type` を `PERMANENT` に戻し、`auto_delete_days`、`countdown_started_at`、`delete_expires_at` をNULLにする。
- 削除対象のメモは論理削除とし、ゴミ箱で30日間保持する（30日の時刻境界は改めて検討）。
- ゴミ箱からの復元は個別復元および複数選択による一括復元の両方に対応する。復元後の更新日時・並び順は改めて検討とし、決定後に反映する。
- ゴミ箱から復元した自動削除メモは永続メモとして扱い、自動削除に関する情報をクリアする。
- 本文が空欄で画像のみのメモは保存不可とする。
- `user_id` と `memo_id` の組み合わせに複合UNIQUE制約を設定する。
- 新規作成時は0を設定する。
- `version` はJPAの `@Version` によって管理し、JPAによる更新時にアプリケーション側で重複して加算しない。直接UPDATEを行う場合は `version = version + 1` とする。
- タグの付け替えのみの更新や、論理削除・復元を伴う変更でも、古い編集要求を検出できるようにする。
- 更新処理はDB上の現在のversionとリクエストのversionが一致する場合のみ実行する。
- 不一致の場合は更新せず409を返す。
- versionの更新は本文の更新と同一トランザクションで行う。

### 2-5. tags（タグ）

ユーザーが作成するメモ分類用のタグ情報を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | tag_id | BIGINT | 不可 | ○ |  |  | IDENTITY | タグID |
| 2 | user_id | BIGINT | 不可 |  | users.user_id |  |  | 所有者ID |
| 3 | tag_name | VARCHAR(100) | 不可 |  |  |  |  | タグ名 |
| 4 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 作成日時 |
| 5 | updated_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 更新日時 |

**制約・補足**

- 同一ユーザー内でタグ名の重複を不可とする。
- `user_id` と `tag_id` の組み合わせに複合UNIQUE制約を設定する。

### 2-6. memo_tags（メモ・タグ関連）

メモとタグの関連情報を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | memo_id | BIGINT | 不可 | ○ | memos.memo_id |  |  | メモID |
| 2 | tag_id | BIGINT | 不可 | ○ | tags.tag_id |  |  | タグID |
| 3 | user_id | BIGINT | 不可 |  | users.user_id |  |  | 所有者ID |
| 4 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 関連付け日時 |

**制約・補足**

- `user_id` を含む複合外部キーを設定し、異なるユーザーが所有するメモとタグが関連付かないようにする。
- メモまたはタグが物理削除された場合、関連レコードも削除する。
- メモがゴミ箱へ移動した場合は、関連情報を保持する。

### 2-7. diary_books（日記帳）

メイン日記とサブ日記の情報を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | diary_book_id | BIGINT | 不可 | ○ |  |  | IDENTITY | 日記帳ID |
| 2 | user_id | BIGINT | 不可 |  | users.user_id |  |  | 所有者ID |
| 3 | book_type | VARCHAR(10) | 不可 |  |  |  |  | 日記帳の種類（MAIN／SUB） |
| 4 | book_name | VARCHAR(100) | 不可 |  |  |  |  | 日記帳名 |
| 5 | display_order | INTEGER | 不可 |  |  |  | 0 | 表示順 |
| 6 | deleted_at | TIMESTAMP | 可 |  |  |  | NULL | ゴミ箱への移動日時 |
| 7 | trash_expires_at | TIMESTAMP | 可 |  |  |  | NULL | ゴミ箱の保存期限 |
| 8 | purge_requested_at | TIMESTAMP | 可 |  |  |  | NULL | 完全削除処理の開始日時 |
| 9 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 作成日時 |
| 10 | updated_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 更新日時 |

**制約・補足**

- `book_type` は `MAIN` または `SUB` とする。
- `book_name` は `NOT NULL` とし、バリデーション6.2で未入力が許容される場合はアプリ側で日付等からデフォルト表示名を生成して格納する（NULL許容へ変更する場合はバリデーション設計と合わせて改定）。
- `user_id` と `diary_book_id` の組み合わせに複合UNIQUE制約を設定する（`diary_entries` からの複合外部キー参照用）。
- ユーザーごとにメイン日記は1件のみ作成できる。
- メイン日記は削除不可とする。
- サブ日記名は同一ユーザー内で重複不可とする。
- サブ日記削除時には、フォルダおよび所属する未削除の記事に対して、同一の削除日時・ゴミ箱保存期限を設定する。
- フォルダ削除に伴ってゴミ箱へ移動した記事のみ、`deleted_with_book` をTRUEに設定する。
- 既に個別削除されている記事の `deleted_at`・`trash_expires_at`・`deleted_with_book` は変更しない。
- `purge_requested_at` はNULLを完全削除未開始、日時設定を完全削除処理中とする。完全削除要求時に設定し、完全削除処理中のデータは復元不可とする。サブ日記フォルダの場合は、フォルダおよび所属するすべての記事を完全削除処理中とし、関連画像の削除完了後に記事を物理削除する。所属するすべての記事の物理削除完了後にフォルダを物理削除する。サーバー再起動後も完全削除処理を再開できるようにする。画像単体の削除時には設定しない。
- サブ日記フォルダを完全削除する場合、`deleted_with_book` の値にかかわらず、当該フォルダに所属するすべての記事を完全削除の対象とする。個別削除済みでゴミ箱に移動している記事も対象に含める。
- ゴミ箱に移動したサブ日記は30日間保持する（30日の時刻境界は改めて検討）。
- ゴミ箱からの復元は個別復元および複数選択による一括復元の両方に対応する（サブ日記フォルダ復元時は `deleted_with_book` がTRUEの記事のみ復元し、内部記事・画像一括復元は別処理）。
- メイン日記が1件のみとなる制約は、PostgreSQLの部分UNIQUEインデックスで設定する。
- サブ日記名の重複チェックは、削除されていないサブ日記を対象とする。

### 2-8. diary_entries（日記記事）

メイン日記・サブ日記に登録する記事情報を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | diary_entry_id | BIGINT | 不可 | ○ |  |  | IDENTITY | 日記記事ID |
| 2 | diary_book_id | BIGINT | 不可 |  | diary_books.diary_book_id |  |  | 所属日記帳ID |
| 3 | user_id | BIGINT | 不可 |  | users.user_id |  |  | 所有者ID |
| 4 | title | VARCHAR(255) | 可 |  |  |  | NULL | 日記タイトル |
| 5 | content | TEXT | 不可 |  |  |  |  | 日記本文 |
| 6 | deleted_at | TIMESTAMP | 可 |  |  |  | NULL | ゴミ箱への移動日時 |
| 7 | trash_expires_at | TIMESTAMP | 可 |  |  |  | NULL | ゴミ箱の保存期限 |
| 8 | deleted_with_book | BOOLEAN | 不可 |  |  |  | FALSE | サブ日記削除に伴う削除かどうか |
| 9 | purge_requested_at | TIMESTAMP | 可 |  |  |  | NULL | 完全削除処理の開始日時 |
| 10 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 作成日時 |
| 11 | updated_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 更新日時 |
| 12 | version | BIGINT | 不可 |  |  |  | 0 | 更新回数を管理するバージョン番号。楽観的ロックに使用する。 |

**制約・補足**

- `user_id` と `diary_book_id` の複合外部キーを設定し、異なるユーザーの日記帳に記事を登録できないようにする。
- `user_id` と `diary_entry_id` の組み合わせに複合UNIQUE制約を設定する（`attachments` からの複合外部キー参照用）。
- メイン日記の記事は個別にゴミ箱へ移動できる。
- メイン日記の記事は30日間ゴミ箱で保持する（30日の時刻境界は改めて検討）。
- メイン日記の記事は復元・完全削除できる。
- サブ日記の記事を個別に削除した場合、`deleted_with_book` はFALSEとする。
- サブ日記の削除に伴って記事を削除した場合、`deleted_with_book` はTRUEとする。
- サブ日記削除時には、フォルダおよび所属する未削除の記事に対して、同一の削除日時・ゴミ箱保存期限を設定する。
- 既に個別削除されている記事の `deleted_at`・`trash_expires_at`・`deleted_with_book` は変更しない。
- `purge_requested_at` はNULLを完全削除未開始、日時設定を完全削除処理中とする。完全削除処理中の記事は復元不可とし、関連画像の削除完了後に物理削除する。サーバー再起動後も完全削除処理を再開できるようにする。画像単体の削除時には設定しない。
- サブ日記フォルダを完全削除する場合、所属するすべての記事を `deleted_with_book` の値にかかわらず完全削除対象とする。個別削除済みでゴミ箱に移動している記事も対象に含める。
- サブ日記フォルダの完全削除に伴い、対象となるすべての記事を完全削除処理中とし、関連画像の削除完了後に記事を物理削除する。
- サブ日記を復元した場合、`deleted_with_book` がTRUEの記事のみ復元する。
- 個別に削除した記事は、サブ日記の復元だけでは復元しない。
- ゴミ箱に移動した記事は30日間保持する（30日の時刻境界は改めて検討）。
- ゴミ箱からの復元は個別復元および複数選択による一括復元の両方に対応する。
- 本文が空欄で画像のみの日記記事は保存不可とする。
- 新規作成時は0を設定する。
- `version` はJPAの `@Version` によって管理し、JPAによる更新時にアプリケーション側で重複して加算しない。直接UPDATEを行う場合は `version = version + 1` とする。
- タグの付け替えのみの更新や、論理削除・復元を伴う変更でも、古い編集要求を検出できるようにする。
- 更新処理はDB上の現在のversionとリクエストのversionが一致する場合のみ実行する。
- 不一致の場合は更新せず409を返す。
- versionの更新は本文の更新と同一トランザクションで行う。

### 2-9. diary_record_days（日記記録日）

ユーザーが日記を記録した日付を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | diary_record_day_id | BIGINT | 不可 | ○ |  |  | IDENTITY | 日記記録日ID |
| 2 | user_id | BIGINT | 不可 |  | users.user_id |  |  | ユーザーID |
| 3 | record_date | DATE | 不可 |  |  |  |  | 日記を記録した日付 |
| 4 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 記録日時 |

**制約・補足**

- 記録日数の加算対象はメイン日記・サブ日記の記事新規作成のみとし、既存記事の編集、サブ日記フォルダの新規作成、古紙の投稿は加算対象外とする。
- 同一ユーザーが同じ日に複数回日記を作成しても、記録日は1日として扱う。
- 記録日は日本時間を基準として管理する。
- 日記記事を削除しても獲得済みの記録日数は減算しない。
- 月ごとの記録日数は、本テーブルの記録日から集計する。
- `user_id` と `record_date` の組み合わせに複合UNIQUE制約を設定する。

### 2-10. attachments（添付画像）

メモ・日記記事に添付する画像の情報を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | attachment_id | BIGINT | 不可 | ○ |  |  | IDENTITY | 添付画像ID |
| 2 | user_id | BIGINT | 不可 |  | users.user_id |  |  | 所有者ID |
| 3 | memo_id | BIGINT | 可 |  | memos.memo_id |  | NULL | 添付先メモID |
| 4 | diary_entry_id | BIGINT | 可 |  | diary_entries.diary_entry_id |  | NULL | 添付先日記記事ID |
| 5 | file_name | VARCHAR(255) | 不可 |  |  |  |  | ファイル名 |
| 6 | storage_path | VARCHAR(500) | 不可 |  |  | ○ |  | 画像ファイルの保存先パス |
| 7 | mime_type | VARCHAR(100) | 不可 |  |  |  |  | ファイル形式 |
| 8 | file_size | BIGINT | 不可 |  |  |  |  | ファイル容量（バイト） |
| 9 | file_delete_status | VARCHAR(20) | 不可 |  |  |  | 'ACTIVE' | ファイル削除状態 |
| 10 | delete_retry_count | INTEGER | 不可 |  |  |  | 0 | ファイル削除の再試行回数 |
| 11 | next_delete_retry_at | TIMESTAMP | 可 |  |  |  | NULL | 次回削除再試行日時 |
| 12 | delete_requested_at | TIMESTAMP | 可 |  |  |  | NULL | ファイル削除要求日時 |
| 13 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 作成日時 |

**制約・補足**

- `memo_id` と `diary_entry_id` は、どちらか一方のみNULL以外とする。
- API-044で登録する画像は、必ず既存のメモまたは日記記事に紐付ける。
- `user_id` を含む複合外部キーを設定し、添付画像と添付先の所有者が一致するようにする（参照先として `memos(user_id, memo_id)` および `diary_entries(user_id, diary_entry_id)` の複合UNIQUE制約を利用する）。
- 添付可能な形式はJPEG、PNG、GIF、WebPとする。
- HEIC形式の画像はJPEG形式に変換して保存する。
- 画像1枚あたりの容量上限は10MBとする。
- 画像ファイル本体はDB内ではなく、サーバーのローカルファイルシステム（プロジェクト直下の `uploads/images/` 配下：メモ `uploads/images/memo/`、メイン日記 `uploads/images/diary/`、サブ日記 `uploads/images/sub-diary/`）に保存する。外部クラウドストレージ（AWS S3等）は使用しない。
- 画像保存先は静的ファイルの公開対象から除外し、取得時は認証状態および所有者を確認する。
- `file_delete_status` は `ACTIVE`、`PENDING`、`FAILED` のいずれかとする。
- API-046で画像を削除した場合、DBレコードを即座に削除するのではなく、`file_delete_status` を利用してファイル削除の完了を管理する。
- 画像削除時は削除状態を管理し、削除に失敗した場合は自動的に再試行する。
- 削除が完了するまでは添付画像情報をDBに保持する。
- 添付先のメモ・日記記事は、紐づく画像ファイルの削除が完了するまで物理削除しない。
- 添付先の物理削除時に画像情報が残っている場合は削除できないようにする。
- 画像ファイルへの第三者からの直接アクセスを防止する。

### 2-11. discarded_papers（古紙）

ユーザーが一時的に感情を書き出す古紙の情報を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | discarded_paper_id | BIGINT | 不可 | ○ |  |  | IDENTITY | 古紙ID |
| 2 | user_id | BIGINT | 不可 |  | users.user_id |  |  | 所有者ID |
| 3 | content | TEXT | 不可 |  |  |  |  | 古紙本文 |
| 4 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 投稿日時 |
| 5 | delete_expires_at | TIMESTAMP | 不可 |  |  |  |  | 自動削除期限 |

**制約・補足**

- 投稿から24時間後に物理削除する（`delete_expires_at` はデフォルト値なしのため、INSERT時にアプリ側で `created_at + 24時間` を必ず設定する）。
- 自動削除済みの古紙は一括削除の対象外とする（未決まとめ H-2 ①）。
- 投稿後の編集・復元は不可とする。
- ユーザーによる一括物理削除を可能とする。
- 画像添付には対応しない。

### 2-12. diary_reward_contents（日記報酬内容）

月ごとの日記達成報酬の内容を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | reward_content_id | BIGINT | 不可 | ○ |  |  | IDENTITY | 報酬内容ID |
| 2 | reward_key | VARCHAR(100) | 不可 |  |  | ○ |  | 報酬を識別するキー |
| 3 | target_month | DATE | 不可 |  |  |  |  | 報酬の対象年月（月初日） |
| 4 | required_days | INTEGER | 不可 |  |  |  |  | 報酬解放に必要な記録日数 |
| 5 | page_number | INTEGER | 不可 |  |  |  |  | 報酬ページ番号（1〜3） |
| 6 | reward_title | VARCHAR(255) | 不可 |  |  |  |  | 報酬タイトル |
| 7 | reward_content | TEXT | 不可 |  |  |  |  | 報酬本文 |
| 8 | is_active | BOOLEAN | 不可 |  |  |  | TRUE | 有効状態 |
| 9 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 作成日時 |
| 10 | updated_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 更新日時 |

**制約・補足**

- 報酬内容は対象年月ごとに登録する。
- 対象月の記録日数が設定された達成条件に到達した場合に報酬を解放する。
- `target_month` は対象月の1日を保存する。
- `required_days` は1以上とする。
- `page_number` は1〜3の範囲とする。
- 同じ対象月内で報酬解放条件が重複しないようにする。
- 同じ対象月内でページ番号が重複しないようにする。
- 報酬内容は月ごとに登録・管理できるようにする。

### 2-13. diary_reward_unlocks（日記報酬解放状況）

ユーザーごとの日記報酬の解放状況および通知状況を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | diary_reward_unlock_id | BIGINT | 不可 | ○ |  |  | IDENTITY | 報酬解放ID |
| 2 | user_id | BIGINT | 不可 |  | users.user_id |  |  | ユーザーID |
| 3 | reward_content_id | BIGINT | 不可 |  | diary_reward_contents.reward_content_id |  |  | 報酬内容ID |
| 4 | unlocked_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 報酬解放日時 |
| 5 | notified_at | TIMESTAMP | 可 |  |  |  | NULL | 報酬解放の通知日時 |

**制約・補足**

- 同じユーザーが同じ報酬を重複して解放できないようにする。
- 一度解放した報酬は、日記記事を削除しても解放状態を維持する。
- `user_id` と `reward_content_id` の組み合わせに複合UNIQUE制約を設定する。
- `unlocked_at` は報酬の解放日時を管理する。
- 報酬解放時は `notified_at` をNULLとして登録する。
- 日記側ホーム画面（SC-14）の表示時に、ログイン中の利用者の `notified_at` がNULLである報酬を未通知報酬として取得する。
- 未通知報酬の通知表示後、`notified_at` に通知日時を記録する。
- 通知表示前にブラウザを閉じた場合は、`notified_at` をNULLのまま維持し、次回のホーム画面表示時に再度通知対象とする。
- `notified_at` に日時が設定された報酬は通知済みとして扱い、通常のホーム画面再表示時には再通知しない。

### 2-14. diary_archive_unlocks（日記アーカイブ解放状況）

ユーザーごとのアーカイブ解放状況を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | diary_archive_unlock_id | BIGINT | 不可 | ○ |  |  | IDENTITY | アーカイブ解放ID |
| 2 | user_id | BIGINT | 不可 |  | users.user_id | ○ |  | ユーザーID |
| 3 | unlocked_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | アーカイブ解放日時 |

**制約・補足**

- いずれかの月で日記の記録日数が15日以上になった場合、ユーザーのアーカイブを解放する。
- アーカイブの解放はユーザーごとに1回のみとする。
- 解放後は、当月より前の公開済みの全ての月のアーカイブを閲覧できる。
- 一度解放したアーカイブは、日記記事を削除しても解放状態を維持する。

### 2-15. diary_memory_views（過去の想起表示履歴）

ユーザーごとの過去の想起を表示した日付を管理する。

| No. | カラム名 | データ型 | NULL許可 | 主キー | 外部キー | UNIQUE制約 | デフォルト値 | 説明 |
|---|---|---|---|---|---|---|---|---|
| 1 | diary_memory_view_id | BIGINT | 不可 | ○ |  |  | IDENTITY | 想起表示履歴ID |
| 2 | user_id | BIGINT | 不可 |  | users.user_id |  |  | ユーザーID |
| 3 | viewed_date | DATE | 不可 |  |  |  |  | 想起を表示した日付 |
| 4 | created_at | TIMESTAMP | 不可 |  |  |  | CURRENT_TIMESTAMP | 表示日時 |

**制約・補足**

- `user_id` と `viewed_date` の組み合わせにUNIQUE制約を設定する。
- 同じユーザーが同じ日に複数回表示できないようにする。
- 表示済みかどうかは日本時間を基準に判定する。
