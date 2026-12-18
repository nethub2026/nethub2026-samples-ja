# GitHub Actionsセキュリティ総まとめ

YouTubeチャンネル「開発労働者 (@nethub2026)」動画のサンプルコードです。
韓国語版・日本語版動画のリンクはアップロード後に追加されます。

GitHub Actionsの最新動向とあわせて、Secretキー管理をセキュリティの観点で整理します。
核心の質問は三つです。Secretは良くないのか。なぜ良くないのか。
GitHub Appを使うべきか、使うならどう使うのか。

### 動画で扱う内容

- **Actionsの基本と動向**: ワークフロー（イベント+ジョブ+ステップ）、再利用ワークフローによる
  共通パイプライン標準化、マトリックス並列テスト、キャッシュ活用とキャッシュ汚染への注意
- **権限最小化が出発点**: `permissions: contents: read`で読み取り専用から始め、
  必要なジョブにだけ書き込み権限を追加。`concurrency`、`timeout-minutes`の基本
- **Secretの種類**: リポジトリSecret、環境Secret（承認ルール連携）、組織Secret（範囲指定）、
  機密でない値は`vars`に分離
- **Secretが危険な本当の理由**: 長期認証情報なので漏れたら失効まで有効、
  コピーが多くローテーションが困難、権限過剰だと被害拡大、使用主体の追跡が難しい
- **ログマスキングの限界**: 正確な文字列一致だけが隠され、エンコード・分割・圧縮で回避可能。
  Secretは必要なステップにだけ`env`で渡す
- **fork PRと`pull_request_target`の罠**: ベースリポジトリ権限で実行されるイベントで
  PRコードをチェックアウトして実行するとSecret窃取可能（pwn request）。コード実行は`pull_request`で
- **サードパーティアクションのサプライチェーンリスク**: タグは移動可能なため
  フルコミットSHAで固定+バージョンコメント、DependabotでSHA更新を自動化
- **OIDC**: `id-token: write`でJWTを発行し、クラウド短期認証情報に交換。
  長期クラウドキーをSecretに保存する必要がなくなる。クラウド側の信頼条件（sub）を
  リポジトリ・ブランチ・環境で必ず絞ること
- **GitHub App**: 人ではなくアプリのID、インストールトークンは1時間で失効（ジョブ終了時に失効可能）、
  トークン単位でリポジトリ範囲・権限を縮小可能、他リポジトリへのアクセスとワークフロー再トリガーが可能。
  ただしアプリ秘密鍵自体は長期認証情報なので、組織Secretで一か所管理し定期的に交換が必要
- **GitHub Appの使い方**: Settings > Developer settings > GitHub Appsで作成 →
  必要な権限だけ付与（例: Contents、Pull requests）→ 対象リポジトリにだけインストール →
  秘密鍵を発行してSecret保管 → `actions/create-github-app-token`でトークン発行
- **トークン比較と優先順位**: GITHUB_TOKEN（同一リポジトリ、ジョブ終了で失効）が先、
  クラウドはOIDC、リポジトリ間自動化はGitHub App、PAT（個人所有・長期）は最後の手段。
  PATをどうしても使うならfine-grainedで範囲縮小+短い有効期限
- **環境保護ルール**: `environment: production`+必須承認者+デプロイブランチ制限で
  デプロイをロック、ビルドジョブとデプロイジョブを分離
- **移行の順序**: ① permissions読み取り専用 ② クラウドキーをOIDCに交換
  ③ PAT自動化をGitHub Appに交換 ④ アクションSHA固定・環境承認・Secretローテーション定期化

結論: Secretを全部なくすのが目標ではなく、長生きして広い認証情報を、
短くて狭いトークンに変えることが目標です。

### サンプルファイル

| ファイル | 内容 |
|---|---|
| `workflows/01-ci-minimal-permissions.yml` | 読み取り専用権限、同時実行制御、タイムアウト、SHA固定チェックアウト |
| `workflows/02-oidc-aws-deploy.yml` | OIDCによるAWSデプロイ+production環境承認 |
| `workflows/03-github-app-token.yml` | create-github-app-tokenで範囲縮小トークン発行、他リポジトリのチェックアウト |
| `workflows/04-bad-examples.yml` | 悪い例集（説明用、実行禁止）: pull_request_target+forkコード、write-all、タグ参照、Secret出力 |
| `workflows/05-reusable-workflow.yml` | 再利用ワークフローの呼び出し例 |
| `dependabot.yml` | github-actionsアクション更新PRの自動生成設定 |

### 参考資料

- GitHub Docs, OIDC in cloud providers:
  https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-cloud-providers
- GitHub Docs, Generating an installation access token for a GitHub App:
  https://docs.github.com/en/enterprise-cloud@latest/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app
