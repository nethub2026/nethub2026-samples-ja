# Even Realities G2 アプリ開発シリーズ第1回 — 何が作れるか

Even Realities G2スマートグラスでどんなアプリが作れて、何に使えるかをまとめたシリーズ第1回のサンプルです。

## 動画
- 日本語版: https://youtu.be/RXWfyKpHPUw
- シリーズ: 第1回 概要 → 第2回 Even Hub SDK実習 → 第3回 RSSニュースアプリ → 第4回 AI連携

## 核心構造
- アプリは眼鏡ではなくスマホのWebViewで実行され、Even Hub SDKがブリッジになります。
- 眼鏡画面はテキスト/リスト/画像コンテナを576x288の緑モノクロキャンバスに絶対座標で配置します。
- 開発フロー: シミュレーター → QRコードで眼鏡プレビュー → .ehpkパッケージング → Even Hub提出

## ファイル
- `hello-even.ts` — ブリッジ接続と最初の画面表示の概念コード (SDKバージョン別の詳細APIは公式ドキュメント確認)

## 第2回 — Even Hub SDK Hello World、シミュレーター起動まで

眼鏡なしでPC上にシミュレーターを起動し、576x288の緑画面に文字を表示して、クリックのたびに数字が増えるカウンターアプリを完成させる実習です。

- 第2回動画: https://youtu.be/mDKZ3toko90
- サンプルコード: [ep2-hello-world](./ep2-hello-world) — 実行方法、学べること、よくあるエラー4つ、注意点は同フォルダのREADMEに詳しくまとめました。
- 核心: グローバルツールとSDKの使い分け、waitForEvenAppBridgeのawait、isEventCapture: 1、タップはsysEvent、ダブルタップ終了確認ダイアログ（モード1）必須。
