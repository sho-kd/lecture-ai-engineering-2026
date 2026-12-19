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

- STEP 4 の apply の最後の行：（apply は完了したが、最後の行は記録なし）
- STEP 4 の `cloudfront_distribution_id`：`E1XKD6P5YBKMF9`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-19T05:11:11.152000+00:00 2026/12/19/[$LATEST]5cf1c45e78094456acfa9d36365316d2 Using model: us.amazon.nova-lite-v1:0
2026-12-19T05:11:14.662000+00:00 2026/12/19/[$LATEST]5cf1c45e78094456acfa9d36365316d2 Bedrock response: {"output":{"message":{"content":[{"text":"機械学習（きかいがくしゅう、英: Machine Learning, ML）とは、コンピューターがデータから学習し、経験に基づいて改善する能力を指す技術です。以下に主な概念をいくつか説明します：\n\n1. **データの学習**：\n   - 機械学習システムは、大量のデータからパターンや関係を学習します。このデータは、画像、音声、テキスト、センサーデータなど、様々な形式があります。\n\n2. **モデルの構築**：\n   - 学習過程で、コンピューターはモデルを構築します。モデルとは、データを入力として特定のタスク（例：分類、予測、分割）を行うための数学的または統計的アルゴリズムです。\n\n3. **モデルの評価と改善**：\n   - モデルは、未知のデータに対して正確に予測できるかを評価します。評価の結果に基づいて、モデルは調整や改善が行われます。\n\n4. **主要なタイプ**：\n   - **監督学習**：ラベル付きデータを使用してモデルを訓練します。例えば、画像認識や言語翻訳など。\n   - **非監督学習**：ラベルなしのデータからパターンを見つけます。例えば、顧客セグメンテーションやクラスタリングなど。\n   - **強化学習**：エージェントが環境と相互作用し、報酬を通じて最適な行動を学習します。例えば、ゲームAIやロボット制御などです。\n\n5. **応用分野**：\n   - 機械学習は、様々な分野で応用されています。例えば、医療（診断や予測）、金融（株価予測や詐欺検出）、エンターテイメント（レコメンダシステム）、自動運転などです。\n\n機械学習は、データ駆動型の決定や自動化を可能にし、様々な産業やサービスを変革しています。"}],"role":"assistant"}},"stopReason":"end_turn","usage":{"inputTokens":8,"outputTokens":454,"totalTokens":462,"cacheReadInputTokenCount":0,"cacheWriteInputTokenCount":0}}
2026-12-19T05:11:14.673000+00:00 2026/12/19/[$LATEST]5cf1c45e78094456acfa9d36365316d2 REPORT RequestId: dc6d7dfc-ff30-4cbc-82e0-9423decb332b  Duration: 5397.12 ms    Billed Duration: 5818 ms       Memory Size: 128 MB     Max Memory Used: 91 MB  Init Duration: 420.84 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：初回デプロイ後、認証ありの質問応答と、ログイン前の API の応答を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：`us.amazon.nova-lite-v1:0` で回答。1 回の利用量は入力 8・出力 454 トークン、Lambda の実行時間は 5,397.12 ms（課金対象 5,818 ms）。
  - 公開範囲：画面は CloudFront から配信されるが、ログインできるのは `allowed_emails` に登録した利用者のみ。サインアップ機能はなく、認証なしの API 呼び出しは `HTTP/2 401`。画面 URL は公開しない。
  - 構成：画面配信 CloudFront、画面ファイル S3、認証 Cognito、API Gateway、処理 Lambda、回答生成 Bedrock、ログ CloudWatch Logs。Terraform state は別の S3 バケットに保存。
  - 月額試算：100人×1日30回×30日＝月90,000回と仮定。1回あたり入力8・出力454トークン、Amazon Nova Lite の単価を入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークンとして計算。入力 90,000×8÷1,000,000×$0.06＝$0.0432、出力 90,000×454÷1,000,000×$0.24＝$9.8064、合計約 $9.85/月（推論のみ。会話履歴や Lambda 等の料金は含まない）。単価は [Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/) を参照。
- AI ツールを使った箇所と、自分で確かめた範囲：AI に手順と記録の整理を相談。API の `HTTP/2 401` と Lambda のモデル・usage・実行時間は自分でコマンドを実行して確認した。
- 気づき・疑問：認証なしの API 呼び出しは Lambda のログに到達せず 401 となり、認証ありの呼び出しでは Nova Lite の回答が記録された。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット を削除しました。
