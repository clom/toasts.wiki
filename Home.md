Welcome to the toasts wiki!

統合クラウドサービス TOAST の非公式クライアントのドキュメントです。

## toast client usage
https://docs.toast.com/ja/Compute/Instance/ja/api-guide/#api

ここに従い API Password を取得します。

また AppKeyは、Consoleメニュー上部にあるURL & AppKeyで確認できます。

 Name |	In	|Type	| Optional|	Description
--- | --- | --- | --- | ---
TOAST ID	| Body	| String |	-	| TOASTアカウントID(Email)入力
API Password	| Body	| String |	-	| API Endpoint設定で保存したパスワード
AppKey          | Body  | String |      -       | アプリケーションのキー

`~/.toasts` に以下の形式で作成します。

```json
{
  "account": "${TOAST ID}",
  "password": "${API Password}",
  "appkey": "${AppKey}"
}

```

クライアントの実行は以下の形で行います。

```
toasts ${service} [options]
```

## menu

[token](token)