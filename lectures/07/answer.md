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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1WON0U8KOORFH
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T14:47:05.965000+00:00 2026/12/06/[$LATEST]662bd851522544a0a97d098c6f27ab0b Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:47:07.034000+00:00 2026/12/06/[$LATEST]662bd851522544a0a97d098c6f27ab0b Bedrock response: {"output": {"message": {"content": [{"text": "昔、ある村に年頃の息子がいない老夫婦がいました。突然、村に大きな桃が流れ着き、中から幼い少年が現れました。少年は自分が「桃太郎」だと名乗り、老夫婦に育てられ、後に鬼ヶ島に乗り込み、鬼たちを退治して宝を持ち帰りました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 87, "totalTokens": 98, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:47:07.045000+00:00 2026/12/06/[$LATEST]662bd851522544a0a97d098c6f27ab0b REPORT RequestId: e363e4ea-c6e8-4476-a652-d03ecccf9ffa	Duration: 2922.03 ms	Billed Duration: 3276 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 353.08 ms
```

- 気づき・疑問：画面は200でも未認証のPOSTは401だった。画面を開けることと質問できることを別々に検証した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎・実装・発展1
- やったこと：ログイン後に「桃太郎の話を3行で教えて」と質問し、画面とログの回答が一致することを確認した。
- 基礎の記録
  - 12月6日23時47分（日本時間）、Nova Lite が入力11・出力87トークンで正常終了した。Lambda の実行は2,922.03 ms、初期化は353.08 msだった。
  - CloudFront が非公開の S3 から画面を配信する。画面は一般公開だが自己登録はできない。API Gateway が管理者登録済みの利用者の Cognito トークンを検証し、Lambda が Bedrock を呼び、CloudWatch Logs に記録する。Terraform の state は別の S3 バケットに保存する。
  - 100人×毎日10問×月20日と仮定した。[AWS料金表](https://aws.amazon.com/bedrock/pricing/)の米国東部の通常推論単価（100万トークン当たり米ドル）を使うと、月2万問×（11×0.06＋87×0.24）÷100万＝月0.4308米ドル。無料枠適用前の推論費のみで、配信・実行・保存等は別途かかる。
- AI ツールを使った箇所と、自分で確かめた範囲：本人がログインし、質問、回答確認、ログ取得を行った。Codex がデプロイ、未認証試験、集計、実装課題のモデル変更・比較・復元と記録を担当した。
- 気づき・疑問：今回の費用の約97%は出力分だった。1件を基にした試算なので、履歴が長い会話では入力費も測り直したい。

### 実装 の記録

- 変更したところと理由：短い日本語の要約で、より単価の低い Nova Micro でも話の要点を伝えられるか調べた。Terraform の plan で `-var=model_id=us.amazon.nova-micro-v1:0` を指定し、モデルだけを変更した。設定ファイルは Lite のままにした。
- plan の差分。既存の Lambda 1件をそのまま更新し、保存した計画を適用した。

~~~text
# aws_lambda_function.chat will be updated in-place
~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
Plan: 0 to add, 1 to change, 0 to destroy.
~~~

- 変更の前後の結果：「桃太郎の話を3行で教えて」と履歴なしで質問した。Lite は画面から、Micro は同じ Lambda を直接呼び出した。Lite は老夫婦と宝の持ち帰りに触れ、Micro は犬・猿・キジとの協力を描いた。どちらも鬼退治と帰還を伝えたが、明示的な3行の改行はなかった。

| モデル | 入力 | 出力 | Lambda 実行時間 | 終了理由 |
|---|---:|---:|---:|---|
| Nova Lite | 11 | 87 | 2922.03 ms | end_turn |
| Nova Micro | 11 | 84 | 2875.12 ms | end_turn |

両方とも初期化が発生した。各1回なので速度の優劣は判断できない。今回の長さで月2万回なら、Micro は 20,000 × (11 × 0.035 + 84 × 0.14) ÷ 1,000,000 = 0.2429 米ドルとなる。

- 戻し方と結果：変数の上書きを外して再計画し、Micro から Lite への更新1件だけであることを確認して適用した。復元後のログは `Using model: us.amazon.nova-lite-v1:0`、再計画は `No changes` だった。

### 発展1 の記録

- Gemini API の gemini-3.5-flash-lite を使用した。Codespaces から先に「桃太郎の話を3行で教えて」を送り、入力8、出力79トークンの応答を確認した。
- HTTPS の generateContent に x-goog-api-key ヘッダーを付け、contents の各要素に role と parts を渡した。アプリの assistant は送信時に model に変換した。回答は candidates のテキスト部分、使用量は usageMetadata から取得した。
- API キーは CLI の標準入力で Secrets Manager に登録した。Terraform では ARN だけを参照し、Lambda ロールに対象1件の GetSecretValue を許可した。Lambda は取得したキーを実行環境内でキャッシュした。
- plan で IAM ポリシー1件の追加と Lambda 1件の更新を確認し、適用した。Lambda を直接呼び出し、同じ質問で HTTP 200 と本文を確認した。入力9、出力82トークンだった。今回の Gemini 呼び出しでは失敗を観測しなかった。HTTP エラー時は応答本文やキーをログに出さず、ステータス番号だけを残すようにした。
- 元のコードと設定に戻し、IAM ポリシー1件の削除と Lambda 1件の更新を適用した。再計画は No changes。復元後は Using model: us.amazon.nova-lite-v1:0 と HTTP 200 を確認した。
- Secrets Manager のシークレットは Terraform の管理外なので、講座の片付け時に削除する。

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
