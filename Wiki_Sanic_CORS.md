# Sanic CORS

## 参考
+ https://sanic.dev/en/plugins/sanic-ext/http/cors.html
+ https://sanic.dev/en/#-the-lightning-fast-asynchronous-python-web-framework
+ https://github.com/sanic-org/sanic

## CORS_ALLOW_HEADERS
+ str or List[str]
+ 初期値: `*`
+ `access-control-allow-headers`

## CORS_ALWAYS_SEND
+ bool
+ 初期値: True
+ `access-control-allow-origin`
+ True: 常に`access-control-origin`が設定される
+ False: RequestにOriginヘッダが存在する場合にのみ`access-control-allow-origin`が設定される

## CORS_AUTOMATIC_OPTIONS
+ bool
+ 初期値: True
+ 次の3つが自動で設定される. `access-control-allow-headers`, `access-control-max-age`, `access-control-allow-methods`
+ Falseの時: `@corsデコレータ`の付加で可能となる


## CORS_EXPOSE_HEADERS
+ str or List[str]
+ 初期値: ""
+ `access-control-expose-headers`
