# モデル開発ガイド

## データベーススキーマ

### テーブル一覧

| テーブル | 説明 | 主キー |
|---------|------|--------|
| crops | 作物マスタ | id |
| varieties | 品種マスタ（作物:品種 = 1:多） | id |
| locations | 場所マスタ | id |
| plantings | 植え付け記録（作物×品種×場所） | id |
| diary_entries | 日記 | id |
| harvests | 収穫記録 | id |
| diary_relations | 日記×関連エンティティ（多対多、relation_type で区別） | id |
| tasks | タスク | id |
| task_relations | タスク×関連エンティティ（多対多） | id |
| advices | Hermes のアドバイス（タイトル・質問・回答・日付） | id |
| advice_relations | アドバイス×関連エンティティ（多対多、crop/variety/location_crop） | id |
| planting_records | 栽培観察記録（植え付けに紐づく） | id |
| cooking | 料理記録 | id |
| cooking_relations | 料理×関連エンティティ（多対多、relation_type で区別） | id |
| photo_pool | 写真プール（先行アップロードした画像のプール） | id |
| photo_pool_usages | 写真プール画像の使用履歴（多対多） | id |
| conversations | Hermes との会話（1会話1行、Hermes のセッションID `hermes_id` で上書き） | id |
| conversation_messages | 会話の発言（user/assistant と terminal の tool のみ） | id |
| conversation_images | 会話の写真（縮小版のみ） | id |
| conversation_links | 会話×Hermes が作った・変えた・見たデータ（作り直し可能） | id |
| supplements | 補足情報（作物/品種/場所/日記/タスク/収穫/料理に添付） | id |
| app_settings | アプリ設定（キーバリュー形式。`region` = 地域・栽培環境、`passkey_registration_token_hash` / `passkey_registration_token_expires` = パスキー登録用トークン） | key |
| passkeys | パスキー（WebAuthn 資格情報。credential_id・公開鍵は base64url、署名カウンタ、名前） | id |
| hermes_chats | 「Hermes に聞く」パネルの会話（対象 `entity_type`=planting/crop/variety と `entity_id`、対象なしは NULL。アプリが作る `session_id` UNIQUE、`active`=1 が現在の会話、`last_run_id`、`title` = 最初の質問から自動の題名（パネルでもチャット画面でも）、`custom_title` = ユーザーが変えた題名で NULL なら未変更（`rename` は子・孫…の会話の履歴の題名も揃え、取り込みの upsert は親をたどって `custom_title` を探す）。チャット画面の対象なしの会話は `active=0` の行を `create_free` で作る）。索引 `(entity_type, entity_id, active)` | id |
| deleted_conversations | アプリから消した Hermes の会話の ID（`hermes_id` PK、`deleted_at`）。取り込みで復活させないための記録（`Conversation.is_deleted`）。`HermesChat.delete` が会話の履歴（`parent_hermes_id` を再帰 CTE でたどった子・孫…も）・発言・写真・結び付きも明示して消し、全部の ID を覚える（外部キー制約は無効）。Hermes に送れなかった新しい会話は `HermesChat.discard` で `hermes_chats` の行だけを消す（Hermes が受け付けていたかもしれないので覚えない） | hermes_id |

### ビュー

| ビュー | 説明 |
|--------|------|
| crop_variety_view | 作物×品種の結合ビュー（品種なし行も含む UNION ALL）。display 用の `crop_name`, `variety`, `icon_path`, `image_color` 等を提供 |

### 主要テーブル詳細

#### crops
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| name | VARCHAR(100) | 作物名（必須） |
| crop_type | VARCHAR(50) | 種類（必須） |
| notes | TEXT | メモ（Markdown形式） |
| icon_path | TEXT | 作物アイコンパス（`crop_icons/` 内） |
| image_color | TEXT | イメージカラー（HEX、デフォルト `#4CAF50`） |
| image_path | VARCHAR(255) | 画像パス |
| created_at | TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | 更新日時 |

