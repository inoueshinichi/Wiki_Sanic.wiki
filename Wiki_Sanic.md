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

## Instanceの生成
```
from sanic import Sanic
app = Sanic('MyApp')
```

## Application Context
+ DBにアタッチする例
```
app = Sanic('MyApp')
app.ctx.db = Database()

or

app = Sanic('MyApp')

@app.before_sever_start
async def attach_db(app, loop):
  app, ctx, db = Database()
  ...
```

## App Registry
```
# ./path/to/server.py
from sanic import Sanic
app = Sanic("my_awesome_server")

=> 

#  ./path/to/somewhere.py
from sanic import Sanic
app = Sanic.get_app("my_awesome_server")
```

## Configuration
```
from sanic import Sanic
app.Sanic("MyApp")

# pattern 1
app.config.DB_NAME = "tiny-tank_db"
app.config["DB_USER"] = "tiny-tank_user"

# pattern 2
db_settings = {
  'DB_HOST': 'localhost',
  'DB_NAME': 'tiny-tank_db',
  'DB_USER': 'tiny-tank_user,
}
app.config.update(db_settings)
```

## Factory Pattern
```
# MyConfig
from sanic.config import Config as SanicConfig

class MyConfig(SanicConfig):
  FOO = "bar"

# Sanic
from sanic import Sanic
from .path.to.config import MyConfig
from .path.to.some.blueprint import bp

def create_app(config=MyConfig) -> Sanic:
  app = Sanic('MyApp', config=config)
  app.blueprint(bp)
  return app # Sanic by factory 
```



