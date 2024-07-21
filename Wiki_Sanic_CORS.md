# Sanic CORS

## 参考
+ https://sanic.dev/en/plugins/sanic-ext/http/cors.html
+ https://sanic.dev/en/#-the-lightning-fast-asynchronous-python-web-framework
+ https://github.com/sanic-org/sanic

## CORS_ALLOW_HEADERS
+ str or List[str]
+ 初期値: `*`
+ `access-control-allow-headers`
+ サーバ側で受け入れを許可するRequestヘッダーの一覧.

## CORS_ALWAYS_SEND
+ bool
+ 初期値: True
+ `access-control-allow-origin`
+ True: 常にResponseヘッダーに`access-control-origin`が付加される.
+ False: RequestヘッダーにOriginヘッダが存在する場合にのみ`access-control-allow-origin`が付加される.

## CORS_AUTOMATIC_OPTIONS
+ bool
+ 初期値: True
+ 次の3つが自動でResponseヘッダーに付加される. 
1. `access-control-allow-headers`
2. `access-control-max-age`
3. `access-control-allow-methods`
+ Falseの時: `@corsデコレータ`の付加で可能となる


## CORS_EXPOSE_HEADERS
+ str or List[str]
+ 初期値: ""
+ `access-control-expose-headers`をResponseヘッダーに付加する

## CORS_MAX_AGE
+ str or int or timedelta
+ 初期値: 0

## CORS_METHODS
+ str or List[str
+　初期値: ""
+ サーバ側で受け入れを許可するRequestメソッド: `access-control-allow-methods`
+ GET, POST, PUT, DELETE, OPTIONS, PATCH

## CORS_OPTIONS
+ str or List[str] or Pattern
+ 初期値: "*"
+ アクセス受け入れを許可するクライアントのオリジンフィルタ
+ `access-control-allow-origin`

## CORS_SEND_WILDCARD
+ bool
+ 初期値: False

## CORS_SUPPORT_CREDENTIALS
+ bool
+ 初期値: False
+ `access-control-allow-credentials`

## CORS_VARY_HEADER
+ bool
+ 初期値: Truet
+ Trueの場合, Origin関連の対応が適切な場合, ResponseヘッダーにVARYを追加する

## RouteレベルでCORSを適用する方法
```
from sanic.request import Request as sanic_Request
from sanic.response import Response as sanic_Response
from sanic.response import text as sanic_text

from sanic_ext import cors as sanic_cors
app.config.CORS_ORIGINS="https://foo.com"

@app.get("/", host="bar.com")
@sanic_cors(origins="https://bar.com")
async def hello_world(request: sanic_Request) -> sanic_text:
  return sanic_text('Hello World!")
```

## オーバライド可能なデコレータ一覧
+ @origins
+ @expose_headers
+ @allow_headers
+ @supports_credentials
+ @max_age

