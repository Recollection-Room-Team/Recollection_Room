# API一覧

# 外部API一覧

| ID | 名称 | 分類 | 用途 | 関連機能 |
| --- | --- | --- | --- | --- |
| EXT-API-001 | Spring Boot | FW | バックエンド開発 | 全機能 |
| EXT-API-002 | Spring Security | FW | 認証・認可 | アカウント管理 |
| EXT-API-003 | Spring Data JPA | FW | DB操作 | 全データ管理 |
| EXT-API-004 | PostgreSQL | DBMS | データ管理 | 全データ管理 |
| EXT-API-005 | BCrypt | ライブラリ・方式 | パスワード保護 | アカウント管理 |
| EXT-API-006 | Fetch API | Web API | HTTP通信 | 全機能 |

<BR>
<BR>


# 自作API一覧


## **API-001**

### **目的**

アカウントの作成

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| アカウント登録 | POST | `/api/v1/auth/register` | なし | なし | メールアドレス<BR>パスワード<br>パスワード確認 | 登録結果<BR>利用者ID<BR>作成日時<BR>更新日時 | 201 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 409 | 登録済みのメールアドレスが入力された |
| 422 | 必須項目が未入力、または入力形式が不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02
- USR-03

### **関連機能要件ID**

- FR-01

## **API-002**

### **目的**

アカウントへのログイン

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ログイン | POST | `/api/v1/auth/login` | なし | なし | メールアドレス<BR>パスワード | 認証結果<BR>利用者ID | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | メールアドレスまたはパスワードが不正 |
| 422 | 必須項目が未入力 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02
- USR-03

### **関連機能要件ID**

- FR-02

## **API-003**

### **目的**

アカウントからのログアウト

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ログアウト | POST | `/api/v1/auth/logout` | なし | なし | なし | なし | 204 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02
- USR-03

### **関連機能要件ID**

- FR-03

## **API-004**

### **目的**

利用者の設定情報を取得する

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 設定取得 | GET | `/api/v1/settings` | なし | なし | なし | 削除前の確認モード | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02
- USR-03

### **関連機能要件ID**

- FR-05

## **API-005**

### **目的**

利用者の設定情報を変更する

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 設定変更 | PUT | `/api/v1/settings` | なし | なし | 削除前の確認モード | 変更結果 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | 認証されていない |
| 422 | 設定値が不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02
- USR-03

### **関連機能要件ID**

- FR-05

### **メモ管理**

## **API-006**

### **目的**

メモ一覧の取得

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メモ一覧取得 | GET | `/api/v1/memos` | なし | タブの絞り込み条件 | なし | メモID<BR>タイトル<BR>本文抜粋<BR>作成日時<BR>更新日時<BR>自動削除状態 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-14

## **API-007**

### **目的**

メモの詳細取得

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メモ詳細取得 | GET | `/api/v1/memos/{memoId}` | memoId | なし | なし | メモID<BR>タイトル<BR>本文<BR>画像情報<BR>タグ情報<BR>自動削除設定<BR>作成日時<BR>更新日時<BR>版番号 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象のメモが存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-08
- FR-14

## **API-008**

### **目的**

メモの新規作成

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メモ作成 | POST | `/api/v1/memos` | なし | なし | タイトル<BR>本文<BR>画像ID<BR>タグID<BR>自動削除設定 | 作成したメモID<BR>保存結果<BR>作成日時<BR>更新日時<BR>版番号 | 201 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | 認証されていない |
| 404 | 指定した画像・タグが存在しない |
| 422 | 入力内容が不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-07
- FR-08
- FR-11
- FR-15

## **API-009**

### **目的**

メモの編集・自動保存

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メモ更新 | PUT | `/api/v1/memos/{memoId}` | memoId | なし | タイトル<BR>本文<BR>画像ID<BR>タグID<BR>自動削除設定<BR>更新前の更新日時<BR>更新前の版番号 | 更新結果<BR>最新の更新日時 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | 認証されていない |
| 404 | 対象のメモが存在しない |
| 409 | 別端末でメモが更新されている、または削除されている |
| 422 | 入力内容が不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-07
- FR-08
- FR-11
- FR-15

## **API-010**

### **目的**

メモの手動削除

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メモ削除 | DELETE | `/api/v1/memos/{memoId}` | memoId | なし | なし | 削除結果<BR>ゴミ箱への移動日時 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象のメモが存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-09