#### varieties
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| crop_id | INTEGER | 親作物ID（FK → crops、ON DELETE CASCADE） |
| name | VARCHAR(100) | 品種名（必須） |
| notes | TEXT | メモ（Markdown形式） |
| icon_path | TEXT | アイコンパス（nullable、未設定なら親作物から継承） |
| image_color | TEXT | イメージカラー（nullable、未設定なら親作物から継承） |
| image_path | VARCHAR(255) | 画像パス（nullable、未設定なら親作物から継承） |
| created_at | TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | 更新日時 |

#### locations
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| name | VARCHAR(100) | 場所名（必須） |
| location_type | VARCHAR(50) | 場所の種類（必須） |
| area_size | DECIMAL(10,2) | 面積（㎡） |
| sun_exposure | VARCHAR(50) | 日当たり |
| notes | TEXT | メモ |
| image_path | VARCHAR(255) | 画像パス |
| canvas_data | TEXT | 見取り図データ（version 2.0 JSON形式、旧Fabric.js形式は無視） |
| bg_image | TEXT | 見取り図の背景画像ファイル名（`location_bg_images/` 内のファイル名）。未指定は `soil.webp`（`Location.create` / `update` が入れる。NULL にしない） |
| canvas_top_direction | TEXT | 見取り図の上の方角（北/東/南/西、NULL は未設定。マイグレーション 030。`Location.create` / `update` が範囲外を NULL にする） |
| created_at | TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | 更新日時 |

#### plantings
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| location_id | INTEGER | 場所ID（FK、必須） |
| crop_id | INTEGER | 作物ID（FK → crops、ON DELETE CASCADE、**nullable**） |
| variety_id | INTEGER | 品種ID（FK → varieties、ON DELETE CASCADE、**nullable**） |
| planted_date | DATE | 植え付け日 |
| end_date | DATE | 栽培終了日（ended 時に自動セット、任意） |
| status | VARCHAR(50) | 状態（active/ended/removed、デフォルト `active`） |
| position_x | DECIMAL(10,2) | キャンバスX座標 |
| position_y | DECIMAL(10,2) | キャンバスY座標 |
| canvas_snapshot | TEXT | 栽培終了時の見取り図スナップショット（version 2.0 JSON） |
| quantity | INTEGER | 植え付け株数 |
| notes | TEXT | メモ |
| created_at | TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | 更新日時 |

**制約（重要）**: `CHECK ((crop_id IS NOT NULL AND variety_id IS NULL) OR (crop_id IS NULL AND variety_id IS NOT NULL))`
- 作物として植えた場合: `crop_id=X, variety_id=NULL`
- 品種として植えた場合: `crop_id=NULL, variety_id=Y`（作物情報は品種の親を辿って解決）
- 両方同時セット・両方NULL は禁止
- `Planting.plant()` / `update_all()` は `_normalize_crop_variety()` で自動正規化（variety_id 指定時は crop_id を NULL に強制）

**品種削除時の挙動**: `trg_promote_variety_plantings_before_delete` トリガーにより、品種単独削除時は植え付けが「親作物の植え付け（品種なし）」に昇格する（`crop_id = OLD.crop_id, variety_id = NULL` への付け替え）。

#### diary_entries
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| entry_date | DATE | 記録日（必須） |
| title | VARCHAR(200) | タイトル（必須） |
| content | TEXT | 本文 |
| weather | VARCHAR(50) | 天気 |
| image_path | VARCHAR(255) | 画像パス |
| status | VARCHAR(20) | 公開状態（デフォルト `published`） |
| created_at | TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | 更新日時 |

#### harvests
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| location_crop_id | INTEGER | 植え付けID（FK → plantings、必須） |
| harvest_date | DATE | 収穫日（必須） |
| quantity | DECIMAL(10,2) | 収穫量 |
| unit | VARCHAR(20) | 単位 |
| notes | TEXT | メモ |
| image_path | VARCHAR(255) | 画像パス |
| created_at | TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | 更新日時 |

