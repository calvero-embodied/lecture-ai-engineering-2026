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

- どこまで進んだか：発展2（2-1のGreenへの全面切り替えまで）
- やったこと：TerraformによるAWS環境の構築、Cognito認証、Bedrockによる回答生成、未認証アクセスの拒否確認、月額費用の試算、Nova LiteとNova Microの比較、Gemini APIへの接続、Secrets ManagerによるAPIキー管理、出力トークン上限の改善、Lambdaのバージョン管理とエイリアス化、カナリアリリース、Greenへの全面切り替え、AWSリソースの削除を実施した。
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

- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを利用してTerraformの設定変更、Pythonコードの実装、エラーの原因分析、ログの集計、費用試算、カナリアリリースの判断基準の検討、回答の整理を行った。AWSへのログイン、コード変更、planの確認、apply、ブラウザからの質問、curlによる認証確認、AWS CLIによる動作検証、CloudWatch Logsの取得、切り替えの判断とリソースの削除は自分で実施した。
- 気づき・疑問：会話履歴により入力トークン数が増加することを実測できた。また、モデルの評価には推論単価だけでなく、実際の出力トークン数、回答品質、応答性能を組み合わせた判断が必要だと感じた。Geminiへの接続では、APIの正常応答だけでなくfinishReasonも確認することの重要性を学んだ。APIキーの安全な管理やIAMの最小権限化、CloudWatchへの回答全文の記録に伴う機密情報保護も重要だと考えた。カナリアリリースでは、事前に判断基準を設定し、観測数が不足した場合に追加測定することが重要だと理解した。Lambdaのエイリアスを利用することで、API Gatewayやアプリケーション本体の再デプロイなしに配信先を変更できる点も有用だと感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：

  terraform.tfvarsのmodel_idを
  us.amazon.nova-lite-v1:0から
  us.amazon.nova-micro-v1:0に変更した。

  より低コストなモデルに変更することで、
  回答品質、応答性能、推論費用にどのような差が
  生じるかを確認するためである。

- plan の差分（最後の行と、変わるリソース）：

  Plan: 0 to add, 1 to change, 0 to destroy.

  aws_lambda_function.chatの環境変数MODEL_IDのみが変更された。
  LambdaのソースコードやAPI Gatewayなどに変更はなかった。

  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

- 変更の前後の結果（同じ質問での違い）：

  新しい会話を開始し、両モデルに同じ質問を送信した。

  質問：
  ゼロトラストセキュリティとは何ですか？
  3つのポイントで説明してください。

  | 比較項目 | Nova Lite | Nova Micro |
  |---|---:|---:|
  | 入力トークン数 | 17 | 17 |
  | 出力トークン数 | 327 | 398 |
  | Lambda実行時間(ms) | 4359.90 | 3945.63 |
  | Billed Duration(ms) | 4702 | 4292 |
  | Init Duration(ms) | 341.44 | 345.77 |
  | 最大メモリ使用量(MB) | 90 | 90 |
  | stopReason | end_turn | end_turn |
  | 推論費用の試算(USD) | 0.00007950 | 0.000056315 |

  両モデルとも質問に対応した回答を生成した。
  Nova Microでは最小権限の原則への言及も確認でき、
  今回の質問では明確な品質低下は見られなかった。

  Nova MicroはNova Liteより出力トークン数が多かったが、
  参考単価に基づく推論費用は約29.2%低かった。
  Lambda実行時間も約9.5%短かった。

  ただし、各モデル1回ずつの測定であり、
  応答性能や回答品質の一般的な優劣を示すものではない。

- 戻し方と、戻した結果：

  terraform.tfvarsのmodel_idを
  us.amazon.nova-lite-v1:0に戻した。

  Plan: 0 to add, 1 to change, 0 to destroy.

  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

  CloudWatch Logsで以下の出力を確認した。

  Using model: us.amazon.nova-lite-v1:0

  Lambda実行時間は4893.25ms、
  Billed Durationは5270ms、
  Init Durationは375.84ms、
  最大メモリ使用量は90MBであった。

  Nova Liteで正常に回答が生成されることを確認した。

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

  ・APIエラーが0件であること。
  ・質問に対して適切な回答が返ること。
  ・ウォーム時の平均実行時間がBlueの2倍以内であること。
  ・Greenへの10%の確率的な振り分けを確認すること。
  ・Greenの呼び出しを最低3回観測すること。
  ・同一トークン数を仮定した推論費用がBlueより安価であること。

  30回のリクエストを送信し、Greenの観測数が
  不足する場合は追加測定する。
  基準を満たさない場合はBlueに切り戻す。
