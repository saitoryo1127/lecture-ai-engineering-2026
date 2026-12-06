# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }


```text

```

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E316YSJXA461RU"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-06T13:33:49.862000+00:00 2026/12/06/[$LATEST]7d41a3180da448298471844e746f89e9 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:33:51.827000+00:00 2026/12/06/[$LATEST]7d41a3180da448298471844e746f89e9 Bedrock response: {"output": {"message": {"content": [{"text": "\"RAG\" は、異なる文脈で様々な意味を持つ略語です。以下にいくつかの一般的な意味を示します：\n\n1. **Research and Graduate Studies (研究および大学院研究)**：特に学術分野で、研究活動や大学院の研究に関連して使用されることがあります。\n\n2. **Risk Assessment and Governance (リスク評価とガバナンス)**：ビジネスやプロジェクト管理の文脈で、リスク評価とガバナンスのプロセスを指します。\n\n3. **Reality Augmented Graphics (リアリティ拡張グラフィックス)**：ゲームやバーチャルリアリティ技術において、現実世界とデジタル情報を組み合わせて表示する技術を指す場合もあります。\n\n4. **Reinforcement Learning with Advice and Guidance (アドバイスとガイダンスを用いた強化学習)**：人工知能や機械学習の分野で、アドバイスやガイダンスを取り入れた強化学習の方法論を指す場合もあります。\n\n具体的な文脈によって \"RAG\" の意味は異なるので、それが使われている環境や分野を考慮することが重要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 246, "totalTokens": 248, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:33:51.842000+00:00 2026/12/06/[$LATEST]7d41a3180da448298471844e746f89e9 REPORT RequestId: 0695a6cb-5aab-48f5-a1df-7f20feb502fd   Duration: 3795.69 ms    Billed Duration: 4144 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 347.82 ms

```text

```

- 気づき・疑問：決められたユーザーしか機能を使えないようになっている。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
〇動作
時刻: 2026-12-06T13:33:49.862+00:00（JSTでは 2026-12-06 22:33:49 頃）にモデル呼び出しログが出力され、2026-12-06T13:33:51.827+00:00 にBedrockの応答ログ、2026-12-06T13:33:51.842+00:00 に REPORT が記録されている

使ったモデル: us.amazon.nova-lite-v1:0

トークン数: 入力 2 トークン（inputTokens: 2）、出力 246 トークン（outputTokens: 246）、合計 248 トークン（totalTokens: 248、キャッシュ読み取り/書き込みは 0）

実行時間: Lambdaの Duration は 3795.69 ms（約3.80秒）、課金対象時間（Billed Duration）は 4144 ms（コールドスタートによる Init Duration が 347.82 ms）

〇公開範囲
画面のURL・API: インターネット上（またはデプロイされたエンドポイントURL）からアクセス可能な構成になっている一方、未認証リクエストに対して {"message":"Unauthorized"} が返っていることから、API（および認証が必要な機能）は認証・認可によって保護されている

ログインしないとできないこと: 認証が必要なAPI呼び出しやチャット推論の実行など、保護された機能は利用できず、未認証アクセス時は 401 系相当（{"message":"Unauthorized"}）で拒否される（実際に手元で未ログイン状態・トークンなし等でアクセスした挙動があれば追記してください）

〇構成
ログのコマンドや言及されているサービスから、チャット推論のバックエンドは AWS Lambda（関数名 chat_lambda_function_name）と Amazon Bedrock（us.amazon.nova-lite-v1:0）で構成され、ログは CloudWatch Logs（/aws/lambda/...）に集約されています。

「演習で作るアプリ」の表の役割と terraform state list の対応は、手元の Terraform ステート一覧を確認しながら以下のように整理します（実際のステート名に合わせて調整してください）。
表の役割	主なAWSサービス例	terraform state list の該当リソース（例・要確認）
フロントエンド配信 / 静的ホスティング	Amazon CloudFront / Amazon S3	aws_s3_bucket...、aws_cloudfront_distribution...
API エンドポイント / 認証	Amazon API Gateway / Cognito 等	aws_apigatewayv2_api... / aws_api_gateway_...、aws_cognito_...
チャット処理・推論呼び出し	AWS Lambda	aws_lambda_function...（chat_lambda_function_name に対応）
生成AIモデル（LLM）	Amazon Bedrock	（マネージド基盤上のモデル呼び出し。IAM権限等のリソースがある場合は該当リソース）
ログ収集・監視	Amazon CloudWatch Logs	aws_cloudwatch_log_group...

〇月額試算
前提条件
月間質問数: 例の 100人 × 1日10回 × 20日 = 20,000回 を採用（実際の想定利用数に変える場合はここを変更）

1回あたりのトークン数: ログの usage に基づき、入力 2 トークン／出力 246 トークン（単発の短い質問時の値。会話履歴を含めると入力トークン数は増加する）

モデル単価: us.amazon.nova-lite-v1:0（USクロスリージョン基準のオンデマンド単価）として、入力 $0.06 / 1M tokens、出力 $0.24 / 1M tokens を使用

その他サービス: Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用量に応じた料金および無料利用枠の控除は別枠とし、ここでは推論コストのみ（無料利用枠差し引き前）を計算

推論の月額計算
月間入力トークン数: 20,000回 × 2トークン = 40,000トークン（0.04M）

入力料金: (40,000 ÷ 1,000,000) × $0.06 = $0.0024

月間出力トークン数: 20,000回 × 246トークン = 4,920,000トークン（4.92M）

出力料金: (4,920,000 ÷ 1,000,000) × $0.24 = $1.1808

推論の月額合計: $0.0024 + $1.1808 = $1.1832（約 $1.18）

※マルチターン会話で履歴が蓄積したり、システムプロンプトやRAGのコンテキストが入力に乗ったりすると inputTokens が増え、その分だけ推論月額も上がります。

- AI ツールを使った箇所と、自分で確かめた範囲：計算含め全体をAIツールを使用し、根拠となる部分は自分で確かめた。
- 気づき・疑問：ログから料金の試算などを行うことができる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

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

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-???????-us-east-1 を削除しました。