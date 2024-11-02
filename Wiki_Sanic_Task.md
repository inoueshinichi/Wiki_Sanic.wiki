# SanicのTask
+ Taskは, PythonのCoroutine(generator)のイベントループへのスケジューリング対象
+ asyncioの`asyncio.create_task()`に似たtask生成メソッドが存在する

## 参考
+ https://sanic.dev/en/guide/basics/tasks.html

## 現在稼働しているSanic管轄下のイベントループにtaskをスケジューリング

### 稼働中のSanicイベントループにtaskをスケジューリングする方法
```
e.g.1
app = Sanic()
async def notify_server_started_after_five_seconds():
  await asyncio.sleep(5)
  print('server successfully started!')
app.add_task(notify_server_started_after_five_seconds)

e.g.2
app = Sanic(name='example_1')
async def auto_inject(app):
  await asyncio.sleep(5)
  print(app.name) # `example_1`
app.add_task(auto_inject)

e.g.3
app = Sanic(name='example_2')
asyncd def explicit_inject(app):
  await asyncio.sleep(5)
  print(app.name)
app.add_task(explicit_inject(app))
```

### SanicのAppサーバのイベントループ起動前に指定taskをスケジューリング対象に追加する方法
+ app.run()前に直接asyncioのCoroutineをSanic管轄下のイベントループにスケジューリングしてはいけない
+ taskのスケジューリングは, メインプロセスではなく, Workerプロセス単位で行う. 
+ Workerプロセスは, メインプロセスでの処理が完了するまで起動しない.
```
def slow_worker():
  pass

async def even_slower(delay: int):
  asyncio.sleep(delay)

app = Sanic()
app.add_task(slow_worker)
app.add_task(even_slower(10))
app.run(...)

```

### Named Task
+ task生成時にSanicにnameを使ってtaskのトラッキング依頼が可能
```
e.g.
app = Sanic()

def slow_worker():
  pass

app.add_task(slow_worker, name='slow_worker')
```
+ `app.get_task(name=)`を使ってSanic管轄下のプログラムのどこからでも指定taskを取得可能
+ taskのキャンセルには, `app.cancel_task(name=)`を用いる
```
e.g.
app = Sanic()
~
def slow_worker():
  pass

app.add_task(slow_worker, name='slow_worker')
~
task = app.get_task(name='slow_worker')
await app.cancel_task(name='slow_worker')
```
+ Sanicのイベントループにスケジューリング済みのすべてのtaskは, app.tasksプロパティで確認できる
```
print(app.tasks)
```
+ キャンセルされたtaskが再起動するのを防ぐために`app.purge_tasks()`という関数もある. これは, 完了やキャンセルなどいかなる状態のtaskも消す

## Websocket通信に役立つパターン
```
async def receiver(ws):
  while True:
    message = await ws.recv()
    if not message:
      break
    print(f"Received: {message}")

@app.websocket("/feed")
async def feed(request: SanicRequest, ws):
  task_name = f"receiver: {request.id}"
  request.app.add_task(receiver(ws), name=task_name)
  try:
    while True:
     await request.app.event('my.custom.event')
     await ws.send('return message')
  finally:
    # when the websocket closes, let's cleanup the task
    await request.app.cancel_task(task_name)
    request.app.purge_tasks()
```