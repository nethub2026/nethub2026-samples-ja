# WPF + Javaアプリ GCPクラウド移行シリーズ サンプル

Client WPF/C# (.NET Framework 4.8)、Server JavaアプリをGoogle Cloudへ移行する4回シリーズのチェックリストとサンプルコードです。

## 動画構成
- 第1回 現行分析/移行戦略: インベントリ、依存関係、DB、通信方式、ライセンス、コスト、6R、PoC
- 第2回 アーキテクチャ設計: Cloud Run/GKE/Compute Engine、Cloud SQL/AlloyDB、VPC、認証、リージョン/DR
- 第3回 移行実行: コンテナ化、CI/CD、Terraform、データ移行、WPF接続/配布、カットオーバー
- 第4回 運用/セキュリティ/注意事項: 監視、バックアップ、セキュリティ、コスト最適化、ロールバック、チェックリスト

## 本編動画（日本語）
- 第1回: https://youtu.be/YtZnQM0kDjk
- 第2回: https://youtu.be/GpUPjebrAHg
- 第3回: https://youtu.be/bQfSiwisQDw
- 第4回: https://youtu.be/JUJ1zIzy4YU
- チャンネル: https://www.youtube.com/@nethub2026

## フォルダ
- checklists/ : 回別チェックリスト
- java-server/ : Dockerfile、cloudbuild.yaml例
- wpf-client/ : HttpClient + Bearerトークン接続例（C#）
- terraform/ : Cloud Run + Cloud SQL基本構成例

## 注意
サンプルは教育用です。実際の移行時はライセンス、ネットワーク、セキュリティポリシー、データ居住地要件を先に確認してください。秘密値はSecret Managerへ分離し、コードに入れないでください。
