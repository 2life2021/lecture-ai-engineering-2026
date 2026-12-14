# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2S0J53PFZR78O`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T05:23:48.604000+00:00 Using model: us.amazon.nova-lite-v1:0
2026-12-14T05:23:49.474000+00:00 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！お元気ですか？今日は何か特別なことを計画していますか、それとも何かお手伝いが必要ですか？何でも聞いてくださいね！😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 46, "outputTokens": 38, "totalTokens": 84, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T05:23:49.485000+00:00 REPORT RequestId: 0c684dad-5c43-4f95-91a6-93decba7a2d9 Duration: 2614.75 ms Billed Duration: 2889 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 274.00 ms
```

- 気づき・疑問：ログから利用モデル、トークン数、Lambda の実行時間とメモリ使用量を確認できた。今回の入力は46トークン、出力は38トークンで、実行時間は約2.6秒だった。会話履歴も入力に含まれるため、やりとりが長くなるほど入力トークン数と推論費用が増えると気づいた。また、ログインせずに API を呼ぶと `401` になり、認証で保護されていることを確認できた。疑問：CloudWatch Logs の保存期間と、その利用料金はどの程度だろうか。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraform の plan と apply を確認し、公開アプリから質問を送って回答を確認した。未ログインでの API 呼び出しと Lambda の実行ログも確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-14 05:23 UTC に Amazon Nova Lite（`us.amazon.nova-lite-v1:0`）で回答を確認した。ログでは入力46・出力38トークン、Lambda の実行時間 2614.75 ms（請求対象 2889 ms）、最大メモリ使用量 90/128 MB だった。未ログインの `POST /chat` は `HTTP/2 401` を返した。
  - 公開範囲：CloudFront の画面 URL は公開しない。画面自体は CloudFront からアクセスできるが、チャットの利用には Cognito へのログインが必要で、ログインできるのは `allowed_emails` に登録された1アドレスのみ。利用者自身のサインアップは無効。`POST /chat` は Cognito 認証で保護され、未認証では Lambda が呼ばれず 401 になる。
  - 構成：画面配信は `aws_cloudfront_distribution.website`、画面ファイル保存は `aws_s3_bucket.website` と `aws_s3_object` 群（S3 は CloudFront 経由の読み取りだけを許可）。認証は `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`。API は `aws_api_gateway_rest_api.chatbot`、Cognito authorizer、`POST /chat` と Lambda integration。処理は `aws_lambda_function.chat` と実行ロール・Bedrock 呼び出し権限。回答生成は Lambda から Amazon Bedrock の Nova Lite を呼び出す。ログは `aws_cloudwatch_log_group.chat_lambda`。Terraform state 用の S3 バケットはアプリ用リソースとは別に setup スクリプトで作成した。
  - 月額試算（推論のみ）：利用者100人 × 1日10回 × 20日 = 20,000回/月と仮定。今回のログの1回分（入力46・出力38トークン）が毎回同じと仮定し、Nova Lite の単価を入力 $0.06/100万トークン、出力 $0.24/100万トークンとして計算した。入力は 20,000 × 46 = 920,000 トークンで $0.0552、出力は 20,000 × 38 = 760,000 トークンで $0.1824、合計 **$0.2376/月（約$0.24/月）**。AWS 無料利用枠を差し引く前の推論料金のみで、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs などの料金、税、為替は含めない。単価は [Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/) を参照。
- AI ツールを使った箇所と、自分で確かめた範囲：AI に Terraform のリソース一覧・モデル設定・Lambda ログの確認と試算を手伝わせた。アプリから質問を送り、回答が返ること、未ログイン API が 401 になることを自分で確認した。
- 気づき・疑問：会話履歴も入力トークン数に含まれるため、会話が長くなると推論費用も増える。今回の約$0.24/月は実測した短い会話を一定とした推論だけの試算なので、実際の利用量や他の AWS サービス料金も見積もる必要がある。CloudWatch Logs の保存期間と利用料金も確認したい。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
