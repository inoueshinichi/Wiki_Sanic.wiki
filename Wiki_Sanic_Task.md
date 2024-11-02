# SanicのTask
+ Taskは, PythonのCoroutine(generator)のイベントループへのスケジューリング対象
+ asyncioの`asyncio.create_task()`に似たtask生成メソッドが存在する

## 参考
+ https://sanic.dev/en/guide/basics/tasks.html

## 現在稼働しているSanic管轄下のイベントループにtaskをスケジューリング

### SanicのAppサーバのイベントループ起動前に指定taskをスケジューリング対象に追加する方法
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

