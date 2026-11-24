

地址 0x48 是 Grove 四通道、16 位 ADC 板。如果你看不到这个，
请返回并检查你的接线。

现在你将通过运行一个简单的 Python 程序来测试设置。

首先为程序创建一个新目录：

```
cd
mkdir oxygenProject
cd oxygenProject
git clone https://github.com/switchdoclabs/SDL_Pi_Grove4Ch16BitADC
```

然后在终端窗口中使用 nano 将以下代码输入到名为 senseOxygen.py 的文件中：

```
import time, sys

sys.path.append('/SDL_Pi_Grove4Ch16BitADC/SDL_Adafruit_ADS1x15')

import SDL_Adafruit_ADS1x15

ADS1115 = 0x01    # 16-bit ADC

# Select the gain
gain = 6144 # +/- 6.144V

# Select the sample rate
sps = 250 # 250 Samples per second

# Initialize the ADC using the default mode (use default I2C address)
adc = SDL_Adafruit_ADS1x15.ADS1x15(ic=ADS1115)
datafile = open("oxygenData.csv", "w")

totalSeconds = 0
while (1):
    # Read oxygen channel in single-ended mode using the settings above
    print ("------readADC-----")
    voltsCh0 = adc.readADCSingleEnded(1, gain, sps) / 1000
    rawCh1 = adc.readRaw(1, gain, sps)

    # O2 Sensor
    sensorVoltage = voltsCh0 * (5.0/6.144)
    AMP = 121
    K_O2 = 7.43
    sensorVoltage = sensorVoltage/AMP*10000.0
    Value_O2 = sensorVoltage/K_O2 - 1.05

    print ("Channel 1 = %6fV raw=0x%04X O2 Percent=%2.2f" % (voltsCh0, rawCh1, Value_O2))
    print ("-----------------------------------")

    datafile.write("%d, %2.2f\n" % (totalSeconds, Value_O2))
    totalSeconds = totalSeconds + 1
    datafile.flush()
    time.sleep(1.0)
```

使用完氧气传感器后，请务必将其放回附带的带盖容器中并密封顶部。湿度会随时间破坏传感器。（我们过去已经毁坏过这些传感器。）

运行程序时，结果如下：

```
Channel 1 = 2.436575V raw=0x32C2 O2 Percent: 22.85
-----------------------------------
Channel 1 = 2.436575V raw=0x32C2 O2 Percent: 22.85
-----------------------------------
Channel 1 = 2.436575V raw=0x32C2 O2 Percent: 22.85
-----------------------------------
Channel 1 = 2.436575V raw=0x32C2 O2 Percent: 22.85
-----------------------------------
Channel 1 = 2.436575V raw=0x32C2 O2 Percent: 22.85
-----------------------------------
Channel 1 = 2.436575V raw=0x32C2 O2 Percent: 22.85
-----------------------------------
```

## 代码分解

在这些语句中，我们为 ADC 模块设置参数：

```
import time, sys

sys.path.append('./SDL_Pi_Grove4Ch16BitADC/SDL_Adafruit_ADS1x15')

import SDL_Adafruit_ADS1x15

# Normal Imports. Notice the path goes to the subdirectory in your directory.

ADS1115 = 0x01    # 16-bit ADC

# Select the gain
gain = 6144 # +/- 6.144V

# Select the sample rate
sps = 250 # 250 samples per second
```

然后我们打开文本文件来存储数据，以便日后可以使用 Excel 或其他方法绘图：

```
# Initialize the ADC using the default mode (use default I2C address)
adc = SDL_Adafruit_ADS1x15.ADS1x15(ic=ADS1115)

dataFile = open("oxygenData.csv", "w")
```

从 ADC 读取数据。伏特和原始数据（原始数据仅供参考）：

```
totalSeconds = 0
while (1):
    # Read oxygen channel in single-ended mode using the settings above
    print("....................")
    voltsCh1 = adc.readADCSingleEnded(1, gain, sps) / 1000
    rawCh1 = adc.readRaw(1, gain, sps)
```

以下是来自 O2 传感器规格说明，说明如何根据 ADC 的电压计算 O2 百分比：

```
# O2 Sensor
sensorVoltage = voltsCh1 * (5.0/6.144)
AMP = 121
K_O2 = 7.43
sensorVoltage = sensorVoltage/AMP*10000.0
Value_O2 = sensorVoltage/K_O2 - 1.05
```

在此处将数据写入文件：

