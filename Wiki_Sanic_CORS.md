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
+ 次の3つが自動でResponseヘッダーに付加される. `access-control-allow-headers`, `access-control-max-age`, `access-control-allow-methods`
+ Falseの時: `@corsデコレータ`の付加で可能となる


## CORS_EXPOSE_HEADERS
+ str or List[str]
+ 初期値: ""
+ `access-control-expose-headers`をResponseヘッダーに付加する
