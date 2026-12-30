# クラス構成

本書は、画面やAPIから受け取った処理をどのクラスが担当し、どのデータを更新するかを定める。項目名と型は[DTO設計](26_dto_design.md)、URLと通信形式は[外部インターフェース設計](../02_design/23_external_interfaces.md)を参照する。

[1. レイヤー](#1-レイヤーとパッケージ) ・ [2. クラス図](#2-主要クラス図) ・ [3. クラス一覧](#3-クラス一覧と依存関係) ・ [4. DBとの対応](#4-entityrepositoryとテーブルの対応) ・ [5. 処理単位](#5-処理単位と状態の変化)

## 1. レイヤーとパッケージ

Java 21、Spring Boot、Spring MVC、Spring Data JPA、PostgreSQLを使用する。Javaの起点は `src/main/java/` 配下のアプリケーション共通パッケージとする。直下に起動クラス `RecollectionRoomApplication` を置く。基底パッケージ名は初期プロジェクトに合わせる。

| パッケージ | 主な役割 | 例 |
| --- | --- | --- |
| `controller` | URLに対応する処理を受け付け、入力形式を確認し、HTML・JSON・画像を返す。 | `MemoController` |
| `service` | 所有者や保存条件を確認し、必要な更新をひとまとまりで実行する。 | `MemoService` |
| `repository` | 検索・保存・削除を行う。原則として `JpaRepository` を継承する。 | `MemoRepository` |
| `entity` | テーブルの1行に対応するデータを持つ。 | `Memo` |
| `model.form` | フォームから送信された入力値を受け取る。 | `ImageUploadForm` |
| `model.request` | APIのJSON本文とその構成要素を受け取る。 | `MemoUpdateRequest`、`DecisionItem` |
| `model.response` | APIの処理結果や一覧の各項目を持つ。 | `UpdateResponse`、`MemoItem` |
| `model.view` | 画面の初期表示に必要なデータを持つ。 | `DialogueView` |
| `enums` | 選択肢が決まっている値を管理する。 | `ConfirmationMode`、`DiaryTargetType`、`ExpirationAction`、`BookType`、`DeletionReason` |
| `config` | 認証が必要な範囲や定期処理を設定する。 | `SecurityConfig`、`SchedulingConfig` |
| `security` | 認証処理とログイン中の利用者情報を扱う。 | `LoginUser`、`LoginUserDetailsService` |
| `exception` | 業務上のエラーを表し、API用のエラー応答に変換する。 | `BusinessException`、`ApiExceptionHandler` |
| `util` | 複数機能で使う計算・変換をまとめる。 | `DateTimeUtil`（日本時間の日付・日時変換） |

ControllerはServiceを呼び出し、ServiceはRepositoryを通してDBを操作する。依存するクラスはコンストラクタで受け取り、参照は原則 `private final` とする。ControllerからRepositoryを直接呼び出さず、Entityをそのままブラウザに返さない。

## 2. 主要クラス図

矢印は呼び出し先または使用する型を示す。図には各処理に必要なメソッドと項目を抜粋した。処理クラスは第3〜4章、入出力の型はDTO設計に対応する。

### 2.1 メモの更新（API-009／FR-08・11・15）

```mermaid
classDiagram
    direction TB
    class MemoController {
        +updateMemo()
    }
    class MemoUpdateRequest {
        String title
        String content
        Boolean autoDelete
        Integer durationHours
        Long version
    }
    class MemoService {
        +updateMemo()
    }
    class MemoRepository {
        +findByMemoIdAndUserId()
        +saveAndFlush()
    }
    class Memo {
        Long memoId
        Long userId
        String content
        Long version
    }
    class UpdateResponse {
        Boolean success
        OffsetDateTime updatedAt
        Long version
    }
    MemoController ..> MemoUpdateRequest : 受け取る
    MemoController --> MemoService : 更新を依頼
    MemoService --> TagService : タグを変更
    MemoService --> MemoRepository : 検索と保存
    TagService --> TagRepository : 本人のタグを確認
    TagService --> MemoTagRepository : タグの関連を更新
    MemoTagRepository ..> MemoTag : 読み書き
    MemoRepository ..> Memo : 読み書き
    MemoService ..> UpdateResponse : 結果を作成
```

1. `MemoController` は `PUT /api/v1/memos/15` の `15` とJSON本文を別々に受け取る。利用者IDはログイン情報から取得する。
2. `MemoService.updateMemo(userId, memoId, request)` は本人のメモを検索し、削除状態・期限・版番号を確認する。
3. タグ指定があれば本人のタグかを確認し、本文とタグの関連を同じ処理で更新する。画像の追加・削除は画像APIで行う。
4. 保存をDBに反映してから更新日時と版番号を取得し、`UpdateResponse` を返す。版番号が一致しない場合は上書きせず、409を返す。

### 2.2 日記記事の新規作成（API-023・029／FR-17・22・23）

```mermaid
classDiagram
    direction TB
    DiaryController --> DiaryEntryService
    SubDiaryController --> DiaryEntryService
    DiaryEntryService --> DiaryBookRepository
    DiaryEntryService --> DiaryEntryRepository
    DiaryEntryService --> DiaryProgressService
    DiaryProgressService --> DiaryRecordDayRepository
    DiaryProgressService --> RewardService
    class DiaryEntryService {
        +createEntry()
        +updateEntry()
    }
    class DiaryProgressService {
        +recordDay()
        +getProgress()
    }
    class RewardService {
        +unlockRewards()
        +getPage()
    }
```

メインとサブで記事の保存処理を共有する。新規作成に成功したときだけ、同じトランザクションで記録日と報酬を更新する。例えば、同日にメイン記事を1件、サブ記事を2件作成しても、その日の記録は1日分とする。

### 2.3 画像の添付・表示（API-044〜046／FR-07）

```mermaid
classDiagram
    direction TB
    ImageController --> ImageService
    ImageService --> ImageStorageService
    ImageService --> AttachmentService
    AttachmentService --> AttachmentRepository
    AttachmentService --> MemoRepository
    AttachmentService --> DiaryEntryRepository
    AttachmentService --> DiaryBookRepository
    class ImageService {
        +uploadImage()
        +getImage()
        +deleteImage()
    }
    class ImageStorageService {
        +save()
        +read()
        +delete()
    }
    class AttachmentService {
        +checkOwner()
        +registerAttachment()
        +requestDeletion()
    }
```

`ImageStorageService` にファイル操作を集める。`AttachmentService` で画像IDから添付先を調べ、本人が閲覧できる記録と確認してからファイルを読み込む。画面には保存先のパスを渡さず、画像IDに対応する取得URLを返す。

### 2.4 期限切れメモの処理（API-005・015・016／FR-12・13）

```mermaid
classDiagram
    direction TB
    SettingsController --> SettingsService
    SettingsService --> MemoExpirationService
    MemoExpirationController --> MemoExpirationService
    CleanupScheduler --> MemoExpirationService
    MemoExpirationService --> UserSettingRepository
    MemoExpirationService --> MemoRepository
    MemoExpirationService --> MemoTrashService
    class MemoExpirationService {
        +processExpired()
        +getPending()
        +decideAll()
    }
```

設定変更、ホーム表示、定期処理で期限の判定条件を共有する。ホームの初期表示後にAPI-015で回答待ちを取得する。回答の確定時には提示時の対象と現在の状態を照合し、別端末での削除理由に応じて処理を分ける（5.2節）。

## 3. クラス一覧と依存関係

### 3.1 画面表示とAPI受付

HTMLを返すクラスには `@Controller`、APIを受け付けるクラスには `@RestController` を使用する。Thymeleafの初期表示とAPIで同じデータが必要な場合は、同じServiceを利用する。

| 画面用クラス | 担当する画面・処理 | 主な呼び出し先 |
| --- | --- | --- |
| `AccountPageController` | 登録、ログイン、設定、ヘルプ | `SettingsService`、`DialogueService` |
| `MemoPageController` | メモ側ホーム、編集、期限切れ確認の表示枠、ゴミ箱 | `MemoService`、`MemoTrashService`、`DialogueService`、`TagService` |
| `DiaryPageController` | 日記側ホーム、記事、サブ日記、ゴミ箱、報酬、古紙 | `DiaryEntryService`、`DiaryBookService`、`DiaryTrashService`、`DiaryProgressService`、`RewardService`、`WastepaperService`、`DialogueService` |

| API用クラス・受付箇所 | API番号・送信先 | 担当する処理 | 呼び出し先 |
| --- | --- | --- | --- |
| `AuthController` | 001・002 | アカウント登録、ログイン | `AuthService`、Spring Security |
| `SecurityConfig` で設定するログアウト処理 | 003 | セッション終了、204の返却 | Spring Security |
| `SettingsController` | 004・005 | 設定取得・変更 | `SettingsService` |
| `MemoController` | 006〜010 | メモ一覧・詳細・作成・更新・削除 | `MemoService` |
| `MemoTrashController` | 011〜014 | ゴミ箱一覧・個別復元・完全削除 | `MemoTrashService` |
| `MemoExpirationController` | 015・016 | 期限切れ一覧・回答の確定 | `MemoExpirationService` |
| `TagController` | 017〜020 | タグ一覧・作成・更新・削除 | `TagService` |
| `DiaryController` | 021〜025 | メイン記事一覧・詳細・作成・更新・削除 | `DiaryEntryService` |
| `SubDiaryController` | 026〜032 | サブ日記のフォルダ管理と記事操作 | `DiaryBookService`、`DiaryEntryService` |
| `DiaryTrashController` | 033〜036 | 日記側ゴミ箱一覧・個別復元・完全削除 | `DiaryTrashService` |
| `DiaryProgressController` | 037 | 月間記録状況 | `DiaryProgressService` |
| `RewardController` | 038・039 | 管理者くんの日記の解放状況・本文 | `RewardService` |
| `RewardController` | 通知用API（案、番号未定） | 本人の未通知報酬の取得、表示した報酬ページの通知済み更新 | `RewardService` |
| `MemoryController` | 040 | 過去の日記の想起 | `MemoryService` |
| `WastepaperController` | 041〜043 | 古紙の投稿・一覧・一括削除 | `WastepaperService` |
| `ImageController` | 044〜046 | 画像の添付・取得・削除 | `ImageService` |
| `MemoTrashController` | POST `/api/v1/memo-trash/restore` | 選択したメモの一括復元（FR-10） | `MemoTrashService.restoreSelected` |
| `DiaryTrashController` | POST `/api/v1/diary-trash/restore` | 選択した記事・フォルダの一括復元（FR-19） | `DiaryTrashService.restoreSelected` |

### 3.2 業務処理

表の「参照先」にあるテーブルは第4章のRepositoryを通じて扱う。メソッド名は代表例とする。

| クラス | 主なメソッドと責務 | 主な参照先 |
| --- | --- | --- |
| `AuthService` | `register` でメールの前後の空白を除去し、小文字に統一する。パスワードと確認入力の一致を検証してからハッシュ化して登録を依頼する。`login` で認証後の利用日時更新を依頼する。 | Spring Security、`AccountService` |
| `AccountService` | `createAccount` で正規化済みメールの重複を確認し、利用者・初期設定・メイン日記帳を一括登録する。`recordLogin` で前回日時を取得してから更新する。 | `users`、`user_settings`、`diary_books` |
| `DialogueService` | `getDialogue` で初回、通常、3日以上の間隔、期限切れ確認、月初、日記側への切り替え、報酬解放に合う台詞を選ぶ。`getHelp` でヘルプを取得する。 | `admin_dialogues` |
| `SettingsService` | `getSettings`、`updateSettings` で利用者単位の確認モードを扱う。 | `user_settings`、`MemoExpirationService` |
| `MemoService` | `getMemos`、`getMemo`、`createMemo`、`updateMemo`、`deleteMemo` で本人のメモと期限を管理する。 | `memos`、`TagService`、`AttachmentService` |
| `MemoExpirationService` | `processExpired` で期限到達を判定する。`getPending` で未回答分を取得し、`decideAll` で回答を確定する。 | `memos`、`user_settings`、`MemoTrashService` |
| `MemoTrashService` | `getTrash`、`restore`、`restoreSelected`、`purge`、`purgeSelected` で復元可否と削除対象を確認する。 | `memos`、`memo_tags`、`AttachmentService` |
| `TagService` | `getTags`、`createTag`、`updateTag`、`deleteTag`、`replaceTags` でタグとメモとの関連を管理する。 | `tags`、`memo_tags` |
| `DiaryBookService` | `getBooks`、`createBook`、`deleteBook` でサブ日記を管理する。メイン日記帳の削除を拒否する。 | `diary_books`、`diary_entries` |
| `DiaryEntryService` | `getEntries`、`getEntry`、`createEntry`、`updateEntry`、`deleteEntry` で親の日記帳と記事の所有者・所属・削除状態を確認する。 | `users`、`diary_books`、`diary_entries`、`DiaryProgressService`、`AttachmentService` |
| `DiaryTrashService` | `getTrash`、`restore`、`restoreSelected`、`purge`、`purgeSelected` で記事とフォルダを区別する。 | `diary_books`、`diary_entries`、`AttachmentService` |
| `DiaryProgressService` | `recordDay` で記録日を追加し、`getProgress` で月ごとの日数、月の満ち具合、星の数を求める。 | `diary_record_days`、`RewardService` |
| `RewardService` | `unlockRewards` は新規記事の初回保存時に当月の記録日数が1・7・15日に達した場合、該当ページを未通知（`notified_at` は `NULL`）で解放する。`getPages`、`getPage` で公開状態と本人のページ・アーカイブ解放履歴を確認する。<br>`getPendingNotifications` で本人の未通知分を前月以前も含めて取得する。`markNotified` で表示後に本人の該当ページの通知日時を記録する。通知済みの場合は日時を上書きしない。 | `diary_reward_contents`、`diary_reward_unlocks`、`diary_archive_unlocks` |
| `MemoryService` | `getMemories` で日本時間を基準に1年前の同月同日に本人が作成した未削除記事を取得する。対象がある場合は、本人の `user_id` と日本時間の当日（`viewed_date`）で表示履歴の確認・登録を同一トランザクションで行う。新たに登録できた場合のみ対象記事の一覧を返し、同日中の重複表示を防ぐ。本文は閲覧選択後に取得する。 | `diary_entries`、`diary_books`、`diary_memory_views` |
| `WastepaperService` | `post`、`getPapers`、`deleteAll`、`deleteExpired` で古紙を扱う。投稿後の編集・復元は行わない。 | `discarded_papers` |
| `ImageService` | `uploadImage` で添付先・形式を確認し、必要な変換後に容量を検証する。`getImage`、`deleteImage`、`retryDeletion` で取得・削除・再試行を行う。 | `AttachmentService`、`ImageStorageService` |
| `AttachmentService` | `checkOwner`、`registerAttachment`、`requestDeletion`、`finishDeletion`、`recordFailure` で所有者、添付枚数、削除状態を管理する。 | `attachments`、`memos`、`diary_entries`、`diary_books` |
| `ImageStorageService` | `save`、`read`、`delete` で非公開の保存領域を読み書きする。 | サーバー内の `uploads/images/` |

### 3.3 主なServiceメソッドの引数と戻り値

以下の `userId` はログイン情報から得た本人のIDである。登録には利用者IDを渡さない。`subDiaryId` はサブ記事の場合に指定し、メイン記事の場合は本人のメイン日記帳を検索する。

| クラス・メソッド | 引数（Javaの型と名前） | 戻り値 |
| --- | --- | --- |
| `AuthService.register` | `RegisterRequest request` | `RegisterResponse` |
| `MemoExpirationService.getPending` | `Long userId` | `List<PendingMemoItem>` |
| `MemoService.getMemo` | `Long userId`、`Long memoId` | `MemoDetailResponse` |
| `MemoService.updateMemo` | `Long userId`、`Long memoId`、`MemoUpdateRequest request` | `UpdateResponse` |
| `MemoExpirationService.decideAll` | `Long userId`、`Set<Long> presentedMemoIds`、`DecisionsRequest request` | `DecisionsResponse` |
| `DiaryEntryService.getEntry` | `Long userId`、`Long subDiaryId`、`Long diaryId` | `DiaryDetailResponse` |
| `DiaryEntryService.updateEntry` | `Long userId`、`Long subDiaryId`、`Long diaryId`、`DiaryUpdateRequest request` | `UpdateResponse` |
| `DiaryEntryService.createEntry` | `Long userId`、`Long subDiaryId`、`DiaryCreateRequest request` | `DiaryCreateResponse` |
| `DiaryProgressService.getProgress` | `Long userId`、`Integer year`、`Integer month` | `ProgressResponse` |
| `ImageService.uploadImage` | `Long userId`、`ImageUploadForm form` | `ImageUploadResponse` |

一覧はServiceが返した要素のリストをAPI用Controllerが `ListResponse<T>` に詰める。サブ記事の詳細は `DiaryPageController` が `getEntry` を呼び、初期表示に本文・画像・版番号を渡す。API-028は一覧に限定する。

### 3.4 認証・例外・定期処理

| クラス | 責務 |
| --- | --- |
| `SecurityConfig` | 登録・ログインと認証必須の処理を区別し、セッション認証、パスワード照合、ログアウトを設定する。 |
| `LoginUserDetailsService`、`LoginUser` | `UserRepository` で認証用の利用者を検索する。認証後は `LoginUser` から本人のIDを得る。 |
| `BusinessException`、`ApiExceptionHandler` | 業務上のエラーを通知する。`@RestControllerAdvice` で入力不備・対象なし・更新競合などをHTTPステータスと `ErrorResponse` に変換する。 |
| `SchedulingConfig`、`CleanupScheduler` | 定期処理を有効にし、`service` 配下の `CleanupScheduler` が期限判定、両ゴミ箱の完全削除、古紙削除、画像削除の再試行を各Serviceに依頼する。 |

登録・ログインの成功後に認証状態をセッションへ保存する。登録直後はメモ側ホームで初回案内を1回表示する。日記側への切り替えに追加認証は設けない。Spring SecurityがControllerより前に拒否するAPIも、画面に返すエラー形式をそろえる。

### 3.5 操作ごとの認可

| 対象 | Serviceで確認する条件 |
| --- | --- |
| 個人データ全般（AUTH-001〜003） | 登録・ログインを除き認証を要求する。利用者の操作ではセッションから本人のIDを取得し、他人のデータと存在しないデータはいずれも原則404とする。管理者くんに管理権限はない。 |
| メモ・タグ（AUTH-004〜006、FR-15） | 操作対象を本人のIDで絞り込む。関連付け・絞り込みで渡されたタグも全件確認する。通常画面、回答待ち、ゴミ箱の操作条件を分ける。 |
| 日記（AUTH-007〜010） | メインは本人の `MAIN`、サブは指定された本人の `SUB` を検索する。本人の別フォルダの記事でも指定先に属さなければ閲覧・更新・削除を許可しない。メイン日記帳は削除不可、所属記事は削除可能とする。 |
| 画像（AUTH-011） | 画像と添付先の両方を確認し、日記記事では親の日記帳までたどる。通常表示の対象外になった記録は、画像取得URLからも通常閲覧できないようにする。 |
| 古紙（AUTH-012、FR-25〜28） | 本人の投稿・一覧・一括削除のみを受け付ける。投稿後の編集、復元、画像添付は提供しない。 |
| 記録日数・報酬・想起（FR-22〜24） | 本人の記録日数と解放履歴を参照する。報酬の一覧と本文に同じ閲覧条件を適用し、未解放の本文を要求された場合は403を返す。想起では本人の未削除記事だけを対象とし、閲覧を選んだときに再度認可する。 |

定期処理はブラウザから利用者IDを受け取らず、期限・削除状態などの条件を満たす行だけを処理する。通常の利用者向けAPIから定期処理を起動させない。

## 4. Entity・Repositoryとテーブルの対応

Entityには `@Entity`、`@Table`、主キーには `@Id` を付ける。単独の主キーは `Long` とし、`memo_tags` だけは `memoId` と `tagId` を組み合わせた `MemoTagId` を使う。

| テーブル | Entity | Repository | 主な検索・更新内容 |
| --- | --- | --- | --- |
| `users` | `User` | `UserRepository` | メールアドレス検索、アカウント状態、ログイン日時 |
| `user_settings` | `UserSetting` | `UserSettingRepository` | 本人の確認モード |
| `admin_dialogues` | `AdminDialogue` | `AdminDialogueRepository` | 表示条件に一致する有効な台詞・ヘルプ |
| `memos` | `Memo` | `MemoRepository` | 本人のメモ、版番号、期限、回答待ち、削除理由、ゴミ箱 |
| `tags` | `Tag` | `TagRepository` | 本人のタグ、名称の重複 |
| `memo_tags` | `MemoTag` | `MemoTagRepository` | メモとタグの対応、付け替え |
| `diary_books` | `DiaryBook` | `DiaryBookRepository` | 本人のメイン日記帳・サブ日記フォルダ |
| `diary_entries` | `DiaryEntry` | `DiaryEntryRepository` | 記事の所属、版番号、作成日、フォルダに伴う削除 |
| `diary_record_days` | `DiaryRecordDay` | `DiaryRecordDayRepository` | 本人と日付の組、指定月の記録日 |
| `attachments` | `Attachment` | `AttachmentRepository` | 添付先、保存先、削除状態、再試行日時 |
| `discarded_papers` | `DiscardedPaper` | `DiscardedPaperRepository` | 本人の古紙、投稿日時、期限 |
| `diary_reward_contents` | `DiaryRewardContent` | `DiaryRewardContentRepository` | 対象月、必要日数、公開中の報酬ページ |
| `diary_reward_unlocks` | `DiaryRewardUnlock` | `DiaryRewardUnlockRepository` | 本人の解放済みページ、未通知分の検索、通知日時（`notified_at`）が未設定の行のみ更新 |
| `diary_archive_unlocks` | `DiaryArchiveUnlock` | `DiaryArchiveUnlockRepository` | 本人のアーカイブ解放状況 |
| `diary_memory_views` | `DiaryMemoryView` | `DiaryMemoryViewRepository` | `user_id` と `viewed_date` による表示履歴の確認・登録。複合UNIQUE制約で同時アクセス時の重複登録を防ぐ。 |

メモとタグは `MemoTag` を介して複数件ずつ関連する。日記帳1件には複数の記事が所属できる。画像1件の添付先はメモ1件または日記記事1件のいずれかである。ゴミ箱専用のテーブルは作らず、各記録の `deleted_at` と `trash_expires_at` を使う。

## 5. 処理単位と状態の変化

複数のDB更新をまとめるServiceの公開メソッドに `@Transactional` を付ける。DB障害や更新競合では同じトランザクション内の更新を取り消す。業務例外はロールバック対象を明示する。参照のみの処理には必要に応じて `@Transactional(readOnly = true)` を使用する。

### 5.1 同時に更新するデータ

| 操作 | 同じトランザクションで行う処理 |
| --- | --- |
| アカウント登録（FR-01／UC-01） | `AccountService` が利用者、初期設定 `AUTO`、メイン日記帳を登録する。パスワードのハッシュ化は開始前、自動ログインはコミット後に行う。同時登録時はDBの一意制約で重複を防ぐ（409）。確認用パスワードは保存しない。 |
| メモ保存（FR-08・11・15／UC-06・07・09・11・12） | メモ本体、期限情報、指定されたタグの関連を更新する。タグの付け替えに失敗した場合も本文だけを保存しない。 |
| 手動削除（FR-09・18／UC-15・24） | 本人の未削除メモ・記事に移動日時と保持期限を設定する。メモは手動削除の理由、記事は `deleted_with_book = false` を記録する。 |
| 期限切れ回答（FR-12／UC-13・14） | 提示したメモIDの集合と回答に含まれるメモIDの集合が一致することを確認し、対象をID順にロックして状態を再確認する。処理途中のDB障害では全件を取り消す。 |
| 設定変更（FR-05・13／UC-04） | `CONFIRM` から `AUTO` への変更時は、本人の承認後に設定変更と回答待ちメモの移動をまとめる。逆方向の変更では移動済みメモを戻さず、まだ移動していない期限切れメモを回答対象とする。 |
| 日記作成（FR-17・22・23／UC-20・28） | 利用者行をロックし、記事、記録日、達成した報酬を登録する。日本時間の0時で日を区切り、利用者と記録日の組は重複不可とする。 |
| サブ日記削除・復元（FR-18・19・21／UC-25〜27） | フォルダと今回連動する記事を一緒に更新する。既に個別削除されていた記事には `deleted_with_book = true` を設定しない。 |
| 古紙削除（FR-25・27／UC-33・34） | 手動では本人の投稿全件、定期処理では投稿から24時間を経過したものだけを物理削除する。画像・ゴミ箱の処理は行わない。 |

日記の編集（UC-21）は記事だけを更新し、記録日は追加しない。新規作成時は日本時間の月初から翌月初未満を集計し、同一利用者の同じ報酬とアーカイブを重複登録しない。15日を超えても集計を続け、月の表示は満月のままとする。

複数の行をロックするときは、利用者・日記帳、メモ・記事、タグ関連・添付画像の順に取得する。同じテーブル内では主キーの昇順にそろえる。確認モードの変更と期限処理は、同じ利用者の設定行を先にロックしてからメモを判定する。

同時編集の検知は、`Memo` と `DiaryEntry` の `Long version` に `@Version` を付けて行う。初期値は0とする。受信した版番号と取得したEntityの版番号を照合し、照合後に他の更新が入った場合も保存時に検知する。版番号はJPAに更新させる。画面やアプリ側で二重に加算しない。タグの付け替えだけでもメモ本体の更新日時を変更し、版番号の更新対象にする。別端末での削除・復元をまたぐ古い編集要求も検出できるようにする。

### 5.2 メモの期限と回答（FR-11〜13）

- 確認モードは利用者単位で管理し、メモごとには自動削除の有無と期間だけを設定する。`MemoService` は保存時に `durationHours` の24・72時間をそれぞれ `auto_delete_days` の1・3日に変換し、取得時に時間へ戻す。自動削除が無効なら期間は `null` とする。
- FR-11に沿って、最初の離脱時に期限を決め、離脱を検知できないときは最後の保存完了時刻を使う。再編集では延長しない。期間を変えるときは解除してから再設定する。
- 定期処理の実行前でも、取得時刻が期限以上なら通常の一覧・詳細から外す。確認モードは期限を処理する時点の利用者設定を参照する。`AUTO` はゴミ箱へ移動し、`CONFIRM` は回答待ちにする。メモ側ホームでは前日以前の未回答分も含める。
- 画面では個別選択と全件一括選択を提供する。全件に回答するまでアプリ内の画面遷移を止め、そろった時点で確認ボタンを介さず自動送信する。途中で閉じた場合は回答を保存せず、次回も回答待ちの全件を表示する。

`MemoExpirationController` はAPI-015で返したメモIDの集合を本人のセッションに保持し、API-016で回答とともに `decideAll` に渡す。照合には提示後に期限を迎えたメモを含めない。提示時のIDを取得できない場合や、回答のID集合が一致しない場合は更新を行わず、画面で確認対象を再取得する。回答の確定後は対応する集合を破棄する。

| 回答確定時の状態 | 処理 |
| --- | --- |
| 回答待ち | 「残す」は永続化し、「消す」はゴミ箱へ移す。 |
| 別端末で「おまかせ」に変更されて移動済み | 「残す」は復元可能期間内で完全削除が始まっていなければ永続化して戻す。「消す」は処理済みとし、削除日時を更新しない。 |
| 手動削除済み・完全削除済み | 「残す」で自動復元しない。手動削除済みなら削除済み、完全削除済みなら復元不可と伝える。 |

回答待ちかどうかは `confirmation_status`、ゴミ箱に入った理由は `deletion_reason` で識別する。後者は自動移動が `AUTO_DELETE`、手動削除が `MANUAL_DELETE`、回答による削除が `CONFIRM_DELETE`。永続メモとして戻すときは、削除日時・保持期限・削除理由と自動削除の期間・開始日時・期限をクリアする。通常のゴミ箱からの復元では確認状態を `NOT_REQUIRED` に戻す。確認画面で「残す」を選び永続化した場合は `CONFIRMED_KEEP` とする。

### 5.3 ゴミ箱と画像（FR-07・10・18・19）

1. **ゴミ箱へ移動**　記録は論理削除し、画像は保持する。実際に移動した時刻から30日間を復元可能期間とする。
2. **個別・一括復元**　両方のゴミ箱を削除日時の降順で表示する。個別・一括とも復元は確認画面を挟まず、完全削除は確認を挟む。復元と完全削除の開始時には同じ対象行をロックする。所有者、削除状態、保存期限を再確認し、完全削除の処理中は復元しない。自動削除メモは永続メモに戻す。フォルダは同じ親に属する `deleted_with_book = true` の記事だけを戻し、フラグを解除して関連画像を再表示する。以前に個別削除された記事は戻さない。記録日や解放済み報酬は削除・復元で変えない。
3. **完全削除**　手動操作または30日経過時に、対象のメモ・記事・フォルダに対する完全削除の要求をDBに記録する。関連画像がある場合は同じトランザクションで画像を削除待ちにする。親の記録は関連画像の削除が完了してから物理削除する。フォルダは配下の記事を削除した後に物理削除する。
4. **削除失敗**　`AttachmentService` で失敗状態、再試行回数、次回日時を別のトランザクションで記録する。定期処理は再起動後も期限と状態を再判定する。

画像の保存先は `uploads/images/` 配下の `memo/`、`diary/`、`sub-diary/` とし、静的公開しない。画像の変換とファイル操作はDB更新の外で行う。ファイルの保存後、`AttachmentService` がDB登録の直前に親の行をロックし、所有者・削除状態・期限・添付枚数を再確認する。削除待ち・失敗中も含めて4枚を超える場合やDB登録に失敗した場合は、今回保存したファイルだけを削除する。

### 5.4 定期処理と再起動（NFR-14／UC-14・34・36）

- `CleanupScheduler` は期限切れメモ、両ゴミ箱、古紙、削除待ち画像を別々に処理する。再起動後もDB上の期限と状態から対象を抽出し、処理直前に再確認する。
- `WastepaperService.getPapers` は投稿完了から24時間に達した古紙を、定期削除前でも返さない。ゴミ箱は移動から30日に達した時点で復元を拒否する。
- 画像の削除要求をDBに記録してコミットした後、`ImageService` がファイルを削除する。成功時は `AttachmentService` が管理行を削除する。失敗時は `FAILED` と再試行情報を記録し、次回処理で再開する。再起動後も、完全削除の要求が残っている記録を再確認する。関連画像が残っていなければ親の完全削除を続行する。画像単独の削除では親を削除しない。
