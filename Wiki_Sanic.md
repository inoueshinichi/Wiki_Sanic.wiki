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

## Instance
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

### SanicRequest.get_current()
```
import logging
from sanic import Sanic, SanicRequest, json
from sanic.exceptions import SanicException
from sanic.log import LOGGING_CONFIG_DEFAULTS
LOGGING_FORMAT = (
  "%(asctime)s - (%(name)s)[%(levelname)s][%(host)s]:"
  "%(required_id)s %(request)s %(message)s %(status)d % (bytes)d"
)

old_factory = logging.getLogRecordFactory()
def record_factory(*args, **kwargs):
  record = old_factory(*args, **kwargs)
  record.request_id = ""
  try:
    result = SanicRequest.get_current()
  except SanicException as e:
    pass
  else:
    record.request_id = str(request_id)
  finally:
    pass

logging.setLogRecordFactory(record_factory)
LOGGING_CONFIG_DEFAULT['formatters']['access']['format'] = LOGGING_FORMAT

# すべてのlogメッセージにrequest.idを追加
app = Sanic(name="example", log_config=LOGGING_CONFIG_DEFAULTS)

```

## Sanic config powered by config file
```
from sanic import Sanic
from sanic import text as sanic_text
from sanic.config import Config as SanicConfig

class TomlConfig(SanicConfig):
  
  def __init__(self, *args, path: str, **kwargs):
    super().__init__(*args, **kwargs)
    with open(path, 'r') as f:
      self.apply(toml.load(f))

  def apply(self, config):
    self.update(self._to_uppercase(config))

  def _to_uppercase(self, obj: Dict[str, Any]) -> Dict[str, Any]:
    retval: Dict[str, Any] = {}
    for key, value in obj.items():
      retval[key.upper()] = value

    return retval
```

## Request
+ from sanic.request import SanicRequest
```
@app.get('/typed')
async def typed_handle(request: SanicRequest) -> SanicResponse:
  return text('Done')
```

### SanicRequestの中身
+ `request.json`: json形式をパースしてDictに変換. `{"foo": "bar"}`
+ `request.body`: rawバイト(バイナリ). `b'{"foo": "bar"}'`

#### `request.form`
+ formの独自型: `{"for": ["bar"]}`.
+ `request.form.get("foo")`: -> `bar`
+ `request.form.getlist("foo")`: -> `["bar"]`

