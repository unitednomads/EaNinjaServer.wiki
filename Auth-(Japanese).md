## Base URL
```
https://example.com/api/v1
```

## Auth
JWTの実装に従います。リクエストヘッダー内に以下を記入してください。
```
Authorization: Bearer <HEADER>.<PAYLOAD>.<SIGNATURE>
```

### Credentials
Admin画面から取得できる`ApiAccessKey`と`ApiSecretKey`を利用します。`ApiSecretKey`は、API経由で送らないでください。

### Header
以下の固定値をBASE64エンコードしたものです。
```
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### Payload
以下をBASE64エンコードしたものです。
```
{
  "iss": "<ApiAccessKey>",
  "exp": 123566788
}
```
`exp` には、Unixtimeで、このJWTの有効期限を指定してください（**必須: 7日以内**）有効時間が短すぎるトークンは、 `EXPIRY_TOO_FAR` エラーの対象となります。これはリプレイアタックを防ぐためのものです。

### Signature
HMAC with SHA-256 (“HS256”)で、以下擬似コードで得られる値をハッシュ化。`<SIGNATURE>`として挿入してください。
```
base64UrlEncode(header) + "." + base64UrlEncode(payload)
```