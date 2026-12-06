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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：`ERBBESESRA1O`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T03:07:40.156000+00:00 2026/12/06/[$LATEST]276b898b92fc4fb68230e844708e31d1 Using model: us.amazon.nova-lite-v1:0
2026-12-06T03:07:41.969000+00:00 2026/12/06/[$LATEST]276b898b92fc4fb68230e844708e31d1 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::801829805030:role/simplechat-shared-bedrock
2026-12-06T03:07:43.528000+00:00 2026/12/06/[$LATEST]276b898b92fc4fb68230e844708e31d1 Bedrock response: {"output": {"message": {"content": [{"text": "おはようございます！今日も素晴らしい一日になりますように。何か特別なことを予定していますか、それとも今日はリラックスした一日にしましょうか？何かお手伝いできることがあれば教えてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 48, "totalTokens": 52, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T03:07:43.537000+00:00 2026/12/06/[$LATEST]276b898b92fc4fb68230e844708e31d1 REPORT RequestId: eabb023a-49bc-4cbd-ad72-d6fd83bde5c1    Duration: 5287.71 ms    Billed Duration: 5664 ms Memory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 376.00 ms
2026-12-06T03:13:52.998000+00:00 2026/12/06/[$LATEST]713a2267809346a9af315b67d7f8b512 Using model: us.amazon.nova-lite-v1:0
2026-12-06T03:13:54.791000+00:00 2026/12/06/[$LATEST]713a2267809346a9af315b67d7f8b512 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::801829805030:role/simplechat-shared-bedrock
2026-12-06T03:13:56.280000+00:00 2026/12/06/[$LATEST]713a2267809346a9af315b67d7f8b512 Bedrock response: {"output": {"message": {"content": [{"text": "なんだか、というときは何か気分が乗らないときや、ちょっと困惑しているときでしょうか。具体的に何が気になるのか、話してみるとスッキリすることがありますよ。また、お手伝いできることがあればぜひ教えてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 59, "outputTokens": 57, "totalTokens": 116, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T03:13:56.297000+00:00 2026/12/06/[$LATEST]713a2267809346a9af315b67d7f8b512 REPORT RequestId: 32be298f-e110-4536-922b-994011c91a36    Duration: 5146.23 ms    Billed Duration: 5500 ms Memory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 353.24 ms
```

- 気づき・疑問：インフラをコードで管理できる Terraform の利便性を感じた。コード管理になることで、設計ドキュメントよりもブレが少なく、差分管理がしやすいメリットがある。また、デプロイ先のクラウドと .tf ファイルの差分から自動でプランが作れるのはとても便利。コーディングエージェントを扱える昨今、より Terraform のような IaC が強力になっていると思った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
1. 
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作（STEP 5 の Lambda のログで確かめたこと）：

    | 回 | 時刻（UTC） | 使ったモデル | トークン数（入力・出力） | 実行時間 |
    |---|---|---|---|---|
    | 1 | 2026-12-06 03:07:40 | `us.amazon.nova-lite-v1:0`（共有の Bedrock に切り替え） | 4・48 | 5287.71 ms（うち起動 376.00 ms） |
    | 2 | 2026-12-06 03:13:52 | 同上 | 59・57 | 5146.23 ms（うち起動 353.24 ms） |

  - 公開範囲：

    | 対象 | 誰が使えるか | 根拠 |
    |---|---|---|
    | 画面の URL（CloudFront） | URL を知っていれば誰でも開ける。ただし、出るのはログインの画面だけ | シークレットウィンドウで確認（Sign in だけで、Create Account は無い） |
    | 画面のファイルの置き場（S3） | 直接は誰も読めない。このアプリの CloudFront からだけ読める | plan の `public_access_block`（一般公開をすべて禁止）と、バケットのポリシー（このアプリの CloudFront からの読み込みだけを許可） |
    | API（`POST /chat`） | Cognito でログインした人だけ | `curl` にトークンを付けずに呼ぶと 401。Lambda も呼ばれない |
    | サインアップ | 誰もできない。ログインできるのは `allowed_emails` に書いたアドレス（今は自分 1 人）だけ | plan の `allow_admin_create_user_only = true` |

    ログインしないとできないこと：質問を送って回答を得ること（Lambda と Bedrock の呼び出し）。料金がかかる処理は、すべてログインの後ろにある。
  - 構成（`terraform state list` の 36 個のうち、各役割の本体になるリソース）：

    | 役割 | AWS のサービス | 本体のリソース |
    |---|---|---|
    | 画面の配信 | CloudFront | `aws_cloudfront_distribution.website` |
    | 画面ファイルの保存 | S3 | `aws_s3_bucket.website` |
    | 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot` |
    | API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot` |
    | アプリの処理 | Lambda | `aws_lambda_function.chat` |
    | 回答の生成 | Bedrock | 作るリソースは無く、Lambda に呼び出しの権限（`aws_iam_role_policy.chat_lambda_bedrock`）を付けるだけ |
    | ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

    残りの 29 個は、本体の設定や部品（API Gateway の部品 16 個、S3 の設定と画面のファイル 7 個など）と、本体どうしをつなぐ許可です。`data.` で始まる 8 行は、作ったものではなく読んだ情報なので数えていません。
  - 月額試算（推論だけ。無料利用枠を引く前の金額）：

    | 項目 | 値 | 根拠 |
    |---|---|---|
    | 1 か月の質問数 | 7,200,000 回 | 利用者 10,000 人 × 1 日 24 回 × 30 日 |
    | 1 回あたりのトークン数 | 入力 31.5・出力 52.5 | STEP 5 のログの `usage` 2 回分の平均（1 回目：入力 4・出力 48、2 回目：入力 59・出力 57） |
    | 単価（`us.amazon.nova-lite-v1:0`、us-east-1、オンデマンド） | 100 万トークンあたり 入力 0.06 USD・出力 0.24 USD | AWS の Price List API（`aws pricing get-products`）の Nova Lite の On-demand Inference |
    | 推論の月額 | 約 104 USD | 7,200,000 ×（31.5 × 0.06 ＋ 52.5 × 0.24）÷ 1,000,000 ＝ 13.61 ＋ 90.72 ＝ 104.33 USD |

    前提と注意：
    - 会話を続けると、それまでの会話も入力に含まれる。会話が長くなるほど、1 回あたりの入力のトークン数は増える。
    - 料金ページの Amazon Nova 2 Lite（入力 0.30 USD・出力 2.50 USD）は、今回使った Nova Lite とは別のモデル。同じ条件で計算すると約 1,013 USD で、約 10 倍になる。
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲： 構成のまとめはAIに任せ、ログの目視確認を行なった
- 気づき・疑問：今回はすでに環境が用意されている状態で手順どおりに実行したが、スクラッチで Terraform のコード実装からデプロイまでの手順が知りたい。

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
