

![](img/dcee1ad8be3cf272156328b546ca6285_547_0.png)

图 3-16: Blynk 应用的初始屏幕。

![](img/dcee1ad8be3cf272156328b546ca6285_547_1.png)

图 3-17: MyTemperature 应用项目设置中的身份验证令牌。

## 适用于 Blynk 应用的修改后的 temperatureTest.py 软件

要修改软件以支持 Blynk 应用，请执行以下步骤：

- 1. 在主目录中创建一个目录，方法是输入以下内容：

```
cd
mkdir myTemperature
cd myTemperature
```

现在你位于 myTemperature 目录中。

- 2. 在查看用于读取然后“闪烁”你温度的 Python 代码之前，请在 Raspberry Pi 上安装库。你可以通过在终端窗口中使用以下命令“克隆”位于 github.com 上的库来实现：

```
git clone https://github.com/switchdoclabs/SDL_PI_HDC1080_Python3.git
```

- 3. 使用 nano 或你喜欢的编辑器，将以下代码输入到名为 myTemperature.py 的文件中。

```
#!/usr/bin/env python3

#imports

import sys

sys.path.append( '../../SDL_PI_HDC1080_Python3' )

import time
import SDL_PI_HDC1080

import requests
import json

BLYNK_URL = 'http://blynk-cloud.com/'
BLYNK_AUTH = "xxxx"

# Main Program
print
print ("---")

print ("Read Temperature and Humidity from HDC1080 using I2C bus and send
to Blynk ")
print ("")

hdc1080 = SDL_PI_HDC1080.SDL_PI_HDC1080()

def blynkUpdate(temperature, humidity):
    print ("Updating Blynk")
    ...

    try:

        put_headers={"Content-Type": "application/json"}
        val = temperature
        put_body = json.dumps([{"0.0.f": format(val)}])
        r = requests.put(BLYNK_URL+BLYNK_AUTH+"/update/V0", data=put_body,
        headers=put_headers)

        put_headers={"Content-Type": "application/json"}
        val = humidity
        put_body = json.dumps([{"0.0.f": format(val)}])
        r = requests.put(BLYNK_URL+BLYNK_AUTH+"/update/V1", data=put_body,
        headers=put_headers)

        put_headers={"Content-Type": "application/json"}
        val = time.strftime("%Y-%m-%d %H:%M:%S")
        put_body = json.dumps([val])
        r = requests.put(BLYNK_URL+BLYNK_AUTH+"/update/V2", data=put_body,
        headers=put_headers)

        return 1

    except Exception as e:
        print ("exception in updateBlynk")
        print (e)
        return 0

while True:

    temperature = hdc1080.readTemperature()
    humidity = hdc1080.readHumidity()

    print ("....................")
    print ("Temperature = %3.1f C " % hdc1080.readTemperature())
    print ("Humidity = %3.1f %% \t" % hdc1080.readHumidity())
    print ("---------------------------------")
    blynkUpdate(temperature, humidity)
    time.sleep(3.0)
```

此代码每三秒更新一次你的 Blynk 应用。

如果你每秒更新 Blynk 应用超过一次，可能会与服务器断开连接。请尝试将请求发送保持在每秒少于十个值，以做一个良好的 Blynk 用户。

- 4. 在运行代码之前，你需要做的最后一件事是将“xxx”替换为你的 Blynk 授权代码，它类似于这样：445730794c1c4c8ea7852a31555f44444。

之前：

```
BLYNK_AUTH = 'xxx'
```

之后：

```
BLYNK_AUTH = '445730794c1c4c8ea7852a31555f44444'
```

注意：你必须使用通过电子邮件收到的（或从应用中复制粘贴的）授权代码，否则你将无法连接到你的应用。此处显示的示例代码无法工作。

## 代码拆解

此代码与本章前面介绍的 HDC1080 代码非常相似，除了 blynkUpdate 代码之外。

```
def blynkUpdate(temperature, humidity):
    print ('Updating Blynk')
    try:
```

我们在这里为什么要有 'try'？因为有时如果网络出现问题，requests 库会抛出错误。

接下来，我们为 requests 库设置所需的 http 标头：

```
put_headers={"Content-Type": "application/json"}
```

### REQUESTS 库

Python requests 库是使用 HTTP 请求进行 Internet 通信的最有用的库之一。

它的设计旨在让人类与 HTTP 请求交互，而无需暴露请求的复杂性。非常 Pythonic。

