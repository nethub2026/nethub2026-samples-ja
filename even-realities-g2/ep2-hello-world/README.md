# Even Realities G2アプリ開発 第2回 サンプルコード — Even Hub SDK Hello World

スマートグラス アプリ開発シリーズ第2回の実習コードです。眼鏡なしでPC上にシミュレーターを起動し、576×288の緑画面に文字を表示して、クリックのたびに数字が増えるカウンターアプリを完成させます。

- 第1回動画: https://youtu.be/RXWfyKpHPUw
- 第2回動画: https://youtu.be/7PRe6h6Juak
- 公式ドキュメント: https://hub.evenrealities.com/docs/get-started/quickstart/first-app

## このサンプルで学べること

- グローバルツール（evenhub-cli、evenhub-simulator）とプロジェクト依存（@evenrealities/even_hub_sdk）の使い分け
- Vite + TypeScriptプロジェクトの構成と、vite.config.tsのbase: './'が必要な理由
- app.jsonマニフェストの最小構成（package_id、edition、min_sdk_versionなど）
- waitForEvenAppBridge()を待たないとSDK呼び出しが静かに無視される問題
- テキストコンテナ1つで画面全体を埋める方法と、isEventCapture: 1の役割
- createStartUpPageContainerの戻り値0〜3の意味
- タップイベント処理：eventTypeが省略されることがあるため、クリックを既定値にするパターン
- textContainerUpgradeでちらつきなく文字だけを差し替える方法（containerID・containerNameの一致が必須）
- ダブルタップ終了時にshutDownPageContainer(1)でシステム確認ダイアログを出すルール

## フォルダ構成

- src/main.ts — アプリ本体。ブリッジ待ち、コンテナ作成、タップ／ダブルタップ処理
- vite.config.ts — パッケージング時に相対パスでアセットを参照するためのbase設定
- app.json — アプリマニフェストの最小構成
- index.html — Viteのエントリーポイント

## 実行方法

必要なのはNode.jsが入ったPC1台だけです。眼鏡本体もスマートフォンアプリも要りません。

1. グローバルツールのインストール

   npm install -g @evenrealities/evenhub-cli @evenrealities/evenhub-simulator

2. プロジェクト作成（どちらか一方）

   ルートA：手作業

   npm create vite@latest my-first-app -- --template vanilla-ts
   cd my-first-app
   npm install
   npm install @evenrealities/even_hub_sdk@latest
   evenhub init

   ルートB：テンプレート

   npx degit even-realities/evenhub-templates/minimal my-first-app
   cd my-first-app
   npm install

3. このフォルダのsrc/main.ts、vite.config.ts、app.jsonをプロジェクトにコピーします。app.jsonのmin_sdk_versionはインストールしたSDKのバージョンに合わせてください。このサンプルはSDK 0.0.16基準です。

4. ターミナルを2つ使って起動します。

   ターミナル1（開発サーバー）: npm run dev -- --host 0.0.0.0 --port 5173 --strictPort
   ターミナル2（シミュレーター）: evenhub-simulator http://localhost:5173

5. シミュレーターの緑画面をクリックすると数字が増え、ダブルクリックで終了確認ダイアログが出ます。

## よくあるエラー4つ

- 緑画面のまま何も出ない：waitForEvenAppBridge()をawaitしていない場合です。
- クリックしても反応しない：isEventCapture: 1が抜けているか、タップをevent.sysEvent以外で処理している場合です。
- SDKモジュールが見つからない：@evenrealities/even_hub_sdkがインストールされていない場合です。
- 数字は増えるのに文字が消える：textContainerUpgradeのcontainerID・containerNameが作成時と違う場合です。

## 注意点

- シミュレーターはハードウェアエミュレーターではありません。レイアウトとロジックの確認用で、実性能やBluetoothのタイミング、眼鏡固有の挙動は再現されません。
- 外部fetch()にはapp.jsonのnetwork権限と許可リストが必要で、マイクはg2-microphone権限を使います。このサンプルに権限は不要です。
- 次回第3回では、このプロジェクトを続けて実用アプリを作り、QRコードで眼鏡へ送ります。プロジェクトは消さずに残しておいてください。
