# ASP.NET Core ミドルウェアパイプライン サンプル

動画「ASP.NET Core ミドルウェアパイプライン徹底解説 | 順序・短絡・カスタム実装まで」のサンプルコードです。

- 日本語版: https://youtu.be/V2IHe-cWJOM
- 韓国語版: https://youtu.be/h-EaLk5IG24

ASP.NET CoreのすべてのHTTPリクエストはミドルウェアパイプラインを通過します。
このサンプルは、動画で説明したパイプラインの動作を実際に実行して確認できるよう、
核心パターンを1つの小さなアプリにまとめたものです。

## 動画で扱う内容

### 1. ミドルウェアの概念と玉ねぎモデル

ミドルウェアは`RequestDelegate`（次の段階を呼ぶデリゲート）を受け取り、
新しい`RequestDelegate`を返す部品です。登録順に重なって包まれるため、
リクエストは外側から内側へ入り、レスポンスは内側から外側へ戻ります。これが「玉ねぎモデル」です。
`await next(context)`の前がリクエスト処理、後がレスポンス処理になります。

### 2. チェーンの組み立て原理

`Use`で登録したミドルウェアは起動時に逆順に合成され、1つのデリゲートになります。
最後に登録したものが最も内側（エンドポイントの直前）に位置します。
登録順がそのまま実行順なので、順序を変えると動作が大きく変わります。

### 3. Use / Run / Map の分岐仕様

- `Use`: 次のミドルウェアを呼べる通常の登録
- `Run`: `next`のない終端ミドルウェア。ここでパイプラインが終わります
- `Map`: パス接頭辞でパイプラインを分け、その分岐内だけに別ミドルウェアを適用

このサンプルでは`Map("/api", ...)`分岐内でのみAPIキー検査が動作します。

### 4. 自動追加ミドルウェアと推奨順序

`WebApplication`はルーティング、認証/認可など一部を自動で挿入します。
推奨順序はおおよそ次の通りです。

```
例外処理 → HTTPSリダイレクト → 静的ファイル → ルーティング → CORS → 認証 → 認可 → エンドポイント
```

認可を認証より前に置くとユーザー情報がまだ無く常に拒否されたり、
静的ファイルを認証の後に置くとログインページのCSSまでブロックされたりします。

### 5. 短絡（short-circuit）制御

`next`を呼ばずにその場でレスポンスを終えるパターンです。
ヘルスチェック、APIキー検査、キャッシュ応答など、後段を通す必要がない場合に使います。
このサンプルの`/health`とAPIキー検査が短絡の例です。

### 6. HasStarted / OnStarting

レスポンスボディの送信が始まると（`Response.HasStarted == true`）
ステータスコードとヘッダーは変更できず、変更しようとすると例外になります。
`await next(context)`の後でヘッダーを付けるコードは危険です。
レスポンス開始直前に実行される`Response.OnStarting`コールバックに登録するのが定石です。
`RequestTimingMiddleware`が`X-Elapsed-Ms`ヘッダーをこの方法で付けます。

### 7. カスタムミドルウェア2方式

| 方式 | インスタンス寿命 | DI注入 | 注意点 |
|---|---|---|---|
| 規約ベース | 起動時に1つ、シングルトンのように再利用 | コンストラクタはシングルトンのみ、リクエスト範囲は`InvokeAsync`引数で | リクエストごとの状態をフィールドに持つと同時リクエストで混ざります |
| `IMiddleware`ファクトリーベース | リクエストごとにDIから新しいインスタンス | scoped/transientをコンストラクタ注入可能 | `AddTransient<...>()`登録が必要 |

リクエストロギング/タイミングを規約ベース（`Middleware/RequestTimingMiddleware.cs`）、
APIキー検査を`IMiddleware`ベース（`Middleware/ApiKeyMiddleware.cs`）で実装しています。

### 8. ボディストリームの落とし穴

リクエストボディは基本的に一度しか読めません。
ミドルウェアで先に読むと、後段のエンドポイントでは空になります。
`Request.EnableBuffering()`を呼ぶとバッファリングされ、位置を先頭に巻き戻せます。
`POST /echo`がミドルウェアとエンドポイントの両方でボディを読む例です。

## 実行

必要なもの: .NET 10 SDK

```bash
cd aspnetcore-middleware
dotnet run
```

## エンドポイント

| リクエスト | 動作 | 確認ポイント |
|---|---|---|
| `GET /` | 案内文を返す | パイプライン全体を通過 |
| `GET /health` | `OK`を返す | 短絡：後段は実行されない |
| `GET /api`（キーなし） | `401` + JSONエラー | `Map`分岐内APIキーミドルウェアの短絡 |
| `GET /api`（`X-Api-Key: dev-secret-key`） | `200` + JSON | 分岐終端`Run`を実行 |
| `POST /echo` | `echo: <本文>`を返す | `EnableBuffering`でボディを2回読む |
| その他 | `404 not found` | `MapFallback`終端処理 |

```bash
curl http://localhost:5000/health
curl http://localhost:5000/api                        # 401（APIキーなし）
curl -H "X-Api-Key: dev-secret-key" http://localhost:5000/api
curl -X POST -d "hello" http://localhost:5000/echo
```
