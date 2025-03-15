CloudDiaでは、Web上で公開されている時刻表ファイル（`.oud`, `.oud2`）を直接開くことができます。

CloudDiaはFetch APIを使用して時刻表ファイルを取得するため、CORSの制約を受けます。時刻表ファイルをWeb上で公開する場合は、CloudDiaがアクセスできるようにCORSを適切に設定してください。

## 時刻表ファイルの指定方法

CloudDiaでは、以下のURL形式で時刻表ファイルを開くことができます。

```
https://clouddia.01397.dev/clouddia/?url=<時刻表ファイルのURL>
```

`<時刻表ファイルのURL>` の部分に公開された時刻表ファイル（`.oud` または `.oud2`）のURLを指定してください。


## CORSの設定方法

CloudDiaからのリクエストを許可するには、時刻表ファイルを提供するサーバーのHTTPレスポンスヘッダーに以下を設定してください。

```
Access-Control-Allow-Origin: https://clouddia.01397.dev
```

すべてのオリジンからのリクエストを許可する場合は、以下のように設定できます。

```
Access-Control-Allow-Origin: *
```

## CORSの詳細

- [オリジン間リソース共有 (CORS) - HTTP | MDN](https://developer.mozilla.org/ja/docs/Web/HTTP/Guides/CORS)
- [Access-Control-Allow-Origin - HTTP | MDN](https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Origin)