#### tasks
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| title | VARCHAR(200) | タイトル（必須） |
| description | TEXT | 説明 |
| due_date | DATE | 期限日 |
| status | VARCHAR(20) | ステータス（pending/in_progress/completed、デフォルト `pending`） |
| created_at | TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | 更新日時 |

#### task_relations
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| task_id | INTEGER | タスクID（FK） |
| relation_type | VARCHAR(20) | 関連タイプ（crop/variety/location/location_crop） |
| crop_id | INTEGER | 作物ID（FK、任意） |
| variety_id | INTEGER | 品種ID（FK → varieties、ON DELETE CASCADE、任意） |
| location_id | INTEGER | 場所ID（FK、任意） |
| location_crop_id | INTEGER | 植え付けID（FK、任意） |
| created_at | TIMESTAMP | 作成日時 |

#### advices
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| title | VARCHAR(200) | タイトル（必須） |
| question | TEXT | 質問（任意） |
| answer | TEXT | 回答（必須） |
| advised_on | DATE | アドバイスの日付（必須） |
| created_at / updated_at | TIMESTAMP | 作成・更新日時 |

#### advice_relations
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| advice_id | INTEGER | アドバイスID（FK） |
| relation_type | VARCHAR(20) | 関連タイプ（crop/variety/location_crop） |
| crop_id | INTEGER | 作物ID（FK、任意） |
| variety_id | INTEGER | 品種ID（FK、任意） |
| location_crop_id | INTEGER | 植え付けID（FK、任意） |
| created_at | TIMESTAMP | 作成日時 |

- トリガー `trg_promote_variety_advice_relations_before_delete`: 品種を消すと、その品種へのアドバイスの関連は親作物への関連に付け替わる（親作物に既にあれば品種側の行だけ消す）
- このトリガーは 024 で `CREATE TRIGGER IF NOT EXISTS` により作られ、マイグレーションは起動のたびに走るので、本体を変えるときは新しいマイグレーションで DROP して作り直す（024 を直しても既存の DB には届かない）
- 範囲の取得は `Advice.scope_clause()` / `Advice.get_for_entity()`: 作物の画面は作物・その品種・作物の植え付け（品種経由を含む）、品種の画面は品種・その品種の植え付け、植え付けの画面はその植え付けのみ
- `PRAGMA foreign_keys` は無効なので CASCADE は動かない。`Advice.delete()` は関連行を明示的に消す

#### diary_relations
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| diary_id | INTEGER | 日記ID（FK） |
| relation_type | VARCHAR(20) | 関連タイプ（crop/variety/location/location_crop/harvest） |
| crop_id | INTEGER | 作物ID（FK、任意） |
| variety_id | INTEGER | 品種ID（FK → varieties、ON DELETE CASCADE、任意） |
| location_id | INTEGER | 場所ID（FK、任意） |
| location_crop_id | INTEGER | 植え付けID（FK、任意） |
| harvest_id | INTEGER | 収穫ID（FK、任意） |
| created_at | TIMESTAMP | 作成日時 |

#### planting_records
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| location_crop_id | INTEGER | 植え付けID（FK → plantings） |
| recorded_at | DATE | 記録日（必須） |
| notes | TEXT | メモ |
| image_path | VARCHAR(255) | 画像パス |
| created_at | TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | 更新日時 |

#### cooking
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| title | VARCHAR(200) | 料理名（必須） |
| category | VARCHAR(100) | カテゴリ |
| notes | TEXT | メモ |
| image_path | TEXT | 画像パス |
| cooked_date | DATE | 調理日（必須） |
| created_at | TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | 更新日時 |

