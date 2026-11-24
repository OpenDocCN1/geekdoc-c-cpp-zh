

向 I2C 板发送块写命令，包含 I2C 地址、一个命令字节，然后是参数。以下是设置电机方向的 I2C smbus 调用：

```
#Set motor direction
def MotorDirection(self,Direction):
    bus.write_i2c_block_data(self.I2CMotorDriveAdd, self.DirectionSet,
    [Direction,0])
    time.sleep(.02)
```

是时候运行直流电机了。在终端窗格中输入以下内容：

```
sudo python3 testMotor.py
```

你会看到 LED 灯变化，电机按照你在 Python 中编程的序列运行，这就是你的回报。你应该能够轻松地从这个示例中制作自己的序列。

> 这些电机在运行时都从 Raspberry Pi 获取电源，因此在准备进入下一节之前，请先关闭 Pi，然后断开直流电机的连接。

## 运行伺服电机

伺服电机与直流电机截然不同。伺服电机内部包含一个直流电机，但它还有一个控制电路，允许你将直流电机移动并保持在特定位置。伺服电机非常适合机器人手臂，因为你希望手臂移动到特定位置；但对于需要圆周运动的应用（例如机器人上的轮子），则不太适合。你可以以比步进电机（尤其是廉价步进电机）快得多的速度旋转直流电机。

你通过使用脉冲宽度调制（PWM）来控制伺服电机。虽然你可以购买在计算机控制下执行 PWM（并支持更大的伺服电机！）的板子，但对于这个小型伺服电机，我们使用的是 Raspberry Pi 通用输入输出（GPIO）引脚的内置 PWM 功能。

以下是零件清单：

- Pi2Grover Grove 接口板：在 Tindie.com 购买此产品（https://www.tindie.com/products/switchdoc/pi2grover-raspberry-pi-to-grove-connector/）。
- SG90 微型伺服电机：尝试 www.ebay.com 或 Amazon.com。这些电机价格低廉，因此你可能最终需要花不到 10 美元购买两个或更多。
- 一包 Grove 公对公跳线：你需要 Grove-4-pin-pin-to-Grove 转换线，可在 https://www.seeedstudio.com/Grove-4-pin-Male-Jumper-to-Grove-4-pin-Conversion-Cable-5-PCs-per-Pack.html 获得。

我们在本小书的第 1、2 和 3 章中介绍了 Pi2Grover。

如图 4-9 所示的 SG90 微型伺服电机是一种小型、廉价的伺服电机，可从多种渠道获得。它每个方向可转动约 90 度，总共 180 度。其工作电压为 3.0V 至 7.0V，最大电流消耗约为 40mA（40 毫安；1 毫安是 1/1000 安培电流），因此 Raspberry Pi 上的 5V 可以轻松驱动此伺服电机。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_555_0.png)

图 4-9 带有导线的 SG90 微型伺服电机。

大多数伺服电机（包括 SG90）都有三根控制导线：

- 黄色：PWM 控制信号
- 红色：电源（在本例中为 5V）
- 棕色：地

## Raspberry Pi 能向 5V 引脚供给多少电流？

你是否在想 Raspberry Pi 4B 能向 5V 引脚供给多少电流？不幸的是，这个问题没有简单的答案，因为它取决于连接到 Raspberry Pi 4B 的设备以及你使用的 USB 电源类型。作为一般经验，250mA 是一个不错的数值，但如果你有一个功率强大的 5V USB 电源（例如 2.5A），可以供给更高的电流，最高可达 1000mA 或更多。Raspberry Pi 4B 在 5V 电源上有一个 2.5A 保险丝。该保险丝是可复位的，所以如果它跳闸，只需让它冷却下来，它就会恢复正常工作。

你使用如图 4-10 所示的 Grove 公对公跳线，将伺服电机上的三个引脚连接到 Grove 接口。然后，你可以将线缆的 Grove 端插入 Raspberry Pi Pi2Grover 板。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_556_0.png)

图 4-10：Grove 公对公跳线。

现在你可以连接导线，让伺服电机动起来！

1. 关闭 Raspberry Pi 并移除电源。
2. 将 Grove 跳线的一端插入 SG90 伺服电机（见图 4-11），并按照即将出现的表 4-1 中的接线图进行操作。
   仔细检查接线。如果反接这些导线，可能会损坏你的 Pi 和电机。
