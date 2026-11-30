# アーキテクチャ制約ルール

このファイルはコードを編集する際に必ず遵守すべきアーキテクチャ上の制約を記述する。

## Lambda アーキテクチャ

データフロー: EventBridge → rss-crawler Lambda → DynamoDB → (Stream) → notify-to-app Lambda → Slack

- rss-crawler: EventBridge のスケジュールトリガーで起動し、RSS を取得して DynamoDB に書き込む
- notify-to-app: DynamoDB Stream のトリガーで起動し、Bedrock で要約して Slack に投稿する
- 2 つの Lambda は直接呼び出し関係にない。DynamoDB Stream が唯一の連結点

監視の経路はこれとは独立している: CloudWatch Logs (メトリクスフィルター) → CloudWatch アラーム → alarm-to-slack Lambda → Slack

- alarm-to-slack: CloudWatch アラームのアクションから直接呼ばれる。SNS は挟まない
- 記事配信の経路とは Webhook を分ける。`alertWebhookUrlParameterName` が指すパラメータ (既定 `/WhatsNew/AlertURL`) だけを読み、配信用パラメータへの権限は持たない
- 検出対象は notify-to-app と rss-crawler が握りつぶす失敗。どちらも例外をログに出して処理を続けるため、Lambda の `Errors` メトリクスには現れない (#46)
- notify-to-app が出すマーカー文字列 `NOTIFY_TO_APP_UNHANDLED_EXCEPTION` は `lambda/notify-to-app/index.py` と `lib/whats-new-summary-notifier-stack.ts` の 2 箇所にある。片方だけ変えると検出が静かに止まる。`lambda/notify-to-app/test_index.py` の `TestMarkerMatchesTheMetricFilter` が乖離を検出する
- 運用手順は `.claude/runbooks/silent-failure-check.md`

## DynamoDB 設計

テーブル名: `WhatsNewRSSHistory` (CDK で生成される物理名は異なる)

キー構造:
- パーティションキー: `url` (STRING)
- ソートキー: `notifier_name` (STRING)

重複排除は `put_item` の上書き動作で自然に解決される。明示的な重複チェックは不要で、行わない。

アイテムに含まれるフィールド: `url`, `notifier_name`, `title`, `category`, `pubtime`, `expire_at`

`expire_at` は TTL 属性で、`pubtime` (UTC とみなす) に `rssHistoryRetentionDays` 日を足した epoch 秒。`now()` ではなく `pubtime` から数えるのは、毎時の上書きを同一内容に保ち、Stream に MODIFY レコードを出さないため。rss-crawler は公開から 8 日未満 (`elapsed_time.days > 7` で除外) の記事を書き込み続けるので、それより早く TTL で消すと次のクロールで INSERT が再発生し、同じ記事を二重に通知する。CDK は 9 日未満の値で synth を失敗させる。2026-12-01 より前に書かれたアイテムには `expire_at` がなく、TTL では消えない。

## DynamoDB Stream

- StreamViewType: `NEW_IMAGE`
- batchSize: `1`（CDK: `DynamoEventSource` の設定値）
- startingPosition: `LATEST`
- notify-to-app は `eventName == "INSERT"` のレコードのみ処理する。`REMOVE` / `UPDATE` はスキップする
- Stream イベント内の DynamoDB 属性アクセスパスは厳密に一致させること:
  ```python
  entry["dynamodb"]["NewImage"]["category"]["S"]
  entry["dynamodb"]["NewImage"]["pubtime"]["S"]
  entry["dynamodb"]["NewImage"]["title"]["S"]
  entry["dynamodb"]["NewImage"]["url"]["S"]
  entry["dynamodb"]["NewImage"]["notifier_name"]["S"]
  ```

## Lambda 同時実行数制限 (変更禁止)

notify-to-app の `reservedConcurrentExecutions` は `1` に固定されている。

変更禁止の理由: Slack の Incoming Webhook と Bedrock の InvokeModel API のレート制限対策。並列実行すると両方のエンドポイントでエラーが発生する。この値を増やしてはならない。

CDK での設定箇所: `lib/whats-new-summary-notifier-stack.ts` の `PythonFunction` コンストラクタ内 `reservedConcurrentExecutions: 1`

## EventBridge → Lambda イベント構造

CDK 側 (`lib/whats-new-summary-notifier-stack.ts`) で以下のキー名でペイロードを構築している:

```typescript
RuleTargetInput.fromObject({ notifierName, notifier })
```

Lambda 側 (`lambda/rss-crawler/index.py`) で以下のキー名で読み取る:

```python
notifier_name = event["notifierName"]   # キャメルケース
notifier = event["notifier"]
rss_urls = notifier["rssUrl"]           # cdk.json の notifier オブジェクト内フィールド
```

CDK 側のキー名と Lambda 側のキー名は必ず一致させること。変更する場合は両ファイルを同時に変更する。

## Bedrock パラメータ

ライブラリ: `strands-agents`。モデルの生成は `lambda/notify-to-app/index.py` の `build_model()` に集約され、`MODEL_API_MODE` で 3 経路に分岐する。

```python
# responses-runtime: bedrock-runtime の Responses API（現行の本番設定）
OpenAIResponsesModel(
    model_id=MODEL_ID,
    client_args={
        "base_url": f"https://bedrock-runtime.{MODEL_REGION}.amazonaws.com/openai/v1",
        "api_key": provide_token(region=MODEL_REGION),
    },
    params={
        "max_output_tokens": max_tokens,
        "reasoning": {"effort": "medium"},
        "extra_body": {"prompt_cache_options": {"mode": "explicit"}},
    },
)

# responses: bedrock-mantle の Responses API
OpenAIResponsesModel(
    model_id=MODEL_ID,
    bedrock_mantle_config={"region": MODEL_REGION},
    params={"max_output_tokens": max_tokens, "reasoning": {"effort": "medium"}},
)

# converse: bedrock-runtime の Converse API
BedrockModel(
    model_id=MODEL_ID,
    region_name=MODEL_REGION,
    temperature=0.1,
    top_p=0.1,
    max_tokens=max_tokens,
    streaming=False,
)
```

- 現行モデル: `us.openai.gpt-6-luna`（`modelApiMode=responses-runtime`、2026-09-24 に `openai.gpt-5.6-luna` / `responses` から切り替え）。リージョンは `us-west-2`（`cdk.json` の `modelRegion`）
- `max_tokens` は 4096（`summarize_blog()` 内）。Responses 経路では `max_output_tokens` という名前で渡す
- GPT-5.6 / GPT-6 系の推論モデルは `temperature` と `top_p` を受け付けない（Responses 経路は HTTP 400 `unsupported_parameter`、Converse 経路は `ValidationException: This model doesn't support the temperature field`）。Responses 経路にこれらを追加してはならない
- `responses-runtime` 経路はプロンプトキャッシュを明示モードにし、区切り（ブレークポイント）を置かない。既定の暗黙モードでは記事本文まで含むプロンプト全体が入力単価の 1.25 倍で書き込まれるのに、次の記事とは一致せず読まれないため (#59)。ブレークポイントを追加すると書き込み課金が復活する
- `streaming=False` は Converse 経路で固定。True にするとレスポンスのパースロジックが壊れる
- Lambda 環境変数 `MODEL_ID` / `MODEL_REGION` / `MODEL_API_MODE` から読み込む（cdk.json の context 値がスタックで注入される）
- モデルを追加・変更する手順は `.claude/rules/infrastructure-requirements.md` と `DEPLOY_ja.md` を参照する

レスポンスのパース方法: モデル出力の XML タグから regex で抽出する。`summary` / `twitter` / `threads` / `bluesky` の 4 タグすべてが必要で、1 つでも欠けると `ValueError` を送出する（リトライ処理は持たない）。

```python
summary_matches = re.findall(r"<summary>([\s\S]*?)</summary>", outputText)
twitter_matches = re.findall(r"<twitter>([\s\S]*?)</twitter>", outputText)
# threads / bluesky も同じ形で抽出する
```

## F1 グロッサリー

場所: `lambda/notify-to-app/index.py` の `summarizer_name == "Formula1ProfessionalJapanese"` ブランチ内、`<glossary>` タグ内

含まれる内容:
- `<names>`: 現役・元ドライバー名、チーム代表名（例: Max Verstappen → マックス・フェルスタッペン、角田裕毅はそのまま）
- `<teams>`: 全 F1 チーム名（例: McLaren → マクラーレン、Alpine → アルピーヌ）
- `<technical_terms>`: F1 技術用語（例: Safety Car → セーフティカー、Qualifying → 予選）

変更禁止の理由: プロンプト全体が「グロッサリーに記載の日本語表記を必ず使え」という強制ルールで動作している。エントリを削除・変更すると Slack 投稿の表記が揺れ、ユーザー体験が壊れる。

新しいドライバーやチームを追加する場合は `<names>` または `<teams>` に追記する。既存エントリの日本語表記は変更しない。
