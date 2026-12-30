# DTO設計

[RD-010 クラス構成・DTO設計](https://github.com/Recollection-Room-Team/Recollection_Room/issues/12)

[外部インターフェース設計](../02_design/23_external_interfaces.md)に対応するAPI-001〜046と一括復元について、Javaで受け取る項目、型、入力条件、画面へ返す項目を定める。処理を担当するクラスは[クラス構成](25_class_structure.md)を参照する。

**読み方**　第2章でAPI番号からクラス名を探し、第3章で入力項目、第4章で返却項目を確認する。メモ・日記の一括復元は第5章にまとめる。

[1. 基本方針](#1-データの受け渡し) ・ [2. API対応表](#2-apiとdtoの対応) ・ [3. 入力](#3-入力項目とチェック内容) ・ [4. 応答](#4-応答画面表示用の項目) ・ [5. 一括復元](#5-選択した項目の一括復元)

## 1. データの受け渡し

| 種類 | 役割 | 例 |
| --- | --- | --- |
| Request | JSON本文を受け取る。 | `MemoUpdateRequest` |
| Form | ファイルと一緒に送られる入力項目をまとめる。 | `ImageUploadForm` |
| Response・Item | 処理結果、一覧の1件分など、画面に渡す項目を持つ。 | `UpdateResponse`、`MemoItem` |
| 画面表示用データ | Thymeleafの初期表示に必要な項目を持つ。 | `DialogueView` |
| Entity | DBに保存する値を持つ。`entity` パッケージで管理する。 | `Memo`、`Attachment` |

用途に応じて `model.form`、`model.request`、`model.response`、`model.view` に分ける。ControllerはJSONを `@RequestBody`、画像フォームを `@ModelAttribute`、パスを `@PathVariable`、クエリを `@RequestParam` で受け取る。パスやクエリだけの操作には、原則として専用の入力クラスを作らない。

### 1.1 メモを更新する例

`PUT /api/v1/memos/15` の場合、`memoId` はパスから、`userId` はログイン情報から得る。以下のJSONを `MemoUpdateRequest` として受け取る。

```json
{
  "title": "買い物",
  "content": "牛乳と卵を買う",
  "autoDelete": true,
  "durationHours": 24,
  "tagIds": [3, 5],
  "version": 0
}
```

更新に成功すると `UpdateResponse` を返す。作成日時は変わらない。次の更新には応答の `version` を使用する。

```json
{
  "success": true,
  "updatedAt": "2026-04-10T16:05:00+09:00",
  "version": 1
}
```

### 1.2 共通ルール

- IDは `Long` の正の整数、版番号は `Long` の0以上の整数とする。ID・所有者・作成日時・更新日時を新規登録の本文から設定しない。添付先など、既存データを指定するIDは本人のものか確認する。
- 日付は `LocalDate`（例 `2026-04-10`）、日時は `OffsetDateTime`（例 `2026-04-10T16:05:00+09:00`）とする。日付の切り替えは日本時間の0時とする。
- 一覧の `ListResponse<T>` は `items` という `List<T>` を1つ持つ。例えば `ListResponse<MemoItem>` の `items` はメモの配列となる。0件は `{"items":[]}` とする。
- `success` は成功時に `true` を返す項目。すべての応答に付けるわけではない。HTTP 204では本文を返さない。
- パスワード、ハッシュ値、画像の保存パスを応答に含めない。入力内容やDBの例外文をそのままエラーメッセージに使わない。パスワード・確認入力・記録の本文・画像の内容をログに残さない。
- JSON名は外部IFに合わせ、DB列名やJavaの真偽値の命名規則によって通信上の名前を変えない。所有者、確認状態、削除理由、報酬解放状況はサーバー側で決める。
- Javaの列挙型（enum）は、JSONとクエリでは定数名を文字列で送受信する。

## 2. APIとDTOの対応

担当するControllerは[クラス構成 3.1節](25_class_structure.md#31-画面表示とapi受付)を参照する。URLは共通部分 `/api/v1` を省略した。URLの `{ }` はURL内の必須項目を示す。入力欄の「—」はパス以外の入力がないことを表す。クエリとForm以外の入力クラスはJSONで受け取る。

### 2.1 アカウント・設定

関連する要件・操作　FR-01〜06・13 ／ UC-01〜05

| API・操作 | メソッド・URL | 入力（パス以外） | 成功時の応答 |
| --- | --- | --- | --- |
| **API-001**<br>アカウント登録 | POST<br>`/auth/register` | `RegisterRequest` | 201<br>`RegisterResponse` |
| **API-002**<br>ログイン | POST<br>`/auth/login` | `LoginRequest` | 200<br>`LoginResponse` |
| **API-003**<br>ログアウト | POST<br>`/auth/logout` | — | 204<br>本文なし |
| **API-004**<br>設定取得 | GET<br>`/settings` | — | 200<br>`SettingsResponse` |
| **API-005**<br>設定変更 | PUT<br>`/settings` | `SettingsRequest` | 200<br>`SuccessResponse` |

### 2.2 メモ

関連する要件・操作　FR-07〜09・11・14・15 ／ UC-06〜12・15

| API・操作 | メソッド・URL | 入力（パス以外） | 成功時の応答 |
| --- | --- | --- | --- |
| **API-006**<br>メモ一覧取得 | GET<br>`/memos` | クエリ `tagIds` | 200<br>`ListResponse<MemoItem>` |
| **API-007**<br>メモ詳細取得 | GET<br>`/memos/{memoId}` | — | 200<br>`MemoDetailResponse` |
| **API-008**<br>メモ作成 | POST<br>`/memos` | `MemoCreateRequest` | 201<br>`MemoCreateResponse` |
| **API-009**<br>メモ更新 | PUT<br>`/memos/{memoId}` | `MemoUpdateRequest` | 200<br>`UpdateResponse` |
| **API-010**<br>メモ削除 | DELETE<br>`/memos/{memoId}` | — | 200<br>`MemoDeleteResponse` |

### 2.3 メモのゴミ箱・期限切れ確認

関連する要件・操作　FR-10・12・13 ／ UC-13・14・16・17・35・36

| API・操作 | メソッド・URL | 入力（パス以外） | 成功時の応答 |
| --- | --- | --- | --- |
| **API-011**<br>メモのゴミ箱一覧取得 | GET<br>`/memo-trash` | — | 200<br>`ListResponse<MemoTrashItem>` |
| **API-012**<br>メモ復元 | POST<br>`/memo-trash/{memoId}/restore` | — | 200<br>`SuccessResponse` |
| **API-013**<br>メモ完全削除 | DELETE<br>`/memo-trash/{memoId}` | — | 204<br>本文なし |
| **API-014**<br>メモ一括完全削除 | DELETE<br>`/memo-trash` | `MemoIdsRequest` | 200<br>`DeleteCountResponse` |
| **API-015**<br>期限切れメモ取得 | GET<br>`/memos/expiration-pending` | — | 200<br>`ListResponse<PendingMemoItem>` |
| **API-016**<br>期限切れメモの処理決定 | POST<br>`/memos/expiration-decisions` | `DecisionsRequest` | 200<br>`DecisionsResponse` |

### 2.4 タグ（追加機能）

関連する要件・操作　FR-15 ／ UC-09・10

| API・操作 | メソッド・URL | 入力（パス以外） | 成功時の応答 |
| --- | --- | --- | --- |
| **API-017**<br>タグ一覧取得 | GET<br>`/tags` | — | 200<br>`ListResponse<TagItem>` |
| **API-018**<br>タグ作成 | POST<br>`/tags` | `TagRequest` | 201<br>`TagItem` |
| **API-019**<br>タグ更新 | PUT<br>`/tags/{tagId}` | `TagRequest` | 200<br>`SuccessResponse` |
| **API-020**<br>タグ削除 | DELETE<br>`/tags/{tagId}` | — | 204<br>本文なし |

### 2.5 メイン日記・サブ日記

関連する要件・操作　FR-07・16〜18・20〜22 ／ UC-18〜25

| API・操作 | メソッド・URL | 入力（パス以外） | 成功時の応答 |
| --- | --- | --- | --- |
| **API-021**<br>メイン日記一覧取得 | GET<br>`/diaries` | — | 200<br>`ListResponse<DiaryItem>` |
| **API-022**<br>メイン日記詳細取得 | GET<br>`/diaries/{diaryId}` | — | 200<br>`DiaryDetailResponse` |
| **API-023**<br>メイン日記作成 | POST<br>`/diaries` | `DiaryCreateRequest` | 201<br>`DiaryCreateResponse` |
| **API-024**<br>メイン日記更新 | PUT<br>`/diaries/{diaryId}` | `DiaryUpdateRequest` | 200<br>`UpdateResponse` |
| **API-025**<br>メイン日記削除 | DELETE<br>`/diaries/{diaryId}` | — | 200<br>`SuccessResponse` |
| **API-026**<br>サブ日記一覧取得 | GET<br>`/sub-diaries` | — | 200<br>`ListResponse<SubDiaryItem>` |
| **API-027**<br>サブ日記作成 | POST<br>`/sub-diaries` | `SubDiaryRequest` | 201<br>`SubDiaryCreateResponse` |
| **API-028**<br>サブ日記内の日記一覧取得 | GET<br>`/sub-diaries/{subDiaryId}/entries` | — | 200<br>`ListResponse<DiaryItem>` |
| **API-029**<br>サブ日記内の日記作成 | POST<br>`/sub-diaries/{subDiaryId}/entries` | `DiaryCreateRequest` | 201<br>`DiaryCreateResponse` |
| **API-030**<br>サブ日記内の日記更新 | PUT<br>`/sub-diaries/{subDiaryId}/entries/{diaryId}` | `DiaryUpdateRequest` | 200<br>`UpdateResponse` |
| **API-031**<br>サブ日記削除 | DELETE<br>`/sub-diaries/{subDiaryId}` | — | 200<br>`SuccessResponse` |
| **API-032**<br>サブ日記内の日記削除 | DELETE<br>`/sub-diaries/{subDiaryId}/entries/{diaryId}` | — | 200<br>`SuccessResponse` |

### 2.6 日記のゴミ箱

関連する要件・操作　FR-19 ／ UC-26・27・35・36

| API・操作 | メソッド・URL | 入力（パス以外） | 成功時の応答 |
| --- | --- | --- | --- |
| **API-033**<br>日記のゴミ箱一覧取得 | GET<br>`/diary-trash` | — | 200<br>`ListResponse<DiaryTrashItem>` |
| **API-034**<br>日記復元 | POST<br>`/diary-trash/{diaryId}/restore` | クエリ `targetType` | 200<br>`SuccessResponse` |
| **API-035**<br>日記完全削除 | DELETE<br>`/diary-trash/{diaryId}` | クエリ `targetType` | 204<br>本文なし |
| **API-036**<br>日記一括完全削除 | DELETE<br>`/diary-trash` | `DiaryTargetsRequest` | 200<br>`DeleteCountResponse` |

### 2.7 記録日数・報酬・過去の想起

関連する要件・操作　FR-22〜24 ／ UC-18・20・28・29

| API・操作 | メソッド・URL | 入力（パス以外） | 成功時の応答 |
| --- | --- | --- | --- |
| **API-037**<br>月間記録状況取得 | GET<br>`/diary-progress` | クエリ `year`、`month` | 200<br>`ProgressResponse` |
| **API-038**<br>管理者くんの日記解放状況取得 | GET<br>`/manager-diaries` | クエリ `year`、`month` | 200<br>`RewardPagesResponse` |
| **API-039**<br>管理者くんの日記取得 | GET<br>`/manager-diaries/{diaryId}` | — | 200<br>`RewardPageResponse` |
| 未通知報酬の取得（案） | GET<br>`/manager-diaries/notifications/pending` | — | 200<br>`ListResponse<PendingRewardItem>` |
| 通知済みへの更新（案） | PUT<br>`/manager-diaries/{diaryId}/notification` | — | 204<br>本文なし |
| **API-040**<br>過去の日記情報取得 | GET<br>`/diaries/memories` | クエリ `date` | 200<br>`MemoriesResponse` |

### 2.8 古紙

関連する要件・操作　FR-25〜28 ／ UC-31〜34

| API・操作 | メソッド・URL | 入力（パス以外） | 成功時の応答 |
| --- | --- | --- | --- |
| **API-041**<br>古紙投稿 | POST<br>`/wastepapers` | `WastepaperRequest` | 201<br>`WastepaperCreateResponse` |
| **API-042**<br>古紙一覧取得 | GET<br>`/wastepapers` | — | 200<br>`ListResponse<WastepaperItem>` |
| **API-043**<br>古紙一括削除 | DELETE<br>`/wastepapers` | — | 204<br>本文なし |

### 2.9 画像

関連する要件・操作　FR-07 ／ UC-30

| API・操作 | メソッド・URL | 入力（パス以外） | 成功時の応答 |
| --- | --- | --- | --- |
| **API-044**<br>画像アップロード | POST<br>`/images` | `ImageUploadForm` | 201<br>`ImageUploadResponse` |
| **API-045**<br>画像取得 | GET<br>`/images/{imageId}` | — | 200<br>画像データ |
| **API-046**<br>画像削除 | DELETE<br>`/images/{imageId}` | — | 204<br>本文なし |

## 3. 入力項目とチェック内容

「必須」は省略不可、「任意」は省略可、「条件付き」は表内の条件で判断する。Controllerでは `@Valid` などで形式を確認する。リスト内の各要素も検証する。Serviceでは所有者・重複・期限・記事の所属など、DBの状態によって変わる条件を確認する。

### 3.1 パスとクエリ

| 項目 | Javaの型 | 必須 | 用途 |
| --- | --- | --- | --- |
| `memoId`、`tagId`、`imageId` | `Long` | 必須 | 各URLで操作するメモ、タグ、画像を指定する。 |
| `diaryId` | `Long` | 必須 | 通常は日記記事ID。034・035では種別に応じた対象ID、039と通知済みへの更新では報酬ページIDを表す。 |
| `subDiaryId` | `Long` | 必須 | サブ日記フォルダID。030・032では記事の所属も確認する。 |
| `tagIds` | `List<Long>` | 任意 | 006の絞り込み。例 `?tagIds=3&tagIds=5`。省略時は本人の対象メモ全件。 |
| `targetType` | `DiaryTargetType` | 必須 | 034・035で `ENTRY`（記事）または `BOOK`（サブ日記フォルダ）を指定する。 |
| `year`、`month` | `Integer` | 必須 | 037・038の対象年と月。月は1〜12。 |
| `date` | `LocalDate` | 必須 | 040の対象日。日本時間で1年前の同月同日。 |

例として `POST /api/v1/diary-trash/8/restore?targetType=BOOK` はフォルダ8の個別復元である。`ENTRY` なら記事8を指す。

### 3.2 アカウント・設定・名称

| クラス | 項目 | Javaの型 | 必須 | チェック内容 |
| --- | --- | --- | --- | --- |
| `RegisterRequest` | `email` | `String` | 必須 | 前後の空白を除去して小文字に統一する。メール形式、254文字以内、登録済みでないこと。 |
| `RegisterRequest` | `password` | `String` | 必須 | 8〜64文字。英大文字・小文字・数字・記号の全種類を必須にしない。確認一致後にハッシュ化する。 |
| `RegisterRequest` | `passwordConfirmation` | `String` | 必須 | 8〜64文字。`password` と完全一致すること。保存・応答の対象外。 |
| `LoginRequest` | `email` | `String` | 必須 | 登録と同じ正規化を行い、メール形式と254文字以内を確認する。 |
| `LoginRequest` | `password` | `String` | 必須 | 登録済みの認証情報と照合する。 |
| `SettingsRequest` | `confirmationMode` | `ConfirmationMode` | 必須 | `AUTO`（おまかせ、初期値）または `CONFIRM`（確認する）。 |
| `TagRequest` | `name` | `String` | 必須 | 前後の空白を除去し、空でなく100文字以内。本人のタグ内で重複不可。 |
| `SubDiaryRequest` | `name` | `String` | 必須 | 前後の空白を除去し、空でなく100文字以内。本人の利用中のサブ日記名と重複不可。 |

**登録（API-001／FR-01）**　確認入力は必須。バリデーション設計の `password_confirmation` に対応するJSON名を `passwordConfirmation` とする。確認用の値は照合だけに使用し、Entityに持たせない。メールアドレスの正規化はパスワードには適用しない。

| 登録時の確認項目 | 受け付ける例 | 拒否する例 |
| --- | --- | --- |
| メールアドレス | 正規化後に形式が正しく254文字以内で未登録 | 255文字以上、形式不正、正規化後に既存アドレスと一致 |
| パスワード長 | 8文字、64文字 | 7文字、65文字 |
| 確認入力 | パスワードと完全一致 | 省略、空文字、不一致 |

**設定（API-004・005・015／FR-05・13）**　ログイン後の日記側への切り替えには、パスワード入力や追加認証設定の項目を設けない。`CONFIRM` から `AUTO` へ変更するときはAPI-015の対象件数を確認し、1件以上なら移動件数を示す。キャンセル時はAPI-005を送らない。

### 3.3 メモ・日記記事の保存

以下の表で「共通」は `MemoCreateRequest`、`MemoUpdateRequest`、`DiaryCreateRequest`、`DiaryUpdateRequest` の4クラスを指す。メインとサブの記事には同じ入力クラスを使用する。

| 対象 | 項目 | Javaの型 | 必須 | チェック内容 |
| --- | --- | --- | --- | --- |
| 共通 | `title` | `String` | 条件付き | 255文字以内。タイトルと本文の少なくとも一方に入力が必要。 |
| 共通 | `content` | `String` | 条件付き | 10,000文字以内。タイトルを入力した場合は空文字を許可する。画像だけの保存は不可。 |
| メモ更新・記事更新 | `imageIds` | `List<Long>` | 任意 | 更新対象に添付済みの画像IDのみ指定できる。 |
| メモ作成・更新 | `autoDelete` | `Boolean` | 必須 | 自動削除の有無。`false` と未入力を区別する。 |
| メモ作成・更新 | `durationHours` | `Integer` | 条件付き | `autoDelete=true` なら24または72。画面の初期値は24。未送信は入力エラーとする。無効なら省略する。期間変更は解除後の再設定で行う。 |
| メモ作成・更新 | `tagIds` | `List<Long>` | 任意 | 本人のタグIDの一覧。同じIDの重複不可。作成時に省略した場合はタグなし。更新時の扱いは下表のとおり。 |
| メモ更新・記事更新 | `version` | `Long` | 必須 | 詳細取得時または直前の保存成功時の値。作成時には送らない。 |

| メモ更新時のJSON | 更新後のタグ |
| --- | --- |
| `tagIds` を省略 | 変更しない。 |
| `"tagIds": []` | すべて解除する。 |
| `"tagIds": [3, 5]` | IDが3と5のタグに付け替える。 |

`tagIds` は省略と空配列を区別するため、受け取り時に空配列で初期化しない。`MemoCreateRequest` と `DiaryCreateRequest` に `imageIds` は含めない。更新時の `imageIds` は添付済み画像の照合に使い、空配列や一部のIDの省略で削除しない。

**自動保存（FR-08・17／UC-06・07・20・21）**

1. 入力停止から約1秒後、メモはAPI-008、メイン記事はAPI-023、サブ記事はAPI-029で初回保存する。
2. 保存中に入力が続いたら応答を待つ。受け取ったIDと `version` で、最新の入力をそれぞれAPI-009・024・030へ送る。古い応答で編集欄を上書きしない。
3. アプリ内で画面を移動するときは、最新の入力が保存されるまで待つ。保存失敗時（SC-29）は編集画面に留まり、入力内容を画面上に保持して失敗を通知する。利用者は手動で再試行でき、通信復旧後は自動で再保存を試みる。
4. 初回保存の応答が届かず作成結果が分からない場合は自動でPOSTを再送せず、一覧を再取得し、利用者が保存状況を確認してから再試行する。
5. 編集競合時（SC-33）は自動保存を止め、入力を保持して上書きか再読み込みを選べるようにする。上書き時も確認した最新版の `version` を送る。
6. ブラウザ終了時は可能な限り保存を試みる。保存できなかった変更は破棄し、次回は最後にサーバーへの保存が成功した内容を表示する。初回保存に一度も成功していない新規データは破棄する。

未入力のタイトル・本文は空文字で扱う。両方が空なら新規作成は行わず、既存記録では削除確認に進む。削除を選んだ場合だけAPI-010・025・032を使い、キャンセル時は編集画面に留まる。空の更新リクエストが届いてもサーバーは暗黙に削除しない。画像の追加と削除にはAPI-044・046を使い、`imageIds` から別の記録に画像を移さない。

### 3.4 期限切れの回答とゴミ箱

| クラス | 項目 | Javaの型 | 必須 | チェック内容 |
| --- | --- | --- | --- | --- |
| `DecisionsRequest` | `decisions` | `List<DecisionItem>` | 必須 | API-015で提示した全件の回答。空配列、IDの重複、回答漏れ、提示外のIDを認めない。 |
| `DecisionItem` | `memoId` | `Long` | 必須 | 確認対象のメモID。 |
| `DecisionItem` | `action` | `ExpirationAction` | 必須 | `KEEP`（残す）または `DELETE`（消す）。 |
| `MemoIdsRequest` | `memoIds` | `List<Long>` | 必須 | 一括復元または一括完全削除（API-014）の対象メモIDを1件以上指定する。同一IDの重複不可。 |
| `DiaryTargetsRequest` | `targets` | `List<DiaryTarget>` | 必須 | 一括復元または一括完全削除（API-036）の対象記事・フォルダを1件以上指定する。同じ種別とIDの組の重複不可。 |
| `DiaryTarget` | `targetType` | `DiaryTargetType` | 必須 | `ENTRY` または `BOOK`。 |
| `DiaryTarget` | `targetId` | `Long` | 必須 | 種別に対応する記事IDまたはフォルダID。 |

全件を「残す」「消す」にする場合も、各メモのIDと回答を列挙する。API-016では重複を確認した後、回答に含まれるメモIDの集合と、API-015で提示してセッションに保持したメモIDの集合を照合する。回答が不足している場合は422を返し、処理を確定しない。提示後に期限を迎えたメモは次回の確認対象とする。

**API-016の入力例**　確認対象がメモ15と18の2件なら、2件目の回答がそろった時点で1回だけ送る。1件目の選択時には送らない。

```json
{
  "decisions": [
    { "memoId": 15, "action": "KEEP" },
    { "memoId": 18, "action": "DELETE" }
  ]
}
```

### 3.5 古紙・画像

| クラス | 項目 | Javaの型 | 必須 | チェック内容 |
| --- | --- | --- | --- | --- |
| `WastepaperRequest` | `content` | `String` | 必須 | 本文は必須で10,000文字以内。「手放す」を選ぶまで送信せず、離脱時も自動保存しない。タイトル、画像、期限は送らない。 |
| `ImageUploadForm` | `file` | `MultipartFile` | 必須 | 1回1枚。JPEG・PNG・GIF・WebP・HEIC・HEIF。実ファイルの形式と拡張子の整合を検証する。 |
| `ImageUploadForm` | `targetType` | `String` | 必須 | `MEMO` または `DIARY`。ゴミ箱の種別とは区別する。 |
| `ImageUploadForm` | `targetId` | `Long` | 必須 | 保存済みのメモIDまたは記事ID。サブ日記でもフォルダIDは使わない。 |

初回保存前の画像はブラウザで保持する。保存後にIDを取得し、`multipart/form-data` で送る。HEIC・HEIFはJPEGに変換後、ほかの形式はそのまま容量を確認する。1枚10MB以下、1記録4枚までとする。添付先の行をロックして枚数を再確認し、上限に達していたら5枚目を登録しない。送信に失敗した画像だけを再試行する。

## 4. 応答・画面表示用の項目

表の各項目は `項目名 (Javaの型)` の順に示す。配列が空の場合は空配列を返す。`null` を返す条件は補足欄に記載する。

### 4.1 共通・認証・設定

| クラス | フィールドと型 | 補足 |
| --- | --- | --- |
| `SuccessResponse` | `success` (`Boolean`) | 成功だけを通知する操作に共通。 |
| `UpdateResponse` | `success` (`Boolean`)<br>`updatedAt` (`OffsetDateTime`)<br>`version` (`Long`) | メモ・日記記事の更新結果。作成日時は返さない。 |
| `DeleteCountResponse` | `success` (`Boolean`)<br>`deletedCount` (`Integer`) | 実際に完全削除した件数。削除待ちの件数を完了として含めない。 |
| `ErrorResponse` | `message` (`String`) | 画面に表示する説明。HTTPステータスは応答側で設定する。 |
| `RegisterResponse` | `success` (`Boolean`)<br>`userId` (`Long`)<br>`createdAt` (`OffsetDateTime`)<br>`updatedAt` (`OffsetDateTime`) | 登録後は自動ログインする。 |
| `LoginResponse` | `success` (`Boolean`)<br>`userId` (`Long`) | セッションで認証状態を管理する。 |
| `SettingsResponse` | `confirmationMode` (`ConfirmationMode`) | 利用者ごとに全自動削除メモへ適用する設定値 `AUTO` または `CONFIRM`。 |

### 4.2 メモ・タグ・期限切れの確認

| クラス | フィールドと型 | 補足 |
| --- | --- | --- |
| `MemoItem` | `memoId` (`Long`)<br>`title` (`String`)<br>`createdAt` (`OffsetDateTime`)<br>`updatedAt` (`OffsetDateTime`)<br>`autoDelete` (`Boolean`)<br>`contentPreview` (`String`) | 更新日時の降順。削除済み・期限切れを除外する。タイトルが空なら本文の冒頭を代わりに表示する（FR-14）。 |
| `MemoDetailResponse` | `memoId` (`Long`)<br>`title` (`String`)<br>`content` (`String`)<br>`images` (`List<ImageItem>`)<br>`tags` (`List<TagItem>`)<br>`autoDelete` (`Boolean`)<br>`durationHours` (`Integer`)<br>`createdAt` (`OffsetDateTime`)<br>`updatedAt` (`OffsetDateTime`)<br>`version` (`Long`) | 自動削除が無効なら `durationHours` は `null`。画像とタグは配列で渡す。 |
| `MemoCreateResponse` | `memoId` (`Long`)<br>`success` (`Boolean`)<br>`createdAt` (`OffsetDateTime`)<br>`updatedAt` (`OffsetDateTime`)<br>`version` (`Long`) | 初回保存の結果。版番号は0から始める。 |
| `MemoDeleteResponse` | `success` (`Boolean`)<br>`deletedAt` (`OffsetDateTime`) | ゴミ箱へ移動した日時。 |
| `TagItem` | `tagId` (`Long`)<br>`name` (`String`) | 一覧・作成結果・メモ詳細で共有する。 |
| `MemoTrashItem` | `memoId` (`Long`)<br>`title` (`String`)<br>`deletedAt` (`OffsetDateTime`)<br>`purgeAt` (`OffsetDateTime`) | 削除日時の降順。移動日時と30日後の完全削除予定日時。 |
| `PendingMemoItem` | `memoId` (`Long`)<br>`title` (`String`)<br>`content` (`String`)<br>`expiresAt` (`OffsetDateTime`) | ホームを開いた時点で期限に達した未回答分。前日以前も含める。 |
| `DecisionsResponse` | `results` (`List<DecisionResult>`) | API-016の処理結果。配列名は `results`。 |
| `DecisionResult` | `memoId` (`Long`)<br>`result` (`String`) | 通常は永続化が `KEPT`、ゴミ箱移動が `TRASHED`。 |

`contentPreview` は一覧に表示する本文の抜粋。本文が空のときは空文字を返す。代替表示の文字列は `title` に保存しない。

**API-016の通常応答例**

```json
{
  "results": [
    { "memoId": 15, "result": "KEPT" },
    { "memoId": 18, "result": "TRASHED" }
  ]
}
```

別端末で「おまかせ」に変更され、自動でゴミ箱に移動したメモは、「残す」なら復元可能期間内で完全削除が始まっていなければ永続化して `KEPT`、「消す」なら再移動せず `TRASHED` とする。手動削除・完全削除されたメモは「残す」を選んでも復元しない。手動削除の場合は削除済み、完全削除の場合は復元できないことを利用者に伝える。

### 4.3 日記記事・フォルダ・ゴミ箱

| クラス | フィールドと型 | 補足 |
| --- | --- | --- |
| `DiaryItem` | `diaryId` (`Long`)<br>`title` (`String`)<br>`createdAt` (`OffsetDateTime`)<br>`updatedAt` (`OffsetDateTime`)<br>`contentPreview` (`String`) | メインとサブで共有し、更新日時の降順で表示する。タイトルが空なら作成日を表示する（FR-20）。 |
| `DiaryDetailResponse` | `diaryId` (`Long`)<br>`title` (`String`)<br>`content` (`String`)<br>`images` (`List<ImageItem>`)<br>`createdAt` (`OffsetDateTime`)<br>`updatedAt` (`OffsetDateTime`)<br>`version` (`Long`) | メイン記事はAPI-022。サブ記事の初期表示には同じ型を使う（4.6節）。 |
| `DiaryCreateResponse` | `diaryId` (`Long`)<br>`success` (`Boolean`)<br>`createdAt` (`OffsetDateTime`)<br>`updatedAt` (`OffsetDateTime`)<br>`version` (`Long`) | メイン・サブ共通。`diaryId` は新しい記事のID。 |
| `SubDiaryItem` | `subDiaryId` (`Long`)<br>`name` (`String`)<br>`createdAt` (`OffsetDateTime`) | フォルダ一覧の1件分。 |
| `SubDiaryCreateResponse` | `subDiaryId` (`Long`)<br>`name` (`String`) | フォルダ作成結果。記録日数には加算しない。 |
| `DiaryTrashItem` | `targetType` (`DiaryTargetType`)<br>`targetId` (`Long`)<br>`title` (`String`)<br>`deletedAt` (`OffsetDateTime`)<br>`purgeAt` (`OffsetDateTime`) | 削除日時の降順。`title` は記事タイトルまたはフォルダ名。連動削除された記事は別の行にしない。 |

### 4.4 記録日数・報酬・過去の想起

| クラス | フィールドと型 | 補足 |
| --- | --- | --- |
| `ProgressResponse` | `recordDays` (`Integer`)<br>`dates` (`List<LocalDate>`)<br>`moonStage` (`Integer`)<br>`starCount` (`Integer`) | 記録日数と日付一覧。月の段階は0〜15。15日を超えても日数の集計は続ける。 |
| `RewardPagesResponse` | `year` (`Integer`)<br>`month` (`Integer`)<br>`pages` (`List<RewardPageItem>`)<br>`archiveUnlocked` (`Boolean`) | ページごとの解放状況と過去月の閲覧可否。 |
| `RewardPageItem` | `diaryId` (`Long`)<br>`pageNumber` (`Integer`)<br>`unlocked` (`Boolean`) | 報酬ページIDと1〜3のページ番号。本文は含めない。 |
| `RewardPageResponse` | `diaryId` (`Long`)<br>`year` (`Integer`)<br>`month` (`Integer`)<br>`pageNumber` (`Integer`)<br>`content` (`String`) | 該当ページの閲覧権限を確認した場合のみ本文を返す。 |
| `PendingRewardItem`（案） | `diaryId` (`Long`)<br>`year` (`Integer`)<br>`month` (`Integer`)<br>`pageNumber` (`Integer`) | 本人の未通知報酬のページID、対象年月、ページ番号。本文は含めない。 |
| `MemoriesResponse` | `date` (`LocalDate`)<br>`hasRecords` (`Boolean`)<br>`items` (`List<MemoryItem>`) | 対象日、提示する記事の有無と一覧。該当なしなら `false` と空配列。 |
| `MemoryItem` | `diaryId` (`Long`)<br>`title` (`String`)<br>`subDiaryId` (`Long`) | 本文・画像は返さない。メイン記事は `subDiaryId` が `null`。 |

記録日数は、メイン・サブを合わせてその日に初めて記事を作成したときだけ1日加算する。編集、フォルダ作成、古紙の投稿は加算対象外。記事を削除しても日数は減らさない。1・7・15日で当月の第1〜3ページを順に解放し、いずれかの月に15日を達成すると登録前も含む公開済みの過去月のアーカイブを解放する。当月の未解放ページは引き続き閲覧できない。API-038の `unlocked` はページ個別の解放と過去月のアーカイブ権限を考慮し、API-039も同じ条件で判定する。

新規記事の初回保存で解放した報酬は未通知とし、編集中は通知も自動遷移も行わない。日記側ホーム（SC-14）を開くたびに、前月以前を含む本人の未通知分を取得する。各ページの解放通知と管理者くんの台詞を表示した後、そのページの `diaryId` を指定して通知済みに更新する。保存や取得だけでは通知済みにしない。表示前にブラウザを閉じた場合は次回の表示対象に残し、通知済みのページは再通知しない。

通知用APIのメソッド・URL・DTO名・項目名は外部IF設計3.7節に合わせた案とし、API番号を含めてAPI一覧と調整する。

### 4.5 古紙・画像

| クラス | フィールドと型 | 補足 |
| --- | --- | --- |
| `WastepaperCreateResponse` | `success` (`Boolean`)<br>`wastepaperId` (`Long`)<br>`postedAt` (`OffsetDateTime`)<br>`expiresAt` (`OffsetDateTime`) | 投稿完了から24時間後を期限とする。 |
| `WastepaperItem` | `wastepaperId` (`Long`)<br>`content` (`String`)<br>`postedAt` (`OffsetDateTime`) | 投稿日時の降順。期限到達分は定期削除前でも除外する。残り時間は表示しない。 |
| `ImageItem` | `imageId` (`Long`)<br>`imageUrl` (`String`) | メモ・日記記事の詳細に含める画像1枚分。 |
| `ImageUploadResponse` | `success` (`Boolean`)<br>`imageId` (`Long`)<br>`imageUrl` (`String`) | 添付後に表示する画像の取得URLを返す。 |

API-045は画像本体を返すため、JSONのDTOを作らない。例として `imageUrl` は `/api/v1/images/81` となる。直接URLを指定した場合も、ログイン状態と添付先の所有者を毎回確認する。

### 4.6 Thymeleafで使う表示用データ

初期表示時は、ControllerがSpring MVCの `Model` に必要なデータだけを渡す。画面に一覧を渡した場合、表示直後に同じ一覧をAPIで再取得しない。

| 画面 | Modelの属性名 | 型 | 表示内容 |
| --- | --- | --- | --- |
| 共通・ヘルプ | `dialogue`、`helpItems` | `DialogueView`、`List<DialogueView>` | 初回案内、利用状況に合う台詞、操作方法 |
| メモ側ホーム | `memos` | `List<MemoItem>` | 通常のメモのみ。回答待ちはAPI-015で取得 |
| メモ編集 | `memo`、`availableTags` | `MemoDetailResponse`、`List<TagItem>` | 編集内容、選択可能なタグ |
| 日記側ホーム | `progress`、`books`、`entries` | `ProgressResponse`、`List<SubDiaryItem>`、`List<DiaryItem>` | 月の状態、サブ日記、メイン記事。未通知報酬は通知用API（案）、想起はAPI-040で別途取得 |
| 日記記事の閲覧・編集 | `entry` | `DiaryDetailResponse` | メイン・サブ共通。サブ記事は親と記事の所属を検証して本文・画像・版番号を渡す |
| 設定 | `settings` | `SettingsResponse` | 本人の確認モード |

`DialogueView` は `dialogueKey`（`String`、台詞の識別キー）と `text`（`String`、表示する文章）を持つ。メモ側の画面には日記・古紙の内容を渡さない。

### 4.7 エラー応答

APIのエラーは、画面表示用の `message` を持つ `ErrorResponse` をJSONで返す。認証処理でController到達前に拒否した場合も同じ形式で返す。

| HTTP | 代表例 | 画面の扱い |
| --- | --- | --- |
| 400 | JSONの構文不正、パラメータの型の不一致 | 送信内容の確認を促す。 |
| 401 | 未認証・セッション切れ・ログイン失敗 | 登録の有無を明かさず、ログインを案内する。 |
| 403 | 未解放の報酬ページ | 本文を表示せず、閲覧できないと伝える。 |
| 404 | 対象が存在しない、または他の利用者の記録・画像を指定した | どちらの場合も対象が見つからないと伝える。 |
| 409 | メール重複、編集競合、復元済みデータの再復元、復元期限超過 | 対象の操作に応じて再入力、内容の選択、復元不可の通知を行う。 |
| 413・415 | 画像の容量超過・非対応形式 | 対象の画像と理由を示し、再選択を促す。 |
| 422 | 必須項目の未入力、文字数超過、回答不足、画像の枚数超過・変換失敗 | 入力や選択を保持し、修正箇所を示す。 |
| 500 | 保存・取得などの失敗 | 成功や一覧0件と区別し、内部の例外文を返さない。 |

例えばAPI-009で版番号が異なる場合は、HTTP 409と次の `ErrorResponse` を返す。画面では入力を残し、自動保存を停止する。利用者が上書きを選んだ場合は、確認した最新版の版番号を使って再送する。

```json
{
  "message": "ほかの端末で更新されています。使用する内容を選んでください。"
}
```

## 5. 選択した項目の一括復元

**機能要件（FR-10・19／UC-17・27）**　メモ側・日記側で個別復元と複数選択による一括復元を提供する。個別・一括とも復元の確認画面は挟まない。選択モードでは全選択・全解除ができる。自動削除メモは永続メモに戻す。ゴミ箱に移してから30日を経過した対象と、完全削除を開始した対象は復元できない。フォルダを戻す場合は、そのフォルダと一緒に削除した記事・画像も戻す。以前に個別削除した記事は戻さない。

| 対象 | メソッド・URL | 入力クラス | リクエスト本文の例 |
| --- | --- | --- | --- |
| メモ側 | `POST /api/v1/memo-trash/restore` | `MemoIdsRequest` | `{"memoIds":[15,18]}` |
| 日記側 | `POST /api/v1/diary-trash/restore` | `DiaryTargetsRequest` | `{"targets":[{"targetType":"ENTRY","targetId":8},{"targetType":"BOOK","targetId":8}]}` |
