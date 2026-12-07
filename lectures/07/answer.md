# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
aws_lambda_function.chat will be created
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E1UG4GUHYMZJ7E"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T06:40:06.014000+00:00 2026/12/07/[$LATEST]40542c1f19d34ae788df6c407573ae0c Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:40:08.463000+00:00 2026/12/07/[$LATEST]40542c1f19d34ae788df6c407573ae0c Bedrock response: {"output": {"message": {"content": [{"text": "松尾研さんのクラウドコンピューティングの講座を受けているとのことです。これは素晴らしい学習機会です。松尾研さんはクラウドコンピューティング分野で豊富な経験と専門知識を持っており、多くの人々に影響を与えています。\n\nクラウドコンピューティングは、インターネットを通じてオンデマンドで計算リソースを提供する技術であり、現代のITインフラストラクチャにおいて非常に重要です。クラウドコンピューティングを学ぶことで、技術スキルを向上させるだけでなく、これらの技術を実践的に理解し、実際の問題解決に役立てることができます。\n\nもし、クラウドコンピューティングに関する具体的な質問がある場合、または学習リソースの推奨が必要な場合は、いつでも私にお伝えください。以下に、クラウドコンピューティングを学ぶためのいくつかのリソースを日本語で紹介します。\n\n1. **書籍**: クラウドコンピューティングの基礎から高度なトピックまでカバーする優れた書籍があります。例えば、「クラウドコンピューティング：概念、インフラストラクチャ、サービス」（『クラウドコンピューティング: 概念、技術、アーキテクチャ』）や「クラウドコンピューティングの原理と応用」などの本がおすすめです。\n\n2. **オンラインコース**: Coursera、edX、Udacityなどのオンライン学習プラットフォームでは、有名大学や機関によるクラウドコンピューティングのコースが提供されています。\n\n3.**実践機会**: クラウドコンピューティングのプロジェクトや実験に参加することで、学習効果を大幅に高めることができます。クラウドサービスプロバイダー（Amazon Web Services、Microsoft Azure、Google Cloud Platformなど）で無料アカウントを作成し、簡単な操作や実験を試してみることをおすすめします。\n\n4. **コミュニティとフォーラム**: クラウドコンピューティングに関連するコミュニティやフォーラム（例えば、Stack Overflow、Redditのr/cloudcomputingなど）に参加することで、質問の解決や情報の入手ができます。\n\nこれらのリソースを利用して、松尾研さんの講座での学びをさらに深めてください。もし、他に何か知りたいことがあれば、遠慮なく私にお尋ねください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 950, "outputTokens": 508, "totalTokens": 1458, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:40:08.465000+00:00 2026/12/07/[$LATEST]40542c1f19d34ae788df6c407573ae0c REPORT RequestId: 50a31aa3-cba6-4917-a667-3914b5f91c8b     Duration: 2451.20 ms     Billed Duration: 2452 ms        Memory Size: 128 MB     Max Memory Used:90 MB
```

- 気づき・疑問：クラウドの仕組みを学んだがまだ複雑に感じる。これは全て覚えるべきなのか、それとも毎回、毎回試行錯誤するのか気になった。

## 宿題

- どこまで進んだか：実装と発展2
- やったこと：実装とA/Bテストがどのように行われるか試してみたかったので発展２を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：  
動作：chatgptのようなLLMのチャット機能と同様にチャットの動作を確認した。  
公開範囲：承認してされていないチャネルからはログインや質問ができない設定。  
構成：CloudFrontはReactの画面を配信し、Cognitoはログインを担当。API Gatewayはトークンを検証してからLambdaに質問を渡し、LambdaがBedrockの回答をブラウザへ返す。TerraformはこれらのAWSリソースを作成・管理し、その管理情報は別のS3バケットに保存する。  
月額試算：**月間利用者100人 × 1日10問 × 20日 = 月20,000問**と仮定。Nova Liteの単価は入力1,000トークンあたり **$0.00006**、出力1,000トークンあたり **$0.00024** です。今回自分が1つ質問した時の実測の入力950・出力508を毎回使うと、月 $3.58
- AI ツールを使った箇所と、自分で確かめた範囲：動作と公開範囲は、授業の演習資料をもとに自分で確かめた。構成はAIにまとめてもらった。月額試算は自分がした質問のトークン数をもとに計算した。
- 気づき・疑問：月額試算したら意外と安くて驚いた。自分の計算が間違っているのではとも思う。

### 実装 の記録

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

- 2-1 判断の基準（Green を出す前に決めたもの）：まず Green の応答を少なくとも3件取り、アプリのエラーがないか、回答が質問に沿っているかを確かめる。3件に届かなければ呼び出しを追加する。
- 2-1 Green の変更：同じ `index.py` を使い、`MODEL_ID` だけを Nova Lite（`us.amazon.nova-lite-v1:0`）から Nova Micro（`us.amazon.nova-micro-v1:0`）に変更した。`publish = true` で旧設定をバージョン `1`（Blue）、新設定をバージョン `2`（Green）として固定した。API Gateway は Lambda の `live` エイリアスを呼び、`stable_version = "1"`、`canary_weight = 0.1` で Blue に約90%、Green に約10%を流す。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.` 置き換えは API Gateway のデプロイと Lambda の呼び出し許可。
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.` Lambda のモデル設定と `live` の振り分けを更新。
  - 全体切り替え・切り戻し：未実施。
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：`live` に「2 + 2」のテスト質問を30回送り、`ExecutedVersion` で数えた。Blue（`1`）は26回、Green（`2`）は4回で、どちらもエラーは0件。モデルの違いは AWS CLI で各バージョンの `MODEL_ID` を取得して確認した。今回は短い質問1種類での確認で、回答品質や CloudWatch ログを使った実行時間の比較は未実施。
- 2-1 切り替えたか、切り戻したか、その理由：全体切り替え・切り戻しは未実施。Green に実際にリクエストが流れて応答するところまで確認し、90% / 10% の状態で止めた。
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 37 destroyed`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-**********-us-east-1 を削除しました。