#### cooking_relations
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| cooking_id | INTEGER | 料理ID（FK、必須） |
| relation_type | VARCHAR(20) | 関連タイプ（crop/variety/location_crop/harvest） |
| crop_id | INTEGER | 作物ID（FK、任意） |
| variety_id | INTEGER | 品種ID（FK → varieties、任意） |
| location_crop_id | INTEGER | 植え付けID（FK → plantings、任意） |
| harvest_id | INTEGER | 収穫ID（FK、任意） |
| created_at | TIMESTAMP | 作成日時 |

#### photo_pool
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| image_path | VARCHAR(255) | 画像相対パス（例 `photo_pool/uuid.jpg`） |
| original_filename | VARCHAR(255) | 元ファイル名（参考） |
| file_size | INTEGER | バイト数 |
| notes | TEXT | ユーザーメモ |
| taken_at | TIMESTAMP | EXIFから抽出した撮影日時 |
| created_at | TIMESTAMP | 登録日時 |
| updated_at | TIMESTAMP | 更新日時 |

#### photo_pool_usages
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| photo_pool_id | INTEGER | 写真プールID（FK → photo_pool、ON DELETE CASCADE） |
| entity_type | VARCHAR(20) | 使用先種別（crop/variety/location/diary/harvest/planting_record/supplement/cooking） |
| entity_id | INTEGER | 使用先エンティティID |
| copied_image_path | VARCHAR(255) | コピー先の相対パス（追跡用） |
| created_at | TIMESTAMP | 使用日時 |

#### conversations
Hermes との会話（`app/models/conversation.py`、マイグレーション 023）。同期スクリプトが `POST /api/v1/conversations` で送る。アプリから消すのはチャット画面の削除（`HermesChat.delete`、`deleted_conversations` の行を参照）だけ。
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| hermes_id | TEXT | Hermes のセッションID（UNIQUE。上書きの鍵） |
| source | TEXT | 会話の種類（`matrix`（Element X）と `api_server`（アプリの「Hermes に聞く」パネル）を取り込む） |
| title | TEXT | 題名 |
| started_at / ended_at / last_activity_at | TIMESTAMP | 開始・終了・最終発言（日本時間の文字列） |
| end_reason | TEXT | 終了理由（`session_reset` など） |
| parent_hermes_id | TEXT | 続き元の会話の `hermes_id` |
| created_at / updated_at | TIMESTAMP | アプリでの登録・更新日時 |

#### conversation_messages
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| conversation_id | INTEGER | 会話ID（FK、ON DELETE CASCADE） |
| hermes_message_id | INTEGER | Hermes の発言ID（会話内で UNIQUE。上書きの鍵） |
| role | TEXT | user / assistant / tool |
| content | TEXT | 本文（写真の印 `[Image attached at: …]` を含む） |
| tool_calls | TEXT | assistant の terminal 呼び出し（JSON） |
| tool_call_id / tool_name | TEXT | tool の対応づけ（tool は terminal のみ保存） |
| display_kind | TEXT | `failed_turn` など |
| timestamp | TIMESTAMP | 発言日時 |

#### conversation_images
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| conversation_id | INTEGER | 会話ID（FK、ON DELETE CASCADE） |
| file_name | TEXT | 元のファイル名（`img_xxxx.jpg`。会話内で UNIQUE） |
| image_path | TEXT | 縮小版（800×600 以内の JPEG）の相対パス |
| created_at | TIMESTAMP | 保存日時 |

#### conversation_links
発言の curl から解析した、Hermes が触れたデータ。保存のたびと `flask relink-conversations` で作り直す。UNIQUE(conversation_id, entity_type, entity_id, kind)、索引 (entity_type, entity_id)。
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| conversation_id | INTEGER | 会話ID（FK、ON DELETE CASCADE） |
| entity_type | TEXT | crop/variety/location/planting/planting_record/harvest/diary/task/cooking/advice/photo_pool |
| entity_id | INTEGER | 対象のID |
| kind | TEXT | created / updated / viewed（CHECK） |
| hermes_message_id | INTEGER | 根拠の発言ID |

