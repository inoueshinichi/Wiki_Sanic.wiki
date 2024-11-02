# Sanic Exception
+ 例外処理

## 参考
+ https://sanic.dev/en/guide/best-practices/exceptions.html#background-tasks


## SanicException
+ status_code: 500 (default)
+ Server Internal Error

```
from sanic.exception import SanicException
from sanic import Sanic

app = Sanic(name='example')

@app.route("your/url/path/to/this/path/is/no/pass")
async def no_pass_hence_server_interal_error(request):
  raise SanicException("Something went wrong", status_code=501)
```

## Sanic例外一覧
### HTML Exception
+ BadRequest(400)
+ Unauthorized(401)
+ Forbidden(403)
+ NotFound(404)
+ ServerError(500)

### 例外の共通プロパティ
+ message
+ status_code
+ quiet
+ headers
+ context
+ extra

```
@app.route("your/url/login")
async def login(request):
  user = await some_login_coroutine_func(request)
  if not user:
    raise exceptions.NotFound("~~~")
```

## Exception Handling
+ エラーが発生した際に何が発生したか確認する際に使う
+ エラー用デコレータ: `@app.exception()`
```
from sanic import Sanic
from sanic.exceptions import NotFound

app = Sanic(name='example')

@app.exception(NotFound, SomeCustomException):
async def ignore_404s(request, exception):
  return text("Yes, I totally found the page: {}".format(request.url))

@app.exception(Exception)
async def catch_anything(request, exception):
  pass
  return ....
```