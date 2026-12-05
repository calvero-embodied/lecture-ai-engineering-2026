# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：
- STEP 4 の `cloudfront_distribution_id`：E2LD9EZ3KEPTGI
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T13:51:55.326000+00:00 2026/12/05/[$LATEST]ffb34a5b567b46d78ee4255b0f33dbc2 Using model: us.amazon.nova-lite-v1:0
2026-12-05T13:51:56.443000+00:00 2026/12/05/[$LATEST]ffb34a5b567b46d78ee4255b0f33dbc2 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、AIモデルはリアルタイムの情報にアクセスできないため、今日の東京の天気はわかりません。リアルタイムの天気情報を得るには、天気予報ウェブサイトやアプリを利用するか、インターネットで検索することをお勧めします。例えば、「今日の東京の天気」と検索することで、最新の天気情報を得ることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 81, "totalTokens": 89, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:51:56.445000+00:00 2026/12/05/[$LATEST]ffb34a5b567b46d78ee4255b0f33dbc2 REPORT RequestId: c36dfcd0-5da0-413a-b42c-6294a26102c5	Duration: 2895.36 ms	Billed Duration: 3239 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 343.24 ms
2026-12-05T13:52:10.923000+00:00 2026/12/05/[$LATEST]ffb34a5b567b46d78ee4255b0f33dbc2 Using model: us.amazon.nova-lite-v1:0
2026-12-05T13:52:11.816000+00:00 2026/12/05/[$LATEST]ffb34a5b567b46d78ee4255b0f33dbc2 Bedrock response: {"output": {"message": {"content": [{"text": "2021年1月20日より、ジョー・バイデンが第46代アメリカ合衆国大統領に就任しました。ジョー・バイデン氏は民主党に所属しており、それ以前はバラク・オバマ政権下で副大統領を務めていました。バイデン氏は、2020年11月3日に行われた大統領選挙で、現職のドナルド・トランプ氏を破って当選しました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 102, "outputTokens": 104, "totalTokens": 206, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:52:11.818000+00:00 2026/12/05/[$LATEST]ffb34a5b567b46d78ee4255b0f33dbc2 REPORT RequestId: 9380bd1a-9757-483d-bc3d-2fb97d4024d5	Duration: 895.21 ms	Billed Duration: 896 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
2026-12-05T13:52:36.046000+00:00 2026/12/05/[$LATEST]ffb34a5b567b46d78ee4255b0f33dbc2 Using model: us.amazon.nova-lite-v1:0
2026-12-05T13:52:38.135000+00:00 2026/12/05/[$LATEST]ffb34a5b567b46d78ee4255b0f33dbc2 Bedrock response: {"output": {"message": {"content": [{"text": "ゼロトラストセキュリティとは、従来のセキュリティモデル（例：企業の内部からアクセスする従業員）とは異なり、すべてのアクセス要求に対して認証と承認を求めるセキュリティアプローチです。以下に、ゼロトラストセキュリティの3つの主なポイントを説明します。\n\n1. **すべてのアクセスを検証する**：ゼロトラストセキュリティでは、ユーザーやデバイスがアクセスを要求するたびに、その要求を検証する必要があります。これは、企業のネットワークやリソースにアクセスする前に、ユーザーやデバイスが認証や承認を受けていることを確認することを意味します。\n2. **最小特権の原則**：ゼロトラストセキュリティは、ユーザーやデバイスに必要な最小限の特権のみを与えるという原則に基づいています。これは、攻撃者がシステムにアクセスした場合に、アクセスできるリソースや情報が最小限に抑えられることを意味します。\n3. **継続的な監視と制御**：ゼロトラストセキュリティでは、アクセス要求の継続的な監視と制御が重要です。これは、ユーザーやデバイスが一度アクセスを許可された後も、そのアクセスが継続的に検証され、不審なアクティビティが検出された場合はアクセスが制限されることを意味します。\n\nこれらのポイントにより、ゼロトラストセキュリティは、企業のネットワークやリソースを保護し、セキュリティリスクを軽減するのに役立ちます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 227, "outputTokens": 319, "totalTokens": 546, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:52:38.137000+00:00 2026/12/05/[$LATEST]ffb34a5b567b46d78ee4255b0f33dbc2 REPORT RequestId: c6d9fddb-ddef-4a1f-984e-1a0a7bc74aee	Duration: 2091.17 ms	Billed Duration: 2092 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：Terraformのplanを事前に確認することで、構築対象やIAM権限を把握できた。また、認証されていないAPIアクセスが401で拒否されることを確認できた。Bedrockのモデル単体では最新情報を取得できないため、RAGやMCPとの組み合わせが重要だと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：TerraformによるAWS環境の構築、Cognito認証、Bedrockによる回答生成、CloudWatch Logsの確認、未認証アクセスの拒否確認、月額費用の試算を行った。
- 基礎の記録：

  - 動作：
    2026年12月5日22時51分～22時52分（JST）にNova Liteで3回質問した。
    入力トークン数は8、102、227、出力トークン数は81、104、319だった。
    Lambdaの実行時間は2895.36ms、895.21ms、2091.17msだった。
    初回のInit Durationは343.24msで、最大メモリ使用量はいずれも90MBだった。

  - 公開範囲：
    CloudFrontの画面はインターネットからアクセス可能だが、チャット機能はCognitoに登録された利用者のみ利用できる。
    自由なサインアップはできず、未認証のAPIアクセスはHTTP 401で拒否された。
    S3の直接公開を禁止し、CloudFront経由で画面を配信する構成となっている。

  - 構成：
    terraform state listで以下のリソースを確認した。
    - CloudFront: aws_cloudfront_distribution.website
    - S3: aws_s3_bucket.website
    - Cognito: aws_cognito_user_pool.chatbot
    - API Gateway: aws_api_gateway_rest_api.chatbot
    - Lambda: aws_lambda_function.chat
    - CloudWatch Logs: aws_cloudwatch_log_group.chat_lambda
    - IAM: aws_iam_role.chat_lambda
    - Bedrock: LambdaからNova Liteを呼び出す構成

  - 月額試算：
    利用者100人、1日10回、月20日利用と仮定し、月間20000回の質問を想定した。
    実測3回の平均入力トークン数は112.33、平均出力トークン数は168。
    Nova Liteの100万トークンあたりの参考単価は入力0.06 USD、出力0.24 USD。
    入力費用：20000 × 112.33 × 0.06 / 1000000 = 約0.1348 USD
    出力費用：20000 × 168 × 0.24 / 1000000 = 0.8064 USD
    合計：約0.9412 USD/月。
    無料枠適用前の推論費用のみであり、他のAWSサービスの費用は含まない。
    料金参照先：https://aws.amazon.com/bedrock/pricing/
    AWS公式解説：https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/

- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを用いてコマンドの確認、Terraformのエラー解消、planの確認、ログ分析、費用計算、回答の整理を行った。AWSへのログイン、planの確認、apply、画面からの質問、curlによる認証確認、ログ取得は自分で実行した。
- 気づき・疑問：会話履歴により入力トークン数が増加することを実測できた。また、IAMのResourceがワイルドカードになっているため、商用環境では最小権限化が必要だと考えた。CloudWatchへの回答全文の出力についても、機密情報保護の観点で検討が必要だと感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Google Gemini API、gemini-3.5-flash-lite。
- API の仕様（認証・リクエストとレスポンスの形）：

  HTTPS POSTでgenerateContentを呼び出す。
  認証にはx-goog-api-keyヘッダーを使用する。
  リクエストはcontents、role、parts、textで構成される。
  assistantロールはmodelに変換する。
  レスポンスはcandidates[0].content.partsから回答を取得し、
  usageMetadataからトークン数を確認する。
  finishReasonで生成の終了理由を確認する。
- API キーの渡し方：

  CodespacesのGEMINI_API_KEYをAWS Secrets Managerに登録した。
  TerraformではシークレットのARNのみを参照し、
  Lambdaの実行時にGetSecretValueでAPIキーを取得する。
  IAMポリシーは対象シークレットのみに限定した。
  取得したキーはLambdaの実行環境内でキャッシュする。
  APIキーをソースコードやTerraform stateに保存しない構成とした。
- 観測した失敗と、その原因・修正の根拠：

  会話の2回目の質問でfinishReasonがMAX_TOKENSとなった。
  出力508トークンに対しmaxOutputTokensが512であったため、
  出力上限に到達したことが原因と判断した。

  maxOutputTokensを512から1024に変更して再デプロイした。
  同じ2つの質問で再検証した結果、
  2回目は出力600トークン、finishReasonはSTOPとなった。
  出力上限による打ち切りが解消したことを確認した。
  ただし出力上限の拡大はコスト増加につながる可能性がある。
- 動作の結果（Lambda のログなど）：

  Plan: 1 to add, 1 to change, 0 to destroy.
  Apply complete! Resources: 1 added, 1 changed, 0 destroyed.

  | 測定 | 入力 | 出力 | 実行時間(ms) | 終了理由 |
  |---|---:|---:|---:|---|
  | 改善前1回目 | 16 | 385 | 5044.80 | STOP |
  | 改善前2回目 | 417 | 508 | 3865.36 | MAX_TOKENS |
  | 改善後1回目 | 16 | 358 | 4915.41 | STOP |
  | 改善後2回目 | 390 | 600 | 3658.33 | STOP |

  Using model: gemini-3.5-flash-lite
  最大メモリ使用量は全て92MBであった。
  会話履歴を含む複数回の質問でもAPI応答を確認した。
  AIによるコード変更案を利用し、
  Terraform planとCloudWatch Logsを自分で確認した。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

  LambdaのソースコードとTerraform定義を元に戻し、
  model_idをNova Liteに変更した。

  Plan: 0 to add, 1 to change, 1 to destroy.

  Gemini用IAMポリシーと環境変数を削除し、
  Bedrockへの接続処理に復旧した。

  Using model: us.amazon.nova-lite-v1:0

  Bedrockから正常に回答が返ることを確認した。
  Lambda実行時間は3697.82ms、最大メモリ使用量は90MB。

  切り戻し後のterraform planでは、
  No changes. Your infrastructure matches the configuration.
  と表示され、構成差分がないことを確認した。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