## **API-011**

### **目的**

メモのゴミ箱一覧を取得する

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メモのゴミ箱一覧取得 | GET | `/api/v1/memo-trash` | なし | なし | なし | メモID<BR>タイトル<BR>削除日時<BR>完全削除予定日時 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-10

## **API-012**

### **目的**

ゴミ箱にあるメモの復元

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メモ復元 | POST | `/api/v1/memo-trash/{memoId}/restore` | memoId | なし | なし | 復元結果 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象のメモが存在しない |
| 409 | 復元可能な保存期間を過ぎている |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-10

## **API-013**

### **目的**

ゴミ箱にあるメモの完全削除

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メモ完全削除 | DELETE | `/api/v1/memo-trash/{memoId}` | memoId | なし | なし | なし | 204 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象のメモが存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-10

## **API-014**

### **目的**

ゴミ箱にあるメモの一括完全削除

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メモ一括完全削除 | DELETE | `/api/v1/memo-trash` | なし | なし | 削除対象のメモID一覧 | 削除結果<BR>削除件数 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | 削除対象の指定が不正 |
| 401 | 認証されていない |
| 404 | 指定したメモが存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-10

## **API-015**

### **目的**

自動削除期限を過ぎたメモの取得

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 期限切れメモ取得 | GET | `/api/v1/memos/expiration-pending` | なし | なし | なし | 対象メモID<BR>タイトル<BR>本文<BR>期限日時 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-12
- FR-13

## **API-016**

### **目的**

自動削除期限を過ぎたメモの処理を決定する

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 期限切れメモの処理決定 | POST | `/api/v1/memos/expiration-decisions` | なし | なし | メモID<BR>処理内容（残す・消す）の一覧 | 各メモの処理結果 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | 処理内容が不正 |
| 401 | 認証されていない |
| 404 | 対象のメモが存在しない |
| 409 | 対象メモの状態が変更されている |
| 422 | 全対象メモへの回答が完了していない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-12
- FR-13

### **タグ管理**

## **API-017**

### **目的**

タグ一覧の取得

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| タグ一覧取得 | GET | `/api/v1/tags` | なし | なし | なし | タグID<BR>タグ名 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-15

## **API-018**

### **目的**

タグの新規作成

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| タグ作成 | POST | `/api/v1/tags` | なし | なし | タグ名 | 作成したタグID<BR>タグ名 | 201 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | 認証されていない |
| 422 | タグ名が未入力、または不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-15

## **API-019**

### **目的**

タグ名の変更

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| タグ更新 | PUT | `/api/v1/tags/{tagId}` | tagId | なし | タグ名 | 更新結果 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | 認証されていない |
| 404 | 対象のタグが存在しない |
| 422 | タグ名が不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-15

## **API-020**

### **目的**

タグの削除

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| タグ削除 | DELETE | `/api/v1/tags/{tagId}` | tagId | なし | なし | なし | 204 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象のタグが存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-01
- USR-02

### **関連機能要件ID**

- FR-15

### **日記管理**

## **API-021**

### **目的**

メイン日記一覧の取得

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メイン日記一覧取得 | GET | `/api/v1/diaries` | なし | なし | なし | 日記ID<BR>タイトル<BR>本文抜粋<BR>作成日時<BR>更新日時 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-20

## **API-022**

### **目的**

メイン日記の詳細取得

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メイン日記詳細取得 | GET | `/api/v1/diaries/{diaryId}` | diaryId | なし | なし | 日記ID<BR>タイトル<BR>本文<BR>画像情報<BR>作成日時<BR>更新日時<BR>版番号 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象の日記が存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-17
- FR-20

## **API-023**

### **目的**

メイン日記の新規作成

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メイン日記作成 | POST | `/api/v1/diaries` | なし | なし | タイトル<BR>本文<BR>画像ID | 作成した日記ID<BR>保存結果<BR>作成日時<BR>更新日時<BR>版番号 | 201 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | 認証されていない |
| 404 | 指定した画像が存在しない |
| 422 | 入力内容が不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-07
- FR-17
- FR-22

## **API-024**

### **目的**

