# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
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

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E286D2J2VLJARK`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T04:17:34.323000+00:00 2026/12/07/[$LATEST]15c2017cceda4525a280d437d7e49b5a Using model: us.amazon.nova-lite-v1:0
2026-12-07T04:17:35.209000+00:00 2026/12/07/[$LATEST]15c2017cceda4525a280d437d7e49b5a Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがありましたら、どうぞお気軽にお話しください。元気に過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 40, "totalTokens": 42, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T04:17:35.224000+00:00 2026/12/07/[$LATEST]15c2017cceda4525a280d437d7e49b5a REPORT RequestId: 5947979d-07d6-4cc2-af3d-7847f4040108    Duration: 2700.81 ms    Billed Duration: 3086 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 384.79 ms
```

- 気づき・疑問：
  - `terraform plan` は 36 リソースの作成だけで、変更・削除はなかった。
  - Lambda の設定では、Python 3.14、メモリ 128 MB、タイムアウト 30 秒、`MODEL_ID=us.amazon.nova-lite-v1:0` が確認できた。
  - ログイン前の API は Cognito 認証なしで `401 Unauthorized` を返し、認証なしでは Lambda が呼ばれなかった。
  - 動作確認時刻は 2026-12-07 04:17:34〜04:17:35 UTC で、ログのモデルは Amazon Nova Lite、入力 2 トークン・出力 40 トークンで、課金時間は 3086 msだった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：lec07 ブランチと Codespace の環境を準備し、AWS SSO にログインして実行アカウントと Bedrock モデルを確認した。state 用 S3 バケットを作成し、画面をビルド、Terraform の init・fmt・validate・plan を実行した。36 リソースの作成計画を確認したうえで applyし、公開 URL を取得した。認証前の API を curl で確認し、Lambda の使用モデル・Bedrock 応答・実行時間を CloudWatch Logs で確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：Lambda は 2026-12-07 04:17:34 UTC に `us.amazon.nova-lite-v1:0` を使用し、04:17:35 UTC に応答した。1 回の利用は入力 2 トークン、出力 40 トークン、合計 42 トークンで、課金時間は 3086 ms、最大メモリ使用量は 90 MBだった。
  - 公開範囲：画面は CloudFront の公開 URL から配信されるが、チャット利用には Cognito のログインが必要で、許可したメールアドレスだけが利用者として登録される。画面からはサインアップできず、認証トークンのない API POST は `401 Unauthorized` を返した。
  - 構成：CloudFront が画面配信、S3 が画面ファイルと state を保存、Cognito が利用者認証、API Gateway が `/chat` の入口、Lambda がリクエスト処理、Bedrock が回答生成、CloudWatch Logs が Lambda のログを保存する構成。
  - 月額試算：利用者 100 人が1か月20日で1日10回質問する場合を仮定し、1か月 20,000 回とする。ログの入力 2 トークン・出力 40 トークンと、Nova Lite の 1M トークンあたり入力 $0.06・出力 $0.24 を使うと、推論月額は `20,000 × (2/1,000,000 × $0.06 + 40/1,000,000 × $0.24) = $0.1944/月` となる（約 $0.19/月、無料利用枠適用前）。会話履歴を含む実入力や出力が増える場合はこの金額から増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は別。
- AI ツールを使った箇所と、自分で確かめた範囲：添付された実行ログと `answer.md` の雛形の整理に AI アシスタントを使った。実行値は添付ログの plan 最終行、apply 最終行、CloudFront ID、curl のステータス、Lambda のログと照合した。料金単価と無料利用枠は実行ログには含まれないため、料金ページで別途確認・更新が必要。
- 気づき・疑問：認証前のリクエストは `401` を返して Lambda に到達せず、したがって Lambda のログには認証失敗が記録されない。月額試算は会話履歴が短い単発リクエストでの概算であり、会話を続けた場合の入力トークン増加を考慮する必要がある。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<アカウントID>-us-east-1 を削除しました。