```
print ("Channel 1 = %6fV raw=0x%04X O2 Percent=%2.2f" % (voltsCh1, rawCh1, Value_O2))
print ("------------------------------------------")
datafile.write("%d,%2.2f\n" % (totalSeconds, Value_O2))
```

我们刷新文件以确保最后一个值被写入文件。你最终将使用 Ctrl-C 终止此程序：

```
totalSeconds = totalSeconds + 1
datafile.flush()
```

现在你已构建好所有软件，取出蜡烛，将其放在装有氧气传感器的碗下，启动程序并点燃蜡烛。（参见图 3-8。）过一会儿，火焰会熄灭。使用 Ctrl-C 停止程序，查看并绘制你的数据。（参见图 3-9。）

```
time.sleep(1.0)
```

![](img/dcee1ad8be3cf272156328b546ca6285_541_0.png)

图 3-8：我们的 O2 实验开始。

查看数据，我们确定初始氧气含量约为 21%，蜡烛在约 15.8% 的氧气含量时熄灭，下降了约 25%。这低于预期的 30% 氧气水平下降。

差异？我们猜测是传感器精度和蜡烛类型共同造成的。还有一点需要注意：蜡烛熄灭后立即查看图表。你可以看到密封不完美，因为氧气开始回升。

![](img/dcee1ad8be3cf272156328b546ca6285_542_0.png)

## 使用 Blynk 和 Python 在手机上构建仪表板

开车时，关于车速、剩余燃油以及其他汽车信息的所有内容都显示在仪表板上。我们将向你展示如何构建一个简单的仪表板，以便你在智能手机上查看项目数据。为了说明如何操作，我们将使用免费应用 Blynk（小型智能手机免费；为构建更多控件获取更多能量需收取少量费用。该应用可在各种应用商店中找到，适用于 Android 和 iPhone。我们将使用 iPhone 来演示用法，但 Android 手机上的用法基本相同。）

## HDC1080 温湿度传感器再探

本章前面，你使用树莓派构建了一个温湿度感应项目。现在拿出该项目，让我们为其编写更多软件，将其连接到 Blynk 并在设备上显示我们的数值。图 3-10 展示了我们的仪表板外观。

![](img/dcee1ad8be3cf272156328b546ca6285_543_0.png)

图 3-10：MyTemperature 仪表板。

## 其他仪表板

Blynk 绝非唯一的互联网仪表板。你还可以查看：

- Freeboard
- XOBXOB
- Adafruit IO
- ThinkSpeak
- IBM Cloud
- Initialstate

它们各有优势和劣势。它们都提供某种免费选项，但会定期变化。

## 如何添加 Blynk 仪表板

首先，我们将向你展示如何设置 Blynk 应用。此操作在 iPhone 上进行，但在 Android 手机上使用非常相似。而且 Python 代码在两种情况下完全相同！

1. 在手机上安装 Blynk 应用。（参见图 3-11。）

![](img/dcee1ad8be3cf272156328b546ca6285_544_0.png)

图 3-11：App Store 中的 Blynk。

2. 打开 Blynk 应用并创建账户。（参见图 3-12。）

你需要提供账户和电子邮件地址，但这不会收取任何费用。

3. 点击按钮扫描 QR 码（参见图 3-13）。

4. 扫描图 3-14 中显示的 QR 码。

5. 你现在将在屏幕上看到 MyTemperature 应用。（参见图 3-15。）

![](img/dcee1ad8be3cf272156328b546ca6285_545_0.png)

图 3-12：创建 Blynk 账户。

![](img/dcee1ad8be3cf272156328b546ca6285_545_1.png)

图 3-13：点击获取 QR 码。

![](img/dcee1ad8be3cf272156328b546ca6285_546_0.png)

图 3-14：在 Blynk 中生成 myTemperature 应用的 QR 码。

![](img/dcee1ad8be3cf272156328b546ca6285_546_1.png)

图 3-15：MyTemperature 应用。

6. 点击项目中间选择项目。然后点击指示按钮进入项目设置。

注意：现在将身份验证令牌（AUTH TOKEN）复制并粘贴到发给自己的电子邮件或其他安全文档中，因为我们将在下一节将其放入 Python temperatureTest.py 程序文件中。图 3-16 显示了 Blynk 应用的初始屏幕。图 3-17 显示了身份验证代码。你现在已加载 myTemperature 应用。

你已完成 Blynk myTemperature 应用安装。现在让我们修改软件以支持 Blynk 应用。