#### supplements
| カラム | 型 | 説明 |
|--------|-----|------|
| id | INTEGER | 主キー |
| entity_type | VARCHAR(20) | エンティティ種別（crop/variety/location/diary/task/harvest/cooking） |
| entity_id | INTEGER | 親エンティティのID |
| supplement_type | VARCHAR(20) | 補足種別（text/image/url/youtube） |
| title | VARCHAR(200) | 表示ラベル（任意） |
| content | TEXT | ペイロード（text:本文, image:画像パス, url:完全URL, youtube:動画ID or 動画ID:秒数） |
| ogp_image | TEXT | url補足のOGP画像URL（取得できた場合のみ） |
| ogp_title | TEXT | url補足のOGPタイトル |
| ogp_description | TEXT | url補足のOGP説明文 |
| sort_order | INTEGER | 表示順（将来用、現在は登録順） |
| created_at | TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP | 更新日時 |

#### app_settings
| カラム | 型 | 説明 |
|--------|-----|------|
| key | TEXT | 主キー（設定名）。現在の使用キー: `region`（AIメモ下書きの地域・栽培環境）、`passkey_registration_token_hash` / `passkey_registration_token_expires`（パスキー登録用ワンタイムトークンの SHA-256 と期限。`Passkey.issue_registration_token()` が書く） |
| value | TEXT | 設定値 |
| updated_at | TIMESTAMP | 更新日時 |

`AppSettings.get(key, default=None)` / `AppSettings.set(key, value)`（upsert）でアクセスする。APIキーなどの秘密情報はここに保存しない（`.env` で管理）。

## crop_variety_view（VIEW）の使い方

plantings は排他形式 `(crop_id=X, variety_id=NULL)` または `(crop_id=NULL, variety_id=Y)` で保存されているため、VIEW 側も品種行では `crop_id=NULL`、作物行では `variety_id=NULL` を返す。JOIN は **両側 IFNULL 化** が必須:

```sql
JOIN crop_variety_view cv
  ON IFNULL(cv.crop_id, -1) = IFNULL(lc.crop_id, -1)
  AND IFNULL(cv.variety_id, -1) = IFNULL(lc.variety_id, -1)
```

- ビューは「品種行（`crop_id=NULL`, `variety_id=Y`）」と「作物行（`crop_id=X`, `variety_id=NULL`）」を UNION ALL で返す
- `cv.effective_crop_id` は常に作物ID（品種行なら親作物ID、作物行なら自身）— 「作物Xの植え付け一覧（品種経由含む）」は `WHERE cv.effective_crop_id = ?` で書く
- `cv.icon_path`, `cv.image_color`, `cv.image_path`, `cv.notes` は `COALESCE(v.*, c.*)` で品種→作物の継承を表現
- `cv.*` は使わない（SQLite Row 重複カラム名対策） — 必要カラムを明示する

`diary_relations.crop_id` や `task_relations.crop_id` は作物レベル参照なので、ビューではなく crops テーブルを直接 JOIN し、`variety` は `NULL as variety` として明示する。

### VIEW の定義

```sql
CREATE VIEW crop_variety_view AS
-- 品種行（plantings の variety-only 行とマッチ）
SELECT NULL AS crop_id, v.id AS variety_id,
       c.id AS effective_crop_id,            -- 常に作物ID（集計用）
       c.name AS crop_name, c.crop_type, v.name AS variety,
       COALESCE(v.notes, c.notes)             AS notes,
       COALESCE(v.icon_path, c.icon_path)     AS icon_path,
       COALESCE(v.image_color, c.image_color) AS image_color,
       COALESCE(v.image_path, c.image_path)   AS image_path
FROM varieties v JOIN crops c ON v.crop_id = c.id
UNION ALL
-- 作物行（plantings の crop-only 行とマッチ）
SELECT c.id AS crop_id, NULL AS variety_id,
       c.id AS effective_crop_id,
       c.name AS crop_name, c.crop_type, NULL AS variety,
       c.notes, c.icon_path, c.image_color, c.image_path
FROM crops c;
```