- 2-1 Green の変更：

  Lambdaのpublishをtrueに変更し、バージョン管理を有効化した。
  liveエイリアスを作成し、API Gatewayの接続先を変更した。
  Version 1（Nova Lite）をBlueとして固定し、
  Version 2（Nova Micro）をGreenとして発行した。
  Terraformでstable_versionとcanary_weightを管理し、
  Blue 90%、Green 10%のカナリア配信を実施した。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：

  エイリアス化：
  Plan: 3 to add, 3 to change, 2 to destroy.

  カナリアリリース：
  Plan: 0 to add, 2 to change, 0 to destroy.

  Greenへの全面切り替え：
  Plan: 0 to add, 1 to change, 0 to destroy.

  切り戻し：未実施。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：

  最初の30回ではBlueが28件、Greenが2件であった。
  Greenの観測数が事前に定めた基準の3件に達しなかったため、
  20回の追加測定を実施した。

  | 評価項目 | Blue | Green |
  |---|---:|---:|
  | 呼び出し回数 | 44 | 6 |
  | 実測配信比率 | 88% | 12% |
  | ウォーム時の測定数 | 44 | 5 |
  | 平均実行時間(ms) | 1649.83 | 1269.16 |
  | 最短実行時間(ms) | 1075.22 | 1148.21 |
  | 最長実行時間(ms) | 2910.95 | 1410.64 |

  全50件でアプリケーションのステータスコード200を確認し、
  エラーは0件であった。
  Greenのウォーム時平均実行時間はBlueの0.769倍で、
  約23.1%短かった。

  CloudWatch Logsのログストリームのバージョン番号と
  Using modelの出力から、モデルの振り分けを確認した。

  Greenの6件の回答内容も確認した。
  一部に最小権限への言及不足や表現上の問題があったが、
  今回の質問にはおおむね適切な回答が得られた。
  同一トークン数を仮定した場合、参考単価ベースで
  Nova Microの推論費用はNova Liteより約41.7%低い。
  ただしサンプル数が少なく、一般的な性能や品質を
  保証するものではない。
  また、性能集計は直近30分間のウォーム時ログを対象とした。
- 2-1 切り替えたか、切り戻したか、その理由：

  事前に定めた判断基準を満たしたため、
  Green（Version 2）への100%切り替えを実施した。
  Lambda本体やAPI Gatewayを再デプロイせず、
  liveエイリアスのみを更新した。

  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

  エイリアスの更新は1秒で完了した。
  get-aliasでVersion 2、RoutingConfigがnullであることを確認した。
  CloudWatch Logsでも以下のモデルが実行されたことを確認した。

  [2] Using model: us.amazon.nova-micro-v1:0

  切り替え後のLambda実行時間は4213.87msであった。
- 2-1 切り戻しにかかった時間：未実施のため未測定。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：未実施。
- 2-2 使った AI と、指示（貼り付け）：発展2-2は未実施。
- 2-2 ① デプロイの報告と、自分の判断：未実施。
- 2-2 ② カナリアの状況の報告と、自分の判断：未実施。
- 2-2 ③ 切り替えの報告と、自分の判断：未実施。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：未実施。

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：

  Apply complete! Resources: 0 added, 0 changed, 37 destroyed.

  保存したdestroy planをterraform applyで適用した。
  CloudFrontを含む37件のリソースの削除が完了した。
  terraform state listでも管理中のリソースがないことを確認した。

- state 用のバケットの削除：

  Versions: 34 件を削除しました。
  DeleteMarkers: 21 件を削除しました。
  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。

- その他：

  Terraformの管理外で作成したSecrets Managerの
  simplechat/gemini-api-keyについても削除要求が成功した。