3. 将 Grove 跳线的另一端插入标记为 D4/D5 的 Pi2Grover Grove 接口。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_557_0.png)

图 4-11：正确接线的伺服电机连接到跳线。

4. 用一块绝缘胶带或蓝色胶带覆盖 Grove 跳线上未使用的裸露白色引脚，以防止其短路到其他东西。

5. 将附带的摇臂之一安装在伺服电机齿轮上，以便更容易观察其运动范围，如图 4-12 所示。

现在你可以查看 Python 软件了。

## 表 4-1 伺服电机到跳线的接线

| SG90 伺服电机 | Grove 跳线 | 功能 |
|---|---|---|
| 黄色导线 | 黄色导线 | PWM 信号 |
| 红色导线 | 红色导线 | 电源 |
| 棕色导线 | 黑色导线 | 地 |

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_557_1.png)

图 4-12：完全连接的 Pi 和伺服电机。

## Python 伺服软件

要控制伺服电机，我们并没有使用更高级别的伺服库（Python 中有很多适用于 Raspberry Pi 的此类库）。相反，我们使用 GPIO 和 RPi GPIO 内置库的 PWM 功能。好吧，好吧。我们确实在使用一个库（RPi.GPIO），但我们没有像平时那样添加多层应用程序编程接口（API）调用。我们直接与 GPIO 引脚打交道。请按照以下步骤操作：

1. 在主目录中创建一个目录，输入以下内容：

```
cd
mkdir Servo
cd Servo
```

2. 使用 nano（或其他文本编辑器）创建一个名为 servoTest.py 的文件，并输入以下 Python 代码：

```
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)
ServoPin = 4

GPIO.setup(ServoPin, GPIO.OUT)

p = GPIO.PWM(ServoPin, 50)
p.start(7.5)

try:
    while True:
        p.ChangeDutyCycle(7.5) # turn towards 90 degree
        print ("90 degrees")
        time.sleep(1) # sleep 1 second
        print ("0 degrees")
        p.ChangeDutyCycle(2.5) # turn towards 0 degree
        time.sleep(1) # sleep 1 second
        print ("180 degrees")
        p.ChangeDutyCycle(12.5) # turn towards 180 degree
        time.sleep(1) # sleep 1 second
except KeyboardInterrupt:
    p.stop()
    GPIO.cleanup()
```

### 代码拆解

本节将逐行讲解代码，以帮助你理解其功能。以下代码将引脚编号设置为 Pi2Grover 板上的 D4/5 Grove 接口：

```
import RPi.GPIO as GPIO
import time

GPIO.setmode(GPIO.BCM)
ServoPin = 4
```

接下来，我们使用 GPIO.OUT 将 GPIO 引脚设置为输出：

```
GPIO.setup(ServoPin, GPIO.OUT)
```

此命令将对象 p 设置为以 50Hz 频率作用于 ServoPin（4）：

```
p = GPIO.PWM(ServoPin, 50)
```

不同的 PWM 值会使电机在其运动范围的一端到另一端之间移动。对于我们的电机，我们通过实验发现，占空比 2.5% 将电机移动到 0 度的起始位置，7.5% 将电机定位在 90 度，12.5% 将电机移动到 180 度的极限位置。这些值对大多数小型伺服电机都类似。有关伺服电机的良好初学者教程，请访问 www.raspberrypi.com/news/ how-to-use-a-servo-motor-with-raspberry-pi/。

```
p.start(7.5)
```

以下代码中用于移动伺服电机的数值由伺服类型决定。对于我们的伺服电机，我们使用 7.5、2.5 和 12.5 这些值：

```
while True:
    p.ChangeDutyCycle(7.5) # turn towards 90 degree
    print ("90 degrees")
    time.sleep(1) # sleep 1 second
    print ("0 degrees")
    p.ChangeDutyCycle(2.5) # turn towards 0 degree
    time.sleep(1) # sleep 1 second
    print ("180 degrees")
    p.ChangeDutyCycle(12.5) # turn towards 180 degree
    time.sleep(1) # sleep 1 second
```

请注意，我们将整个程序体放在了 try: except: 子句中？现在，当你按 Ctrl-C 退出程序时，它将关闭伺服电机并

