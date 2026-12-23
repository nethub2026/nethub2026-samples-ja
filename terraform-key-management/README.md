# Terraformキー管理シリーズ サンプルコード

YouTubeシリーズ「Terraformキー管理」第1回〜第4回で使用したサンプルコードです。
Terraformでインフラを構築するときに、APIキー、DBパスワード、サービスアカウントキーなどの
シークレットを、コードやstate、CIパイプラインでどう安全に扱うかを回ごとに整理しています。

実際のキー・パスワード・プロジェクトIDは含まれていません。
`my-project-id`、`my-tfstate-bucket`、`123456789012` などのプレースホルダーを
ご自身の環境の値に置き換えて使ってください。

## 動画

- [第1回 | なぜstateが一番危ないのか](https://youtu.be/SKJgsvsGhn0)
  - `sensitive = true` で隠しても、stateファイルには値が平文で残る理由
  - planファイル、tfvars、Git履歴にシークレットが残る経路
  - リモートバックエンドの暗号化・ロック・権限・バージョン管理
- [第2回 | GCP認証、JSONキーなしで](https://youtu.be/kxUDUAcN2Ek)
  - サービスアカウントのJSONキーを作らない認証方式
  - ローカルADC、サービスアカウントのimpersonation
  - GitHub ActionsのOIDC + Workload Identity Federation
  - Secret ManagerとCloud KMSの役割の違い
- [第3回 | GitHubでplan/apply権限を分ける](https://youtu.be/WZfd6BhpjDY)
  - GitHub Actions Secretsの長期キーとOIDC短期トークンの比較
  - PRではplan、mainへのマージと承認後のみapply
  - Environments承認、ブランチ保護、CODEOWNERS
  - GCS・S3・Azure Blobのstateバックエンド比較
- [第4回 | AWS・Azure比較と実践運用](https://youtu.be/AdcQUEoMsZA)
  - AWS IAMロール/OIDC、Secrets Manager、KMS
  - AzureマネージドID、Key Vault、フェデレーション資格情報
  - キーのローテーション・期限・監査ログと、漏えい時の対応手順
  - Vault、SOPSなどの外部シークレット管理ツール

## 構成

- `ep1-state/` — sensitive変数とリモートバックエンド（GCS）の例、`.gitignore`
- `ep2-gcp/` — Workload Identity Federation + google provider（JSONキーなし）
- `ep3-github-ops/` — PR plan / main applyを分けたGitHub Actionsワークフロー、CODEOWNERS、バックエンド比較例
- `ep4-aws-azure/` — AWS OIDCロール、AzureマネージドID / Key Vaultの例

## 原則

1. キーをコード・tfvars・Gitに入れない。
2. stateはシークレット保管庫のように扱う（暗号化・ロック・権限・バージョン管理）。
3. 長期キーの代わりにOIDC短期トークンとimpersonationを使う。
4. plan権限とapply権限を分ける。
5. planファイルにも機密情報が含まれ得るため、アーティファクトに上げない。