#### `request.files`
+ `$ curl -F "my_file=@/path/to/TEST" http://localhost:8000/your/api/ver
+ `request.files`: 
```
# Return value in sanic request
{
  "my_file": [File(type='application/octet-stream', body=b'hello world'\n', name='TEST')]
}
```
+ `request.files.getlist('my_file')`
```
# List[File]
[File(type='application/octet-stream', body=b'hello\n', name='TEST')]
```

### Custom Request Object
+ sanic.request.Requestの派生クラス
+ 特定のメソッドや追加情報の付加に便利
```
e.g. クライアントがユーザIDを含むカスタムヘッダを送ってくる場合,
     カスタムヘッダを解析して, UserIDを保持することをCustom Requestに担当してもらう

from sanic import Sanic, SanicRequest

class MyCustomRequest(SanicRequest):
  def __init__(self, *args, **kwargs):
    super().__init__(*args, **kwargs)
    self.user_id = self.headers.get("X-User-ID")

~

app = Sanic(name="my_example", request_class=MyCustomRequest)

@app.route('/')
async def handler(request: MyCustomRequest):
  return text(f"User ID: {request.user_id}")
```

### Custom Request Context
+ sanic.request.SanicRequestのサブクラスを作った後に, `make_context()`メソッドを追加する.
+ `make_context()`は, staticメソッド
```
from sanic import Sanic, SanicRequest
from types import SimpleNameSpace

class MyCustomRequest(SanicRequest):
  def __init__(self, *args, **kwargs):
    super().__init__(*args, **kwargs)
    self.ctx.user_id = self.headers.get("X-User-ID")
 
 @staticmethod
 def make_context() -> MyCustomContext:
  return MyCustomContext()

@dataclass
class MyCustomContext:
  user_id = str = Name

~

app = Sanic(name="my_example", request_class=MyCustomRequest)

@app.route('/')
async def handler(request: MyCustomRequest):
  return text(f"User ID: {request.user_id}")
```

### Request Query Parameters
+ `request.args`: Dict[str, Any]
+ `request.query_args`: List[Tuple[str, str]]
```
@app.get("/your/path/to/search")
async def search(request: SanicRequest):
  queries = request.query_args
  q = queries.get('q') # ?q=<value>
  if not q:
    return text("No query string provided")
  return text(f"Searching for: {q}")
```
+ `$ curl "http://localhost:8000?key1=val1&key2=val2&key1=val3`
```
print(request.args)
>>> {'key1': ['val1', 'val3'], 'key2': ['val2']}

print(request.args.get('key1'))
>>> val1

print(request.args.getlist('key1'))
>>> ['val1', 'val3']

print(request.query_args)
>>> [('key1', 'val1'),('key2','val2'),('key1','val3')]

print(request.query_string)
>>> "key1=val1&key2=val2&key1=val3"
```

## Response
+ from sanic.response import SanicResponse
+ すべてのハンドラ(requestの受け取り関数[async])は, レスポンスオブジェクトを返す.
+ middlewareオプションを設定することで, middleware側でレスポンスオブジェクトを返すこともできる.

```
from sanic import Sanic, HTTPResponse

app = Sanic(name='example')

@app.route("")
def handler(_):
  return HTTPResponse()
```
+ text: Content-Type: text/plain; charset=utf-8
+ html: Content-Type: text/html; charset=utf-8
+ json: Content-Type: application/json; charset=utf-8
+ file: Content-Type: N/A(なし) ※ Sanicは, ファイルの中身を解析して自動でMIME-TYPEを推定する
+ file_streaming: Content-Type: N/A(なし) ※ ファイルと同じように自動でMIME-TYPEを推定する
+ raw: Content-Type: application/octet-stream
+ redirect: Content-Type: text/html; charset=utf-8 (302)
+ empty: Content-Type: N/A(なし) (RFC2616) (204 by default)
```
# Text
return text("Hello Sanic")

# HTML
return html('<!DOCTYPE html><html lang="jp"> ....</html>')

# JSON
return json({ "foo": "bar" }, status=200)

# FILE (MIME-TYPEが自動推定される)
return await file("host/your/path/to/whatever.png")

# MIME-TYPEを明示する場合のFILE
return await file("host/your/path/to/whatever.png", mime_type="image/png")

# FileStream
return await file_stream("host/your/path/to/whatever.mp4")
return await file_stream("host/your/path/to/whatever.mp4", mime_type="video/mp4")

# Raw(バイナリ)
return raw(b"This is raw bytes returned from sanic server")

# Redirect
return redirect("/your/url/path/to/login")

# Empty
return empty()
```

#### Returning JSON data
```
from sanic import json
from sanic.response.types import JSONResponse

# 便利メソッド for JSON
res = json(...)

res.set_body(<raw_body>)
res.append(<value>[array]) # list.append()と同じ
res.extend(<value>)
res.update(<value>) # dict.update() と同じ
res.pop() # listpop or dict.pop と同じ

# e.g.
res = json({"foo": "bar"})
res = set_body({"foo": "bar", "something": "else"})
```

## Handler
+ Requestに対してResponse関数(async or sync)
+ 戻り値は, sanic.response.HTTPResponseだが, 便利なヘルパー関数が多数ある

### 主な便利メソッド
+ from sanic import json as sanic_json
+ from sanic import html as sanic_html
+ from sanic import redirect as sanic_redirect
+ from sanic import text as sanic_text

```
# 例

from sanic.request import Request
from sanic import text as sanic_text

@app.get('/foo')
async def foo_handler(request: Request):
  return sanic_text('I saied foo')
```


## 非同期と同期
+ sanic・・・ワーカー数をコアの半分で設定するのが良さそう

### 同期
```
@app.get('/sync')
def sync_handler(request):
  time.sleep(0.1)
  return text('Done')
```

### 非同期
```
@app.get('/async')
async def async_handler(request):
  await asyncio.sleep(0.1)
  return text('Done')
```

## Full annotated handler
```
from sanic.response import HTTPResponse, text
from sanic.request import Request

@app.get('/typed')
async def typd_handler(request: Request) -> HTTPResponse:
  return text('Done')
```

## Naming your handlers
+ 全てのハンドラは自動的に名前(関数名)をつけることができる.
+ デバッグで役に立つ
+ 同じハンドラ関数に2つ以上のデコレータをつける場合, nameを独自に付ける必要がある.(MUST)
+ nameは必ず一意にすること. これを破るとプログラムは動かない.
```
# Handler name is will be "foo_handler"

# 自動的に名前をつける
@app.get('/foo')
async def foo_handler(request):
  return text('I saied foo')

# 明示的に名前をつける
@app.get('/foo', name='foo')
async def foo_handler(request):
  return text('I said foo!')

# 複数デコレータ
@app.get('/foo/<arg>', name='foo_arg')
@app.get('/foo')
async def foo(request, arg=None):
  return text('I said foo!')
```