- **UNION ALL の理由**: 排他形式の plantings と NULL 同士でマッチさせるため、両辺を IFNULL 化した JOIN が必要。VIEW 側も正しい NULL パターンで列挙する必要がある
- 品種の親作物を変えると `effective_crop_id` に自動で反映される

### `_CV_JOIN` 定数（4箇所のコピー）

植え付け（`plantings` エイリアス `lc`）や収穫（`h`）を VIEW と結合するときは `_CV_JOIN` を使う。`app/models/planting.py`, `harvest.py`, `calendar.py`, `planting_record.py` の4ファイルにそれぞれ同一内容がコピーされて定義されている（共有インポートではない）。修正時は4箇所すべての同期が必要。定数を使わず同じ JOIN 条件を直接書いている箇所も `app/models/diary.py`, `task.py`, `cooking.py`, `app/__init__.py` にあるため、あわせて確認する。外部API `app/api/` と `app/models/advice.py`・`photo_pool.py` は `app.models.planting._CV_JOIN` を import して使う。5箇所目のコピーは作らない。

```python
_CV_JOIN = (
    'JOIN crop_variety_view cv ON '
    'IFNULL(cv.crop_id, -1) = IFNULL(lc.crop_id, -1) '
    'AND IFNULL(cv.variety_id, -1) = IFNULL(lc.variety_id, -1)'
)
```

両側 IFNULL が必須なのは、SQLite では `NULL = NULL` が false のため。

### 「作物Xの植え付け/収穫」を取得するクエリ

品種経由の植え付けも含めて取得するには `cv.effective_crop_id` で絞り込む:

```python
# Good（品種経由も含む）
f'SELECT ... FROM plantings lc {_CV_JOIN} WHERE cv.effective_crop_id = ?'

# Bad（品種経由が漏れる）
'SELECT ... FROM plantings lc WHERE lc.crop_id = ?'
```

`Planting.get_by_crop()` / `Harvest.get_by_crop()` / `Harvest.search()` は `effective_crop_id` 経由に移行済み。`DiaryEntry.get_by_crop()` は未移行で、`crop_variety_view` を使わず `diary_relations` を `crop_id`/`variety_id`/`location_crop_id` の手動 OR 条件で直接クエリしている（品種経由は同じクエリ内の `varieties` / `plantings` サブクエリで取得）。

### 品種の外観の継承の実装箇所

| 箇所 | 実装 |
|------|------|
| VIEW経由（植え付け・収穫・カレンダー等） | `crop_variety_view` の `COALESCE` で自動継承 |
| 品種画面（一覧・詳細） | `Variety.apply_inheritance(variety)` が `effective_icon_path` / `effective_image_color` / `effective_image_path` を付与（`variety_routes.py` のほか、植え付け・収穫・日記・タスク・料理・アドバイス・写真の振り分けの各ルートと API の `app/api/varieties.py` からも呼び出し） |
| テンプレート側 | `effective_*` または VIEW 由来のカラムをそのまま表示 |

## SQLite Row の重複カラム名に関する注意（重要）

SQLiteの `Row` オブジェクトを dict として扱う場合、**同名カラムは最初に出現した値が優先される**（最後ではない）。これは `SELECT dr.*, lc.id as id` のようなクエリで、`dr.*` に含まれる `id`（リレーションテーブルのID）が `lc.id as id`（エンティティのID）を上書きする原因になる。

```python
# Bad — dr.* の id がリレーションテーブルの id になり、lc.id が無視される
'''SELECT dr.*, lc.id as id, c.name as crop_name ...
   FROM diary_relations dr
   JOIN plantings lc ON dr.location_crop_id = lc.id ...'''

# Good — dr.* を使わず、必要なカラムだけ明示的に列挙する
'''SELECT lc.id as id, c.name as crop_name, ...
   FROM diary_relations dr
   JOIN plantings lc ON dr.location_crop_id = lc.id ...'''
```

