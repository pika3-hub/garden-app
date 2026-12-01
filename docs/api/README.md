# 外部API リファレンス（/api/v1）

AI エージェント（Hermes Agent など）から、菜園データを参照・作成・部分更新するための JSON API。
既存の Web 画面（編集はパスキーでログイン）とは**別アプリ・別ポート**で動く。エージェントが Web 画面に届かないようにするのはネットワーク側の設定で、Windows では [`firewall-windows.md`](firewall-windows.md)、エージェントと同じ Ubuntu に移した後は [`migration-to-ubuntu.md`](migration-to-ubuntu.md) の手順 6（Hermes の実行ユーザーから 5000 番への接続を拒否）が必須。
**削除はできない**（DELETE は 405）。

- 実装: `app/api/`（`create_api_app()` 専用。Web アプリには登録されない）
- curl の例: [`curl-examples.md`](curl-examples.md)
- Windows ファイアウォール: [`firewall-windows.md`](firewall-windows.md)
- Ubuntu への移設: [`migration-to-ubuntu.md`](migration-to-ubuntu.md)
- エージェント用スキル: [`hermes-skill/SKILL.md`](hermes-skill/SKILL.md)
- スマホから Hermes に依頼する LAN 内のチャット（Matrix＋Element X、構成と手順）: [`hermes-local-chat.md`](hermes-local-chat.md)
- Telegram との接続（2026-10-23 に停止。当時の記録と戻し方）: [`hermes-telegram.md`](../../../garden-app-private/docs/api/hermes-telegram.md)
- 設計書: `../garden-app-private/docs/superpowers/specs/2026-10-09-external-api-design.md`

リポジトリは公開なので、文書では IP アドレスやユーザー名を `<サーバーのIP>`・`<メインPCのIP>`・`<LANの範囲>`・`<user>`・`<リポジトリURL>`・`<転送用フォルダ>` などの記号で書く。実際の値はリポジトリの外のフォルダ（`../garden-app-private/local-env.md`）にある。

## 1. 設定と起動

`.env`（コミットしない）:

| 変数 | 既定 | 説明 |
|---|---|---|
| `API_TOKEN` | なし（必須） | Bearer トークン。**32文字以上**。無い・短いと API は起動せず Web のみ起動 |
| `API_HOST` | `127.0.0.1` | API の待受。Windows 暫定期は `0.0.0.0`、Ubuntu 移設後は `127.0.0.1` |
| `API_PORT` | `5001` | API のポート |
| `API_MAX_IMAGE_MB` | `20` | 画像1枚の上限（MB） |
| `WEB_BASE_URL` | `http://localhost:5000` | レスポンスの `web_url` / `image_url` の基準。スマホから開ける URL にする（例 `http://<メインPCのIP>:5000`） |
| `DATABASE` | `<起動ディレクトリ>/instance/garden.db` | DB の絶対パス（systemd 等で起動ディレクトリに依存しないため） |

トークンの生成:

```bash
uv run python -c "import secrets;print(secrets.token_urlsafe(32))"
```

起動は **`uv run python server.py`**（waitress。5000 で Web、`API_PORT` で API を同じプロセスで待ち受ける）。
`run.py`（開発サーバー、debug）では API は起動しない（デバッガを LAN に晒さないため）。

## 2. リクエスト

- すべてのリクエストに `Authorization: Bearer <API_TOKEN>`
- JSON: `Content-Type: application/json` で本文に JSON オブジェクト
- 画像付き: `multipart/form-data`
  - `data` パーツ: JSON 文字列（JSON リクエストの本文と同じ構造）
  - `image`: 本体画像（1枚）
  - `extra_images`: 追加画像（複数可。補足情報として添付される）
- 空文字・`null` は「値を消す」（必須項目なら 422）
- 知らない項目・読み取り専用の項目を送ると 422（打ち間違いで更新したつもりになる事故を防ぐ）
- 日付は `YYYY-MM-DD`。数値に単位を付けない（`"quantity": 300, "unit": "g"`）。数字の文字列（`"300"`）は受け付ける