メイン日記の編集・自動保存

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メイン日記更新 | PUT | `/api/v1/diaries/{diaryId}` | diaryId | なし | タイトル<BR>本文<BR>画像ID<BR>更新前の更新日時<BR>更新前の版番号 | 更新結果<BR>最新の更新日時<BR>更新後の版番号 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | 認証されていない |
| 404 | 対象の日記が存在しない |
| 409 | 別端末で日記が更新されている |
| 422 | 入力内容が不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-07
- FR-17
- FR-22

## **API-025**

### **目的**

メイン日記の削除

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| メイン日記削除 | DELETE | `/api/v1/diaries/{diaryId}` | diaryId | なし | なし | 削除結果 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象の日記が存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-18
- FR-22

### **サブ日記管理**

## **API-026**

### **目的**

サブ日記一覧の取得

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| サブ日記一覧取得 | GET | `/api/v1/sub-diaries` | なし | なし | なし | サブ日記ID<BR>名称<BR>作成日時 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-21

## **API-027**

### **目的**

サブ日記の新規作成

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| サブ日記作成 | POST | `/api/v1/sub-diaries` | なし | なし | サブ日記名 | 作成したサブ日記ID<BR>名称 | 201 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | 認証されていない |
| 422 | サブ日記名が未入力、または不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-21

## **API-028**

### **目的**

サブ日記内の日記一覧の取得

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| サブ日記内の日記一覧取得 | GET | `/api/v1/sub-diaries/{subDiaryId}/entries` | subDiaryId | なし | なし | 日記ID<BR>タイトル<BR>本文抜粋<BR>作成日時<BR>更新日時 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象のサブ日記が存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-20
- FR-21

## **API-029**

### **目的**

サブ日記内の日記の新規作成

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| サブ日記内の日記作成 | POST | `/api/v1/sub-diaries/{subDiaryId}/entries` | subDiaryId | なし | タイトル、本文、画像ID | 作成した日記ID<BR>保存結果 | 201 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | 認証されていない |
| 404 | 対象のサブ日記または画像が存在しない |
| 422 | 入力内容が不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-07
- FR-17
- FR-21
- FR-22

## **API-030**

### **目的**

サブ日記内の日記の編集・自動保存

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| サブ日記内の日記更新 | PUT | `/api/v1/sub-diaries/{subDiaryId}/entries/{diaryId}` | subDiaryId、diaryId | なし | タイトル<BR>本文<BR>画像ID<BR>更新前の更新日時<BR>更新前の版番号 | 更新結果<BR>作成日時<BR>更新日時<BR>更新後の版番号 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | 認証されていない |
| 404 | 対象のサブ日記または日記が存在しない |
| 409 | 別端末で日記が更新されている |
| 422 | 入力内容が不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-07
- FR-17
- FR-21
- FR-22

## **API-031**

### **目的**

サブ日記の削除

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| サブ日記削除 | DELETE | `/api/v1/sub-diaries/{subDiaryId}` | subDiaryId | なし | なし | 削除結果 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象のサブ日記が存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-18
- FR-21

## **API-032**

### **目的**

サブ日記内の日記の削除

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| サブ日記内の日記削除 | DELETE | `/api/v1/sub-diaries/{subDiaryId}/entries/{diaryId}` | subDiaryId、diaryId | なし | なし | 削除結果 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象のサブ日記または日記が存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-18
- FR-21
- FR-22

### **日記のゴミ箱管理**

## **API-033**

### **目的**

日記のゴミ箱一覧を取得する

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 日記のゴミ箱一覧取得 | GET | `/api/v1/diary-trash` | なし | なし | なし | 削除対象ID<BR>日記情報<BR>削除日時<BR>完全削除予定日時 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-19

## **API-034**

### **目的**

ゴミ箱にある日記の復元

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 日記復元 | POST | `/api/v1/diary-trash/{diaryId}/restore` | diaryId | なし | なし | 復元結果 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象の日記が存在しない |
| 409 | 復元可能な保存期間を過ぎている |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-19

## **API-035**

### **目的**

ゴミ箱にある日記の完全削除

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 日記完全削除 | DELETE | `/api/v1/diary-trash/{diaryId}` | diaryId | なし | なし | なし | 204 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象の日記が存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-19

## **API-036**

### **目的**

