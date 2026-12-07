# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- AWS 演習：AWS SSO ログイン、Bedrock 疎通、state バケット確認、画面ビルド、Terraform plan/apply と公開先の確認、認証ありのチャット実行、認証なしの拒否、Lambdaログの確認まで実施。既存 state があるためインフラは新規作成ではなく No changes。

- STEP 3 の plan の最後の行：`No changes. Your infrastructure matches the configuration.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
No changes. AWS Lambda の既存リソースのため、新規作成ブロックは plan に表示されなかった。
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 0 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3KWGXYL3L5OGL`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：認証なしは `401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：認証ありの `hello` 呼び出しで、以下のモデル・トークン・実行時間を確認

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: ... "usage": {"inputTokens": 1, "outputTokens": 93, "totalTokens": 94, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}
REPORT Duration: 2725.43 ms Billed Duration: 3052 ms Memory Size: 128 MB Max Memory Used: 90 MB
```

- 気づき・疑問：既存 state では plan が 0 change になり、新規作成時と異なるため、apply は新規リソースではなく既存構成の一致確認になった。認証ありは `200`、認証なしは `401` となり、チャットと認証の制御を確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎まで完了
- やったこと：演習の AWS SSO ログイン、Bedrock 疎通、state バケット確認、frontend ビルド、Terraform plan/apply、認証あり・なしの API 動作確認、Lambda ログ確認まで実施し、リソース構成と月額推論費用を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  - 動作：ログイン後に短い質問を送り、認証ありは `200`、認証なしは `401` を確認した。使用モデルは `us.amazon.nova-lite-v1:0`、1回目は入力 1 トークン・出力 93 トークン・合計 94 トークンだった。`stopReason` は `end_turn`、Lambda は Duration 2725.43 ms、Billed Duration 3052 ms、Memory Size 128 MB、Max Memory Used 90 MBだった。
  - 公開範囲：画面は CloudFront 経由で公開されているが、チャット API は Cognito のトークンを認証しなければ使えず、認証なしは `401` になった。サインアップは無効で、作成時に許可したアドレスだけがログインできる。画面の URL は記録しない。
  - 構成：画面配信は CloudFront、画面ファイル保存は S3、利用者認証は Cognito、チャット API は API Gateway、処理は Lambda、Lambda のロールと Bedrock 呼び出し権限は IAM、実行ログは CloudWatch Logsで構成している。Terraform state は専用 S3 バケットで管理した。
  - 月額試算：利用者 100 人 × 1 日 10 回 × 20 日を仮定し、月 20,000 回とした。AWS Bedrock の Amazon Nova Lite オンデマンド料金は、USリージョンで入力 `$0.06/1Mトークン`、出力 `$0.24/1Mトークン`を用いた。入力は 1 トークン、出力は 93 トークンとして計算すると、推論月額は約 `$0.448`（`20,000 × (1 × $0.06/1M + 93 × $0.24/1M)`）である。会話履歴が増えると入力トークンも増える前提で、これは最初の短い質問の1回分を基準にした概算である。無料利用枠を適用せず、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用料は別途必要。
- AI ツールを使った箇所と、自分で確かめた範囲：Copilot を使って AWS CLI/Terraform コマンドの実行、結果の切り出し、answer.md の記録を支援した。アカウント、Bedrock 疎通、Cognito ユーザー状態、Terraform plan/apply、認証あり・なしのステータス、Lambdaログ、リソース一覧は AWS CLI・Terraform・curl・画面の出力で確認した。
- 気づき・疑問：既存 state があるため plan/apply は 0 変更だったが、認証制御と公開範囲は実際のレスポンスで確認できた。月額試算は会話履歴や料金変更の影響を受けるため、実利用ではログのトークン数と AWS の料金表で再計算する必要がある。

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
