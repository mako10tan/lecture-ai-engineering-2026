# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：  
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

Plan: 36 to add, 0 to change, 0 to destroy.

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
- STEP 4 の `cloudfront_distribution_id`：
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text

website_bucket_name = "simplechat-web-e221b8ab32efd344fa7929d0d4"

cloudfront_distribution_id = "E7XBKCKGGNA16"

HTTP/2 401 

2026-12-04T10:38:11.508000+00:00 2026/12/04/[$LATEST]a9ed7664792140c3852c3eb8bd7b8a54 Using model: us.amazon.nova-lite-v1:0
2026-12-04T10:38:13.055000+00:00 2026/12/04/[$LATEST]a9ed7664792140c3852c3eb8bd7b8a54 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの天気予報にアクセスする機能は備わっていません。天気予報は日々変化するため、最新の情報を得るには気象庁のウェブサイトや天気アプリを使用することをお勧めします。\n\n東京の天気と予想最低気温を調べたい場合は、以下のウェブサイトやアプリが役立つかもしれません：\n\n1. **ウェザーニュース** - [tenki.jp](https://tenki.jp/)\n2. **Yahoo!天気** - [weather.yahoo.co.jp](https://weather.yahoo.co.jp/)\n3. **気象庁** - [www.jma.go.jp](http://www.jma.go.jp/jp/yoho/)\n\nこれらのサイトでは詳細な天気予報が提供されていますので、ぜひご活用ください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 18, "outputTokens": 195, "totalTokens": 213, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T10:38:13.070000+00:00 2026/12/04/[$LATEST]a9ed7664792140c3852c3eb8bd7b8a54 REPORT RequestId: bebcf3ce-9016-4a16-9ac2-b7d135f7f472    Duration: 3351.02 ms    Billed Duration: 3680 ms      Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 328.95 ms

```

- 気づき・疑問：
  TerraformのPlanファイルがバイナリで生成されている理由が直感的にはわからなかったです。テキストで記載してあるほうが、人間のさじ加減で書き換えられる利便性が
  あるものの、意図しない書き換えの危険性と隣り合わせなので、バイナリとすることで、Terraformなりの安全性担保しているのかな？と解釈しました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

```text

変更したところ：terraform.tfvarsで呼び出す Bedrock のモデルをus.amazon.nova-lite-v1:0からus.amazon.nova-micro-v1:0に変更
理由：返答される文章やコストにどういう変更が起きるのか確認してみたかったから

Terraform used the selected providers to generate the following execution
plan. Resource actions are indicated with the following symbols:
  ~ update in-place

Terraform will perform the following actions:

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"

2026-12-04T10:57:30.775000+00:00 2026/12/04/[$LATEST]2536b06cb6104e5b897605db9006f06a Using model: us.amazon.nova-micro-v1:0
2026-12-04T10:57:31.633000+00:00 2026/12/04/[$LATEST]2536b06cb6104e5b897605db9006f06a Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私は特定の日付の天気予報を提供する能力は持っていません。天気予報については、信頼できる天気予報ウェブサイト、天気予報アプリ、または地域の気象庁に直接問い合わせることをお勧めします。日本 Meteorogical Agency（気象庁）のウェブサイトは、最新の天気情報と予報を提供しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 17, "outputTokens": 88, "totalTokens": 105, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T10:57:31.636000+00:00 2026/12/04/[$LATEST]2536b06cb6104e5b897605db9006f06a REPORT RequestId: 9e5c140e-0aba-4ba8-9785-9aca5d451dbc    Duration: 2632.92 ms    Billed Duration: 2977 ms      Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 343.12 ms

戻したところ：terraform.tfvarsで呼び出す Bedrock のモデルをus.amazon.nova-micro-v1:0からus.amazon.nova-lite-v1:0に再変更
戻した結果のPlan：
Terraform used the selected providers to generate the following execution
plan. Resource actions are indicated with the following symbols:
  ~ update in-place

Terraform will perform the following actions:

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"

2026-12-04T11:07:58.823000+00:00 2026/12/04/[$LATEST]2b45d074cfb74d91b2ebae05dd734f75 Using model: us.amazon.nova-lite-v1:0
2026-12-04T11:08:00.273000+00:00 2026/12/04/[$LATEST]2b45d074cfb74d91b2ebae05dd734f75 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私は最新の天気情報にアクセスする能力がありません。天気予報は、天気予報ウェブサイト、モバイルアプリ、または地域のラジオやテレビのニュースチャンネルで確認できます。\n\n東京の天気予報をチェックするのに役立ついくつかのウェブサイトやアプリには以下のようなものがあります：\n\n- ウェザーニュース (Weathernews)\n- Yahoo!天気\n- 気象庁のウェブサイト\n- Googleなどの主要な検索エンジンで「東京 天気」と検索する。\n\nこれらのリソースを使用すると、明日の東京の天気と予想最低気温を確認できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 17, "outputTokens": 138, "totalTokens": 155, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T11:08:00.284000+00:00 2026/12/04/[$LATEST]2b45d074cfb74d91b2ebae05dd734f75 REPORT RequestId: 1cae4f93-8c03-46cf-9a71-bbd3571a0ab0    Duration: 3026.04 ms    Billed Duration: 3304 ms      Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 277.63 ms

```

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

- 片付けの状況：
    済
- `terraform destroy` の最後の行：
    Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
    削除するには、バケット名を入力してください: simplechat-tfstate-(account_id_xxx)-us-east-1