**ルール**: リレーションテーブル（`diary_relations`, `task_relations`）を JOIN するクエリでは、`dr.*` や `tr.*` を使わず、必要なカラムを明示的に SELECT すること。特に `id` と `location_id` は衝突しやすい。

**追加ルール**: `get_relations()` 等のリレーション取得クエリでは、結合先エンティティの主キーを **リレーションテーブルのFKカラム名と同じエイリアス** で返すこと。ルート側で `r['location_crop_id']`, `r['crop_id']` 等のFK名でアクセスするため、エイリアスが一致しないと `KeyError` になる。

```python
# Bad — lc.id as id だけでは r['location_crop_id'] でアクセスできない
'''SELECT lc.id as id, c.name as crop_name ...
   FROM diary_relations dr
   JOIN plantings lc ON dr.location_crop_id = lc.id ...'''

# Good — FK名と同じエイリアスを含める
'''SELECT lc.id as id, lc.id as location_crop_id, c.name as crop_name ...
   FROM diary_relations dr
   JOIN plantings lc ON dr.location_crop_id = lc.id ...'''
```

## 日付カラムの注意点

SQLiteは動的型付けのため、日付の保存形式が一定でない場合がある。
クエリで日付を比較・取得する際は `DATE()` 関数で形式を統一すること。

```python
# Good
DATE(entry_date) as date
WHERE DATE(planted_date) BETWEEN ? AND ?

# Bad（形式不一致の可能性）
entry_date as date
WHERE planted_date BETWEEN ? AND ?
```

## マイグレーションを書くときの注意

マイグレーションは起動のたびに全ファイルが `executescript` で再実行され、エラーは「already exists」以外も警告として握りつぶされる（`app/database.py`）。`executescript` は**最初のエラーで止まり、同じファイルの残りの文は実行されない**。

- `ALTER TABLE ... ADD COLUMN` は再実行すると duplicate column エラーになるので、**1ファイルに1つ**にする（複数あると、2回目以降の起動や新規 DB で後ろの文が実行されない）
- 実例: `003` は先頭の `crops.image_path` が `schema.sql` と重複してエラーになり、新規 DB では `diary_entries.image_path` が作られていなかった（`021` で補完、`tests/test_fresh_db_schema.py`）
- 新規 DB で列がそろうかは、テストの `app` フィクスチャ（tmp_path の新規 DB）で `PRAGMA table_info` を見て確かめる

## モデルのコーディングパターン

```python
from app.database import get_db

class Example:
    @staticmethod
    def get_all():
        db = get_db()
        return db.execute('SELECT * FROM examples ORDER BY id').fetchall()

    @staticmethod
    def get_by_id(example_id):
        db = get_db()
        return db.execute('SELECT * FROM examples WHERE id = ?', (example_id,)).fetchone()

    @staticmethod
    def create(name, description=None):
        db = get_db()
        cursor = db.execute(
            'INSERT INTO examples (name, description) VALUES (?, ?)',
            (name, description)
        )
        db.commit()
        return cursor.lastrowid
```

## キーワード検索の書き方

検索では、ひらがなとカタカナ、半角と全角を区別しない。列と検索語の両方を `app/utils/search_text.py` でそろえてから `LIKE` で比べる。列の側は SQLite の関数 `search_fold`（`get_db` で登録）、検索語の側は Python の `fold()` を使う。新しい検索もこの書き方にする（漢字とかなはそろわない）。

```python
from app.utils.search_text import fold

db.execute('SELECT * FROM crops WHERE search_fold(name) LIKE ?', (f'%{fold(keyword)}%',))
```

`%` `_` をエスケープする箇所では、`fold()` を先にかけてからエスケープする（全角の `％` `＿` は `fold()` で `%` `_` になるため）。`get_db` を通らない接続（`sqlite3` コマンド、マイグレーションの `sqlite3.connect`）には `search_fold` が無い。
