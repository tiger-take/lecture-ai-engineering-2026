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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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
- STEP 4 の `cloudfront_distribution_id`：`E3F3P0NCJJSAF8`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T16:48:48.342000+00:00 2026/12/06/[$LATEST]ad1c02f1063b48e2aeba8dedbf3284ef Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:48:49.151000+00:00 2026/12/06/[$LATEST]ad1c02f1063b48e2aeba8dedbf3284ef Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！今日はどんなことをお話ししましょうか？何か質問や話したいことがありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 27, "totalTokens": 34, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:48:49.163000+00:00 2026/12/06/[$LATEST]ad1c02f1063b48e2aeba8dedbf3284ef REPORT RequestId: 32b51f36-1b35-42de-a14f-b891db6a0a2c	Duration: 2644.03 ms	Billed Duration: 3038 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 393.89 ms
```

- 気づき・疑問：ファイルシステムを使わずに S3（オブジェクトストレージ）＋CloudFront でフロント画面を配信するクラウドネイティブな構成や、Terraform が実物とコードの対応を管理するために state を S3 に保存する仕組みを実際に動かして理解できた。また、Cognito と API Gateway の連携により未認証アクセスが Lambda 起動前に 401 でブロックされる点や、CloudWatch Logs でトークン数・初回コールドスタート時間（Init Duration）まで確認できる点が勉強になった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイの動作確認（ログイン・チャット応答・未認証 401・CloudWatch Logs）を完了し、デプロイ済みリソースの構成（`terraform state list`）、公開範囲、および Amazon Bedrock（Nova Lite）の単価に基づく月額試算を整理した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  #### 1. 動作（ログで確かめたこと）
  - 実行時刻：`2026-12-06T16:48:48Z`（JST `2026-12-07 01:48:48`）
  - 使ったモデル：`us.amazon.nova-lite-v1:0`（自分の AWS アカウントの Bedrock がそのまま動作し、共有 Bedrock への切り替えは発生せず）
  - トークン数：`inputTokens: 7`、`outputTokens: 27`、`totalTokens: 34`
  - 実行時間：`Duration: 2644.03 ms`、`Billed Duration: 3038 ms`、`Init Duration: 393.89 ms`（コールドスタート）、`Max Memory Used: 90 MB` / `128 MB`

  #### 2. 公開範囲
  - **画面の URL（CloudFront）**：インターネット上に公開されており、URL を知っていればログイン画面（静的ファイル）自体は誰でも開ける。ただし S3 バケット自体は一般公開禁止で、CloudFront（OAC）経由でのみ配信される。
  - **サインアップ**：無効化（`allow_admin_create_user_only = true`）。画面にアカウント作成機能はなく、`terraform.tfvars` の `allowed_emails` に登録されたメールアドレス以外はログインできない。
  - **API（API Gateway `POST /chat`）**：Cognito Authorizer で保護されている。ログインせずに呼ぶと API Gateway 層で `HTTP/1.1 401 Unauthorized` が返ってブロックされ、Lambda や Bedrock は一切呼び出されない。

  #### 3. 構成（役割と `terraform state list` のリソース対応）
  - **画面の配信（CDN）**：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
  - **画面ファイルの保存**：`aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`
  - **利用者の認証**：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
  - **API の入口**：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用 OPTIONS / Gateway Response 群
  - **アプリの処理・権限**：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`、`aws_iam_role_policy_attachment.chat_lambda_basic`
  - **回答の生成（Bedrock）**：`aws_lambda_function.chat` の環境変数 `MODEL_ID` および `aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel` / `InvokeModelWithResponseStream` 権限）
  - **ログ**：`aws_cloudwatch_log_group.chat_lambda`（保存期間 7 日）
  - **state の保存先（Terraform 管理外）**：`setup-state-bucket.sh` で作成した S3 バケット（暗号化・バージョニング・パブリックアクセスブロック有効）

  #### 4. 月額試算（無料利用枠を引く前の試算）
  - **前提（利用量の仮定）**：利用者 100 人 × 1 日 10 回 × 20 日 = **20,000 回 / 月**
  - **モデル単価**（Amazon Bedrock `us-east-1` オンデマンド、`us.amazon.nova-lite-v1:0`）：
    - 入力：0.06 ドル / 100 万トークン（0.00006 ドル / 1,000 トークン）
    - 出力：0.24 ドル / 100 万トークン（0.00024 ドル / 1,000 トークン）
  - **推論の月額計算**：
    - **① 今回のログ実測値そのまま（入力 7 / 出力 27 トークン）の場合**：
      - 入力：20,000 × 7 = 140,000 トークン → `0.14 × 0.06 = 0.0084 ドル`
      - 出力：20,000 × 27 = 540,000 トークン → `0.54 × 0.24 = 0.1296 ドル`
      - **推論合計：0.138 ドル / 月**（1 ドル 150 円換算で約 21 円）
    - **② 会話履歴が積み上がる実運用想定（平均 入力 1,000 / 出力 300 トークン）の場合**：
      - 入力：20,000 × 1,000 = 2,000 万トークン → `20 × 0.06 = 1.20 ドル`
      - 出力：20,000 × 300 = 600 万トークン → `6 × 0.24 = 1.44 ドル`
      - **推論合計：2.64 ドル / 月**（約 396 円）
  - **その他の AWS サービスの費用感（無料枠適用前と無料枠の条件）**：
    - API Gateway（REST）：20,000 回 × 3.50 ドル / 100 万回 ≒ **0.07 ドル**（無料枠：12 か月間・月 100 万回）
    - Lambda：リクエスト 20,000 回（約 0.004 ドル）＋ 0.125 GB × 3 秒 × 20,000 回 = 7,500 GB-秒 × 0.0000166667 ドル ≒ **0.13 ドル**（常時無料枠：月 100 万回・40 万 GB-秒）
    - S3 / CloudFront / CloudWatch Logs / Cognito：数 MB の静的ファイル・ログ保存 7 日・100 MAU 規模では合計 **0.10 ドル未満**（CloudFront 月 1TB 転送、CloudWatch Logs 5GB、Cognito 10,000 MAU まで常時無料枠あり）
    - **全体合計（無料枠適用前）**：実測トークン前提で約 **0.35〜0.50 ドル / 月**、会話履歴込みの実運用想定でも約 **3.0 ドル / 月** 程度。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - **AI ツールを使った箇所**：第7回のアーキテクチャ図解ドキュメントの作成、Windows ローカル環境でのツール導入・Vite ビルドエラー（`@rolldown/binding-win32-x64-msvc`）の原因調査と解消、CloudWatch Logs や `terraform state list` の取得および Bedrock 料金調査・`answer.md` 下書き作成。
  - **自分で確かめた範囲**：AWS SSO プロファイル作成とログイン、state 用 S3 バケット作成、`terraform.tfvars` の設定、Terraform の `init`/`fmt`/`validate`/`plan`/`apply` の実行、公開 URL への招待メール仮パスワードでのログインとチャット応答確認。
- 気づき・疑問：Amazon Nova Lite はトークン単価が非常に安く、月 2 万回規模でも会話履歴を含めて月額数ドル程度に収まることが分かった。一方で、会話を長く続けると毎回過去の会話履歴も入力トークンとして再送信されるため、履歴の保持ターン数制限や入力文字数制限（4,000 文字）などの設計がコスト管理上重要だと実感した。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
