### 获取当前局域网内所有机器人

```python
import pygalileo
import time

if __name__ == "__main__":
    sdk = pygalileo.SDK() # 实例化SDK对象
    while True:
        servers = sdk.GetServersOnline() # 获取局域网中在线机器人
        if len(servers) == 0:
            print("No Server Found")
        for server in servers:
            print(server.id) # 打印机器人id
        time.sleep(1)
```

### 连接机器人

下面这种连接方式是阻塞的，sdk会等待10000ms连接局域网内任意一个机器人。如果局域网内有多个机器人，程序会返回MULTI_SERVER_FOUND错误。当局域网内有且仅有唯一的一个机器人时，sdk自动连接。 如果10000ms没有成功连接机器人，Connect方法会返回超时TIMEOUT错误。

```python
import pygalileo
import time

if __name__ == "__main__":
    sdk = pygalileo.SDK()
    res = sdk.Connect("", True, 10000, None, None)
    if res == pygalileo.GALILEO_RETURN_CODE.OK:
        print("Connect to server: " + sdk.GetCurrentServer().id)
    else:
        print("Connect to server failed")
```

### 连接机器人，异步方式

下面的连接方式是异步的，可以通过设置回调函数处理机器人连接状态。这个方法是非阻塞的，Connect方法会立即返回。当连接成功或超时时OnConnect回调会被调用。具体的状态信息可以通过回调函数的第一个参数获取

```python
import pygalileo
import time

if __name__ == "__main__":
    sdk = pygalileo.SDK()

    def on_connect(status, id):
        # global connected
        print("OnConnect Callback: result " + str(status))
        print("OnConnect Callback: connected to " + id)

    def on_disconnect(status, id):
        print("Server disconnected")
        print(id)

    sdk.Connect("", True, 10000, on_connect, on_disconnect)
    while True:
        time.sleep(1)
```

### 通过物联网跨局域网连接机器人

```python
import pygalileo
import time

if __name__ == "__main__":
    sdk = pygalileo.SDK()
    # 通过物联网连接机器人，可以跨局域网连接。
    # 参数为目标机器人id，超时时间timeout，目标机器人密码，回调函数
    if sdk.ConnectIOT(
        "71329A5B0F2D68364BB7B44F3F125531E4C7F5BC3BCE2694DFE39B505FF9C730A614FF2790C1", 10000, "xiaoqiang", None, None) != pygalileo.GALILEO_RETURN_CODE.OK:
        print("Connect failed")
    while True:
        sdk.SendAudio("测试")
        time.sleep(4)
```

### 获取机器人当前电压

```python
import pygalileo
import time

if __name__ == "__main__":
    sdk = pygalileo.SDK()
    sdk.Connect("", True, 10000, None, None)
    while True:
        status = sdk.GetCurrentStatus()
        if status is not None:
            print(status.power)
        else:
            print("Get status failed")
        time.sleep(1)
```

### 控制机器人前进

```python
import pygalileo
import time

if __name__ == "__main__":
    sdk = pygalileo.SDK()
    sdk.Connect("", True, 10000, None, None)
    while True:
        sdk.SetSpeed(0.1, 0)
        time.sleep(1)
```

### 控制机器人移动到特定坐标

```python
import pygalileo
import time

if __name__ == "__main__":
    sdk = pygalileo.SDK()
    if sdk.Connect(
        "71329A5B0F2D68364BB7B44F3F125531E4C7F5BC3BCE2694DFE39B505FF9C730A614FF2790C1",
            True, 10000, None, None) != pygalileo.GALILEO_RETURN_CODE.OK:
        print("Connect to server failed")
    # 开启导航
    sdk.StartNav()
    status = sdk.GetCurrentStatus()
    # 等待正常追踪
    while status.visualStatus != 1 or status.navStatus != 1:
        print("Wait for navigation initialization")
        status = sdk.GetCurrentStatus()
        time.sleep(1)
    # 移动至0号和1号之间
    goalNum = sdk.MoveTo(posX, posY)
    # 等待移动完成
    status = sdk.GetCurrentStatus()
    while status.targetStatus != 1:
        print("Wait for goal start")
        status = sdk.GetCurrentStatus()
        time.sleep(1)
    print("Goal started")
    while status.targetStatus != 0 or status.targetNumID != goalNum:
        print("Wait for goal complete")
        status = sdk.GetCurrentStatus()
        time.sleep(1)
    print("All complete")
```