## 3. レスポンス

```json
// 単体（POST 201 / GET・PATCH 200）
{"ok": true, "data": {"id": 5, "...": "...", "web_url": "http://…:5000/plantings/5"}}
// 一覧
{"ok": true, "data": [...], "meta": {"total": 12, "limit": 50, "offset": 0}}
// エラー
{"ok": false, "error": {"code": "validation_error", "message": "入力内容に誤りがあります（2件）",
  "details": [{"field": "planted_date", "reason": "YYYY-MM-DD 形式の実在する日付で指定してください（例: 2026-10-09）", "value": "10/9"}]}}
```

| HTTP | code | 場面 |
|---|---|---|
| 400 | `bad_request` | JSON が壊れている、Content-Type が対応外 |
| 401 | `unauthorized` | トークンが無い・違う |
| 404 | `not_found` | パスの ID が存在しない、未定義の URL |
| 405 | `method_not_allowed` | DELETE / PUT など |
| 413 | `too_large` | 画像が大きすぎる・画素数が多すぎる・リクエスト合計100MB超 |
| 409 | `conflict` | 見取り図にアイコンを置く間にほかの保存が重なった（植え付けの `area`・`place`） |
| 415 | `unsupported_image` | 画像として読めない、JPEG/PNG/GIF/WebP/HEIC 以外 |
| 422 | `validation_error` | 項目の誤り（`details` に全件） |
| 500 | `internal_error` | 想定外のエラー（詳細はサーバーログのみ） |

422 の `details` は最初の1件で止めず、すべての誤りを返す。`reason` には直し方（使える値、ID の探し方など）を含める。

## 4. 共通エンドポイント

写真プール以外の10リソースで共通:

| メソッド | パス | 用途 |
|---|---|---|
| GET | `/{res}` | 一覧・検索。`q`（部分一致、ひらがな・カタカナと半角・全角は区別しない、`%` `_` も文字として扱う）、`limit`（既定50・最大200）、`offset`、リソース別の条件 |
| GET | `/{res}/{id}` | 詳細 |
| POST | `/{res}` | 作成 |
| PATCH | `/{res}/{id}` | 部分更新（送った項目だけ変わる） |
| GET | `/{res}/{id}/image` | 本体画像のファイル（`?size=thumb` でサムネイル）。本体画像を持つリソースのみ（[6章](#画像の取得)） |
| POST | `/{res}/{id}/images` | 追加画像の添付（URL・YouTube の追加は PATCH の `extra_urls`・`extra_youtube`、[6章](#追加-url補足情報の-url)）（`extra_images` ファイル、または JSON `{"extra_photo_pool_ids": [...]}`）。本体画像・補足情報を持つリソースのみ |

知らない検索条件は 422。`date_from` はその日以降、`date_to` はその日以前（どちらも当日を含む）。1日だけ取るときは両方に同じ日付を入れる。`q` はひらがなとカタカナを区別しない（`じゃがいも` で `ジャガイモ` も見つかる）。漢字とかなは区別する。

## 5. リソース別の項目

凡例: **必** = 作成時に必須。全リソース共通で `id` / `created_at` / `updated_at` / `image_path` は読み取り専用。

### 作物 `/crops`
| 項目 | 型 | 備考 |
|---|---|---|
| name | 文字列 ≤100 | **必** |
| crop_type | 文字列 ≤50 | **必**（既存値は `/meta` の `crop_types`） |
| notes | 文字列 | Markdown |
| icon_path | 選択肢 | `/meta` の `crop_icons` |
| image_color | `#RRGGBB` | 未指定は `#4CAF50` |

検索条件: `crop_type`。詳細に `varieties`（品種の一覧）。画像: 本体・追加あり。

### 品種 `/varieties`
| 項目 | 型 | 備考 |
|---|---|---|
| crop_id | 作物 ID | **必** |
| name | 文字列 ≤100 | **必** |
| notes | 文字列 | |
| icon_path / image_color | 作物と同じ | 未設定なら親作物から継承（NULL のまま保存） |

検索条件: `crop_id`、`q` は品種名・作物名。詳細に `crop`、`display_name`（「アイコ（トマト）」）、`effective_icon_path` / `effective_image_color` / `effective_image_url`（継承後の値）。

### 場所 `/locations`
| 項目 | 型 | 備考 |
|---|---|---|
| name | 文字列 ≤100 | **必** |
| location_type | 文字列 ≤50 | **必** |
| area_size | 数値 ≥0 | ㎡ |
| sun_exposure | 選択肢 | 全日 / 半日 / 日陰 |
| notes | 文字列 | |
| bg_image | 選択肢 | `/meta` の `bg_images`。省略・空・null は `soil.webp`（背景を消すことはできない） |
| canvas_top_direction | 選択肢 | 見取り図の上の方角。`/meta` の `canvas_top_directions`（北 / 東 / 南 / 西）。未設定は null（PATCH で null を送ると解除） |

`canvas_data`（見取り図）は読み取り専用。検索条件: `location_type`。詳細に `active_plantings`。

### 植え付け `/plantings`
| 項目 | 型 | 備考 |
|---|---|---|
| location_id | 場所 ID | **必** |
| crop_id | 作物 ID | 作物として植えた場合。**crop_id と variety_id はどちらか一方だけ** |
| variety_id | 品種 ID | 品種として植えた場合 |
| planted_date | 日付 | |
| quantity | 整数 ≥0 | 株数 |
| notes | 文字列 | |
| end_date | 日付 | 栽培終了済み（ended）のときだけ PATCH で修正可 |

- `status` / `position_x` / `position_y` / `canvas_snapshot` は読み取り専用
- PATCH で `variety_id` を送ると `crop_id` は自動で外れる（逆も同じ）
- 検索条件: `status`（active / ended / removed / all、**既定 active**）、`crop_id`（品種経由の植え付けも含む）、`variety_id`、`location_id`、`q`（作物名・品種名・場所名）、`area`（見取り図のエリアで絞る。**`location_id` も必須**。指定できる名前は下の「見取り図のエリア」。栽培終了（ended）の植え付けは終了時のスナップショット `canvas_snapshot` の配置で判定する）
- 詳細に `status`、`display_name`、`crop`、`variety`、`location`、`days_from_planting`、`areas`（見取り図でアイコンがあるエリア名の配列。配置なしは空配列。栽培終了（ended）の植え付けは終了時のスナップショット `canvas_snapshot` の配置から求める。一覧の各件にも付く）
- **栽培終了**: `POST /plantings/{id}/end`（本文 `{"end_date": "YYYY-MM-DD"}`、省略時は今日）。見取り図に配置されていればスナップショットを残して配置を外す（画面の「栽培終了」と同じ処理）。active 以外は 422
- **見取り図のエリア**: 見取り図を 3×3 に分けたマスで、アイコンの中心があるマスがその植え付けのエリア（保存はせず、配置から毎回計算する）。名前は、場所に `canvas_top_direction` があれば方角（`北`・`北東`・`東`・`南東`・`南`・`南西`・`西`・`北西`・`中央`。上が北なら上の辺が北、右上が北東）、無ければ見た目（`左上`・`上`・`右上`・`左`・`中央`・`右`・`左下`・`下`・`右下`）。見た目の名前は方角が設定されていても使える。末尾の「エリア」は付けても付けなくてもよい。方角が未設定の場所に方角の名前を指定すると 422（`area`、上・左下などで指定するよう案内する）
- **作成時の `area`**: `POST /plantings` の本文に `area` を足すと、登録と同時にそのエリアにアイコンを1つ置く。応答の `placement` に `area`・`x`・`y`・`warning` が入る。登録済みの植え付けへの PATCH に `area` を入れると 422（下の `place` を使う）
- **アイコンを置く**: `POST /plantings/{id}/place`（本文 `{"area": "北"}`）。栽培中（active）の植え付けだけ。見取り図に**1つ足す**（既存のアイコンは動かさず、消さない。複数エリアに置くには繰り返し呼ぶ）。置き場所はそのエリアの中で、境目から少し内側の、ほかのアイコンから十分（80px）離れた点のうちエリアの中央に最も近い所（十分離れた点が無ければ最も離れた所）。応答は植え付けの詳細に `placement` を足したもの。`position_x`・`position_y` は、その植え付けのアイコンがまだ見取り図に無かったとき（最初の1つ）だけ置いた座標になる。active 以外は 422
- **置けなかったとき（409 `conflict`）**: 見取り図を読んでから書くまでにほかの保存（画面のエディター・ほかの API 呼び出し）が入ると、読み直して置き直す。3回続けて入られたら何も書かずに 409。`place` の message は「見取り図がほかの操作と同時に変更されたため、アイコンを置けませんでした。もう一度試してください」。作成時の `area` で起きたときは植え付けは登録済みで、message は「植え付け（ID n）は登録しましたが、見取り図がほかの操作と同時に変更されたため、アイコンを置けませんでした。POST /api/v1/plantings/n/place で置き直してください」
- **`placement`**: `area`（置いたエリア名）、`x`・`y`（保存した左上座標、800×800px の座標系）、`warning`（ほかのアイコンの中心まで 50px 未満に置いたときだけ文字列「○○エリアは混んでいて、ほかのアイコンと重なっています。画面で確かめてください」、それ以外は null）。置いた応答にだけ付く
- 画面の見取り図エディターは、開いたあとに配置が変わっていると保存を止める（API で足したアイコンを画面が上書きしないため）

### 栽培記録 `/planting_records`
| 項目 | 型 | 備考 |
|---|---|---|
| planting_id | 植え付け ID | **必**。栽培中（`status=active`）の植え付けのみ（画面と同じ。終了済みは 422、既存の記録の修正は可）。作成後は変更不可（変更すると 422） |
| recorded_at | 日付 | **必** |
| notes | 文字列 | |

画像: 本体1枚のみ（追加画像は不可。複数枚の写真は記録を複数件作る）。検索条件: `planting_id`、`crop_id`、`date_from`、`date_to`。詳細に `planting`、`days_from_planting`。

### 収穫 `/harvests`
| 項目 | 型 | 備考 |
|---|---|---|
| planting_id | 植え付け ID | **必**。栽培中の植え付けのみ（栽培記録と同じ）。作成後は変更不可 |
| harvest_date | 日付 | **必** |
| quantity | 数値 ≥0 | |
| unit | 文字列 ≤20 | 既存値は `/meta` の `harvest_units` |
| notes | 文字列 | |

画像: 本体・追加あり。検索条件: `planting_id`、`crop_id`、`date_from`、`date_to`、`q`（メモ・作物名・品種名）。

### 料理 `/cooking_records`
| 項目 | 型 | 備考 |
|---|---|---|
| title | 文字列 ≤200 | **必** |
| cooked_date | 日付 | **必** |
| category | 文字列 ≤100 | 既存値は `/meta` の `cooking_categories` |
| notes | 文字列 | |
| relations | 関連 | `crop_ids`, `variety_ids`, `planting_ids`, `harvest_ids` |

画像: 本体・追加あり。検索条件: `category`、`date_from`、`date_to`。

### 日記 `/diary_entries`
| 項目 | 型 | 備考 |
|---|---|---|
| title | 文字列 ≤200 | **必** |
| entry_date | 日付 | **必** |
| content | 文字列 | Markdown |
| weather | 文字列 ≤50 | 画面の選択肢は `/meta` の `weathers` |
| status | 文字列 ≤20 | 未指定は `published` |
| relations | 関連 | `crop_ids`, `variety_ids`, `location_ids`, `planting_ids`, `harvest_ids` |

画像: 本体・追加あり。検索条件: `date_from`、`date_to`、`q`（タイトル・本文）。

### タスク `/tasks`
| 項目 | 型 | 備考 |
|---|---|---|
| title | 文字列 ≤200 | **必** |
| description | 文字列 | |
| due_date | 日付 | |
| status | 選択肢 | pending / in_progress / completed（未指定は pending） |
| relations | 関連 | `crop_ids`, `variety_ids`, `location_ids`, `planting_ids` |

画像: **本体画像なし**、追加画像のみ。検索条件: `status`、`date_from` / `date_to`（期限日）、`q`。

### アドバイス `/advices`
| 項目 | 型 | 備考 |
|---|---|---|
| title | 文字列 ≤200 | **必** |
| question | 文字列 | 聞かれたこと |
| answer | 文字列 | **必**。Markdown で書く（画面は Markdown で表示） |
| advised_on | 日付 | 省略すると JST の今日 |
| relations | 関連 | `crop_ids`, `variety_ids`, `planting_ids` |

Hermes が相談に答えたら、**ユーザーに確認せず**そのまま保存する（POST）。同じ話の続きは同じアドバイスを更新する（PATCH。送った項目だけ変わる）。**削除（DELETE）はなく**、消すのは画面から行う。画像: 本体・追加ともなし。

- 検索条件: `q`（タイトル・質問・回答）、`date_from` / `date_to`（`advised_on`）、`crop_id` / `variety_id` / `planting_id`
- 範囲の絞り込み: `crop_id` は、その作物に付けたもの、その作物の品種に付けたもの、その作物の植え付けに付けたものを返す。`variety_id` は、その品種に付けたものとその品種の植え付けに付けたもの。`planting_id` はその植え付けに付けたものだけ
- 会話の履歴（`/conversations/`）には、作った・変えたアドバイスが結び付く

例:

```
curl -sS -X POST "$GARDEN_API_URL/advices" -H "Authorization: Bearer $GARDEN_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "2回目の追肥はいつ？", "question": "…", "answer": "## 目安\n- 第3花房が膨らんだころ", "relations": {"planting_ids": [45]}}'
```

## 6. 画像

| 指定 | 意味 |
|---|---|
| multipart `image` | 本体画像。既存があれば置き換え（旧ファイルは削除） |
| `"photo_pool_id": 12` | 写真プールの写真を本体画像としてコピー（`image` と同時指定は 422） |
| `"remove_image": true` | 本体画像を外す |
| multipart `extra_images`（複数） | 追加画像（補足情報の画像として添付） |
| `"extra_photo_pool_ids": [13, 14]` | 写真プールの写真を追加画像としてコピー |

- 形式: JPEG / PNG / GIF / WebP。拡張子ではなく中身で判定し、保存時の拡張子も中身に合わせる。スマホの写真に多い MPO（複数画像入りの JPEG）は JPEG として受け付け、そのまま `.jpg` で保存する
- HEIC/HEIF は JPEG（品質90）に変換して保存する。向きは画素に反映し、撮影日時などの EXIF と色プロファイルは残す（`pillow-heif` を読み込めない環境では 415）
- 撮影場所（GPS）は保存しない（JPEG・HEIC の EXIF から外す。画質は変えない）
- 1枚 `API_MAX_IMAGE_MB`（既定20MB）まで、5000万画素まで、1リクエスト20枚まで、合計100MBまで
- 1回のリクエストの `image` と `extra_images` に同じ中身の画像が2回あれば 422（`extra_images`、「○○ は △△ と同じ画像です」）。ファイル名ではなく中身（SHA-256）で比べる。エージェントがパスを書き写すときに重複させたことがある（2026-11-05）
- 写真プールから使った場合は使用履歴（`photo_pool_usages`）に記録される

### 画像の取得

`GET /{res}/{id}/image`（作物・品種・場所・栽培記録・収穫・料理・日記）と `GET /photos/{id}/image` は、そのデータの本体画像（写真プールは写真そのもの）をファイルで返す。`image_url` は Web 画面（5000番）の URL で Hermes からは開けないため、エージェントが画像を見るときはこちらを使う。

- `?size=thumb` で長辺 800×600 以内の JPEG サムネイル。サムネイルが無い画像（GIF など）は元画像を返す。省略時（`original`）は元画像
- 返すのはそのデータに登録された画像だけ（パスは指定できない）。`Content-Type` は画像の形式に合わせる
- 画像が未登録なら 404 `no_image`、ファイルが見つからなければ 404 `image_file_missing`。`size` の誤りや知らない条件は 422
- 追加画像（補足情報の画像）を取得する API はない

### 追加 URL（補足情報の URL）

補足情報を持つリソース（作物・品種・場所・収穫・料理・日記・タスク）は、POST / PATCH の本文に `"extra_urls": ["https://…", …]` を入れると、URL の補足情報として追加される（画面の補足情報「URL」と同じ。OGP のタイトル・説明・画像を保存時に自動取得）。

- http / https のみ、1件2000文字まで、1リクエスト10件まで。前後の空白は除く
- そのデータに同じ URL の補足情報が既にあれば追加しない（やり直しても重複しない）。既存の URL を消す・書き換える API はない（画面から操作する）
- 詳細・一覧の `extra_urls` に `[{"supplement_id", "url", "title"}]`（`title` は OGP のタイトル。取れなければ `null`）
- OGP はインターネット上のアドレスにだけ取りに行く（LAN・ループバックなどのアドレスやそこへのリダイレクトは取得せず、URL だけ保存）。アプリ本体は Hermes から遮断している Web 画面（5000番）にも接続できるため、API 経由で間接的に読まれないようにしている
- 植え付け・栽培記録・アドバイスに送ると 422

### 追加 YouTube（補足情報の YouTube）

`extra_urls` と同じリソースは、POST / PATCH の本文に `"extra_youtube": ["https://www.youtube.com/watch?v=…", …]` を入れると、YouTube の補足情報として追加される（画面の補足情報「YouTube」と同じ。詳細画面に動画が埋め込まれる）。

- 受け付ける URL: `www.youtube.com` / `m.youtube.com` / `youtube.com` の `watch?v=`・`shorts/`・`embed/`、`youtu.be/`。`t=90`（開始秒）は残し、`utm_source` などほかのパラメータは捨てる。1件2000文字まで、1リクエスト10件まで
- 保存の前に YouTube の oEmbed（`https://www.youtube.com/oembed`）で動画があるかを確かめ、動画のタイトルを補足情報のタイトルにする。動画が無い・非公開・埋め込み不可なら 422（`extra_youtube[i]`）、YouTube に問い合わせられなければ 422（時間をおいてやり直す）。1件でも 422 なら本体も含めて何も保存しない。問い合わせ先は www.youtube.com だけなので、Hermes の遮断の抜け道にはならない
- そのデータに同じ動画（動画 ID が同じ。URL の書き方は問わない）が既にあれば追加せず、問い合わせもしない。既存の動画を消す・書き換える API はない（画面から操作する）
- 詳細・一覧の `extra_youtube` に `[{"supplement_id", "url", "title"}]`（`url` は `https://www.youtube.com/watch?v=<ID>`、開始秒があれば `&t=<秒>s`。画面から追加してタイトルが空なら `title` は `null`）
- 植え付け・栽培記録・アドバイスに送ると 422

## 7. 関連（relations）

日記・料理・タスク・アドバイスの `relations` は `{"crop_ids": [1], "planting_ids": [5]}` の形。

- **PATCH では送ったキーだけ置き換え、送らなかったキーはそのまま**。`[]` でその種類を全解除
- ID は存在チェックする。重複は1件にまとめる
- 詳細には `relations`（ID）と `relation_items`（`type` / `id` / `display_name`）の両方を返す
- 使えるキーは `/meta` の `relation_keys`

## 8. 補助エンドポイント

| メソッド | パス | 用途 |
|---|---|---|
| GET | `/health` | 疎通確認 |
| GET | `/meta` | 選択肢の一覧（ステータス、天気、日当たり、見取り図の上の方角 `canvas_top_directions`、既存の種類・単位・カテゴリ、アイコン、背景画像、関連キー、画像の制限、設定画面の地域・栽培環境 `region`（未設定は空文字。作物・品種のメモの時期の基準）） |
| GET | `/lookup?q=名前&types=crop,variety,location&limit=20` | 名前の横断検索。完全一致 → 前方一致 → 部分一致の順（ひらがな・カタカナと半角・全角は区別しない）。品種は `display_name` と `crop_id` 付き |
| POST | `/photos` | 写真プールへ一括アップロード（multipart `files` 複数、任意で `data` に `{"notes": "..."}`）。EXIF の撮影日時を取り込む |
| GET | `/photos?unused=true` | 写真プールの一覧（`unused=true` で未使用のみ） |
| GET | `/photos/{id}` | 詳細（`usages` 付き） |
| GET | `/photos/{id}/image` | 写真のファイル（`?size=thumb` でサムネイル、[6章](#画像の取得)） |

### 会話の履歴（同期スクリプト専用）

`POST /conversations` は、Hermes との会話を同期スクリプトがアプリへ送るための入口。Hermes 自身は使わない（Hermes の SKILL.md には書かない）。何度送っても結果が同じで（会話は `session.id`、発言は `messages[].id` で上書き。送られなかった発言は消さない）、アプリで削除した会話（とその続き）は、送られても登録せず `ignored: true` で返す（200、`id` は null）。

本文（JSON、または multipart の `data`）の最上位は `session` と `messages` だけ。

```json
{"session": {"id": "20261025_165529_f52993ca", "source": "matrix", "title": "…",
             "started_at": 1761378929.5, "ended_at": null, "last_activity_at": 1761379000.0,
             "end_reason": null, "parent_session_id": null},
 "messages": [{"id": 1045, "role": "user", "content": "…", "tool_calls": null,
               "tool_call_id": null, "tool_name": null, "timestamp": 1761378929.6, "display_kind": null}]}
```

- `session.id`（英数字と `_ . -` の128文字まで）・`source`・`started_at` が必須。時刻は UNIX 秒で、日本時間の文字列にして保存する
- `messages` は最大5000件。`role` は `user` / `assistant` / `tool`、`id` と `timestamp` が必須。`tool_calls` は配列か null
- 写真は multipart の `images` パーツ（最大20枚）。ファイル名（`img_xxxx.jpg` のまま。英数字と `_ . -` の100文字まで）で会話ごとに区別し、同じ名前は2回目以降は何もしない。保存するのは縮小版（800×600 以内の JPEG）だけ。画像として読めない写真は 415 にせず `skipped_images` に入れて続ける
- 保存後、全発言から Hermes が curl で作った・変えた・見たデータの結び付けを作り直す
- 応答（新規は 201、更新は 200）: `{"id", "hermes_id", "message_count", "image_count", "skipped_images"}`。`message_count` は保存済みの全発言数、`image_count` は保存済みの写真数

結び付けの規則を直したときは `uv run flask --app app relink-conversations` で全会話を作り直せる。

## 9. 監査ログ

POST / PATCH はサーバーログ（ロガー `app.api`）に1行ずつ出る。トークンや本文は出さない。

```
INFO in __init__: <サーバーのIP> POST /api/v1/harvests -> 201 id=42
```
