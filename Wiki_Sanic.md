# Sanic

## 参考
+ https://sanic.dev/en/#-the-lightning-fast-asynchronous-python-web-framework
+ https://github.com/sanic-org/sanic

## Sanic
+ sanic = framework + web_sever
+ 非同期: async
+ 同期: sync
+ requestオブジェクトは必ず第一引数
+ 戻り値はresponse型にする
```
from sanic import Sanic
from sanic.request import Request
from sanic.response import text

app = Sanic("MyHelloWorldApp")

@app.get('/')
async def hello_world(request: Request):
  return text("Hello world!")
```