requests 库允许你使用 Python 发送 HTTP/1.1 请求。它还允许你使用 Python 访问请求的响应数据。

以下代码将小数点右侧的位数设置为 1，因此由于 HDC1080 的精度，我们不会拥有长串相对无意义的数字：

```
val = temperature
put_body = json.dumps([{"0:0.1f".format(val)}])
```

以下代码以 HTTP 请求的形式将数据实际传输到 Blynk 服务器：

```
r = requests.put(BLYNK_URL+BLYNK_AUTH+"/update/V0", data=put_body,
headers=put_headers)
```

这里我们将任何异常打印到终端屏幕。这也有助于你判断是否错误地设置了 Blynk 身份验证代码：

```
except Exception as e:
    print ("exception in updateBlynk")
    print (e)
    return 0
```

接下来，让我们运行程序：

```
sudo python3 myTemperature.py
```

你将在终端屏幕上看到这种类型的输出：

```
Temperature = 22.6 C
Humidity = 36.8 %
```

```
Updating Blynk
Temperature = 22.5 C
Humidity = 36.6 %
Updating Blynk
```

在手机上的 Blynk 应用右上角点击“运行”键，然后观察数据开始传入。如果几秒钟内没有收到数据，请检查你的身份验证代码，并确保通过点击应用右上角的“开始”按钮启动了应用。

你的结果应类似于图 3-18。

![](img/dcee1ad8be3cf272156328b546ca6285_552_0.png)

图 3-18: MyTemperature 应用的实时视图。

请注意，图表上的实时显示可能看起来有点奇怪，但你的其他显示将开始填充并看起来非常好。

### 后续方向

在本章中，你学习了有关如何在 Raspberry Pi 上将 Python 与现实世界连接的大量知识。我们建议基于你的新专业知识尝试这些其他有趣的事情：

- >> 向你的 Raspberry Pi 添加更多 I2C 传感器。有几百种可供选择。
- >> 尝试向你的 Pi 添加一些数字传感器，例如 PIR 探测器，用于检测 Pi 前方的人类等温暖物体。
- >> 向你的 Pi 添加 I2C 指南针和加速度计。
- >> 构建更大、更复杂的仪表板，并向朋友展示你的项目（是的，你可以通过与朋友共享身份验证代码来实现这一点）。
- >> 添加一个电机来让东西动起来。哦，等等，我们将在下一章中做这个！

## 第 4 章
使用 Python 让事物移动

使用 Python 让事物移动无疑很酷。有了电机，物理计算进入了全新的水平。

机器人、微波炉、冰箱和电动汽车都使用电动机来移动、吹气、泵送冷却剂，并带你以每小时 60 英里的速度去你想去的任何地方。电动机无处不在！

从最简单的角度来看，电动机是一种将电能转换为机械能的机器。在本章中，我们讨论直流（DC）电机。直流电是单一固定电压，例如 9V、5V 或 3.3V。另一方面，交流电（AC）是你从家用插座获得的电流。

有趣的是，电动机消耗了美国生产的电能的一半以上。

### 探索电动机

电动机全靠磁性。所有电机都使用磁铁来产生运动。所有磁铁都有南极和北极。北极对北极、南极对南极会互相排斥，而北极和南极会互相吸引。聪明的人已经想出了如何利用这一事实来创造运动。我们都熟悉永久磁铁，例如你用来在冰箱前面挂东西的那种。然而，你也可以通过在线圈电线周围通电来创建磁铁，从而产生磁场。通过定期反转通过此电磁铁的电流，你可以产生力，进而转化为运动。构建电机的方法有很多，但这是所有电机的基本原理。

在本章中，我们将讨论小型项目和机器人中使用的三种常见电机类型。它们是：

- >> 小型直流电机
- >> 舵机
- >> 步进电机

### 小型直流电机

直流电机有两根线，电源和地。当你供电（例如在电源线上放置 5V）时，电机将开始旋转。反转电源和地线，电机将向相反方向旋转。你通过使用脉冲宽度调制（PWM）来控制直流电机的速度，这是我们在本小书第 1 章中看到的一种用于控制 LED 亮度的技术。如果电源以 50% 的占空比（半开/半关）循环，则电机将以一半的速度旋转。这些直流电机价格低廉，非常适合驱动车轮。有时你会在电机轴上安装一个“编码器”，以便向计算机读取轴转了多远，从而为计算机提供一些有用的反馈。

当你希望某物以每分钟转数（RPM）旋转时，随时使用直流电机，例如风扇或汽车车轮。（参见图 4-1。）