ゴミ箱にある日記の一括完全削除

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 日記一括完全削除 | DELETE | `/api/v1/diary-trash` | なし | なし | 削除対象の日記ID一覧 | 削除結果<BR>削除件数 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | 削除対象の指定が不正 |
| 401 | 認証されていない |
| 404 | 指定した日記が存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-19

### **日記の継続記録・報酬管理**

## **API-037**

### **目的**

月ごとの日記記録状況を取得する

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 月間記録状況取得 | GET | `/api/v1/diary-progress` | なし | 対象年月（year、month） | なし | 記録日数<BR>記録済み日付<BR>月の状態<BR>星の状態 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | 対象年月の指定が不正 |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-22

## **API-038**

### **目的**

管理者くんの日記の解放状況を取得する

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 管理者くんの日記解放状況取得 | GET | `/api/v1/manager-diaries` | なし | 対象年月（year、month） | なし | 対象年月<BR>各ページの解放状態<BR>アーカイブ解放状態 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | 対象年月の指定が不正 |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-23

## **API-039**

### **目的**

管理者くんの日記の本文を取得する

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 管理者くんの日記取得 | GET | `/api/v1/manager-diaries/{diaryId}` | diaryId | なし | なし | 日記ID<BR>対象年月<BR>ページ番号<BR>本文 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 403 | 対象ページが解放されていない |
| 404 | 対象の日記が存在しない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-23

### **過去の想起**

## **API-040**

### **目的**

過去の日付に記録された日記の情報を取得する

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 過去の日記情報取得 | GET | `/api/v1/diaries/memories` | なし | 対象日付 | なし | 該当日付<BR>日記ID<BR>タイトル<BR>記録の有無 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | 日付の指定が不正 |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-24

### **古紙管理**

## **API-041**

### **目的**

古紙の新規作成・投稿

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 古紙投稿 | POST | `/api/v1/wastepapers` | なし | なし | 本文 | 投稿結果<BR>古紙ID<BR>投稿日時<BR>削除予定日時 | 201 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | リクエスト形式が不正 |
| 401 | 認証されていない |
| 422 | 本文が未入力、または不正 |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-25
- FR-26

## **API-042**

### **目的**

古紙一覧の取得

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 古紙一覧取得 | GET | `/api/v1/wastepapers` | なし | なし | なし | 古紙ID<BR>本文<BR>投稿日時 | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-25
- FR-28

## **API-043**

### **目的**

古紙の一括削除

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 古紙一括削除 | DELETE | `/api/v1/wastepapers` | なし | なし | なし | なし | 204 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 500 | サーバー内部エラー |

### **利用者ID**

- USR-02
- USR-03

### **関連機能要件ID**

- FR-27

### **画像管理**

## **API-044**

### **目的**

画像のアップロード

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 画像アップロード | POST | `/api/v1/images` | なし | なし | 画像ファイル（multipart/form-data） | 画像ID<BR>保存結果<BR>画像URL | 201 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 400 | ファイルの送信形式が不正 |
| 401 | 認証されていない |
| 413 | 画像容量が上限を超えている |
| 415 | 対応していない画像形式 |
| 422 | 画像の変換に失敗した、または添付可能枚数を超えている |
| 500 | アップロード・保存処理に失敗した |

### **利用者ID**

- USR-01
- USR-02
- USR-03

### **関連機能要件ID**

- FR-07

## **API-045**

### **目的**

アップロード済み画像の取得

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 画像取得 | GET | `/api/v1/images/{imageId}` | imageId | なし | なし | 画像データ | 200 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象の画像が存在しない |
| 500 | 画像の取得に失敗した |

### **利用者ID**

- USR-01
- USR-02
- USR-03

### **関連機能要件ID**

- FR-07

## **API-046**

### **目的**

アップロード済み画像の削除

| 項目名 | HTTPメソッド | URL | Path<BR>Parameter | Query<BR>Parameter | Request<BR>Body | Response<BR>Body | 成功時<BR>ステータス |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 画像削除 | DELETE | `/api/v1/images/{imageId}` | imageId | なし | なし | なし | 204 |

| 失敗時<BR>ステータス | エラー内容 |
| --- | --- |
| 401 | 認証されていない |
| 404 | 対象の画像が存在しない |
| 409 | 削除対象の画像が別のデータから参照されている |
| 500 | 画像の削除に失敗した |

### **利用者ID**

- USR-01
- USR-02
- USR-03

### **関連機能要件ID**

- FR-07