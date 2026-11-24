

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_547_0.png)

图 4-2 使用步进电机的太阳能跟踪太阳能电池板。

步进电机用于缓慢、精确的旋转。3D 打印机是步进电机应用的一个绝佳示例。

接下来，我们将展示如何使用 Python 结合 GPIO（通用输入/输出）引脚和 I2C 控制器来控制这三种电机，这过程一定很有趣。

## 控制直流电机

树莓派可以通过多种方式驱动直流电机。几十种机器人控制器和电机控制器板都适用于本项目。我们使用的是一块 I2C 控制的板子（与上一章的项目相关联），它让我们能够控制两个电机、各自的方向以及各自的速度。非常酷。

以下是零件清单：

- **Pi2Grover Grove 接口板：** 在“https://shop.switchdoc.com”购买此产品
- **Grove I2C 电机驱动板：** www.seedstudio.com/Grove-I2C-Motor-Driver-L298P-p-4534.html 有售（附带 Grove 电缆）
- **两个小型直流电机：** 前往 www.adafruit.com/product/711

有关 Pi2Grover 板的更多信息，请参阅本小书的第 1–3 章。以下部分将花些时间介绍 Grove I2C 电机驱动板，因为它控制电机的方式很独特。

### Grove I2C 电机驱动板

如图 4-3 所示，Grove I2C 电机驱动板可以同时驱动两个电机，全部由树莓派的 I2C 总线控制。I2C 电机驱动板处理控制直流电机的所有复杂性，同时通过 Python 程序提供一种简单的电机控制方式。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_548_0.png)

图 4-3：Grove I2C 电机驱动板。

安培（通常缩写为 A）是衡量导线中流动电量大小的单位（这种流动也称为电流）。Grove I2C 驱动板每个电机可驱动高达 2A，但我们使用的电机远小于此。它通常可处理 6V 至 15V 的电机，但同样，我们使用的是小型电机，因此直接使用树莓派电源。如果您使用的是更大的电机或想要使用外部电源，仍然可以使用此板子。

图 4-4 显示了 I2C 电机驱动板上的元件。请注意，该板上还有一台小型计算机，即 Atmega 8L，它模拟 I2C 接口，处理来自树莓派的命令，然后控制电机——所有这些同时进行。这又是一个例子，说明即使是小型计算机的板子上也有小型计算机。计算机无处不在！

您可以看到板子左侧的两个电机连接。板上的 LED 指示灯显示板子当前正在控制和供电的内容。图 4-5 显示了 Adafruit 直流电机。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_549_0.png)

图 4-4：I2C 驱动板的标注图。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_549_1.png)

图 4-5：Adafruit 直流电机。

是时候接线电机和电机控制器并启动我们的引擎了！在执行以下步骤之前，请先关闭树莓派并断开电源：

- 1. 松开 I2C 电机控制器板末端的两组螺丝端子，将电机导线的裸露端（见图 4-6）插入孔中。

请注意，对于直流电机，哪种颜色的导线插入哪个螺丝孔无关紧要。如果交换导线，电机只会向相反方向旋转。在接线两个电机时，只需将颜色对应到各一侧即可。我们给导线增加了一些长度，但这属于可选操作。图 4-7 显示了安装在 Grove I2C 电机驱动板上的电机。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_550_0.png)

图 4-6：I2C 电机驱动板螺丝端子中的导线。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_550_1.png)

图 4-7：安装在电机驱动板上的电机。

- 2. 检查跳线是否已就位于板上（请参阅图 4-4）。

图中该跳线称为“外部 MCS 选择器输出”。出厂时即是这样配置的，但请务必确认。如果未安装跳线，板子按接线方式将无法工作。

- 3. 将 Grove 电缆一端插入 Grove I2C 电机驱动板上的 Grove 连接器，另一端插入 Pi2Grover 板上的 I2C Grove 连接器。

现在，为树莓派通电，以便开始编写 Python 代码！通电后，Grove I2C 电机驱动板上的所有五个 LED 应该都亮起。如果没有，请再次关闭树莓派并检查接线。

### Python 直流电机软件

直流电机常用于机器人车轮，因此“正转”和“反转”这两个词应该能让您在后续构建机器人汽车时产生一些想法。

如果您读过本小书的第 2 和第 3 章，那么我们用于 Python 直流电机实验的软件应该会很熟悉，因为它与那些章节中涉及的 I2C 项目软件类似。

使用 Python 库是编写 Python 应用程序时提高生产力的关键。我们使用 SDL_Pi_GroveI2CMotorDrive，可在 https://github.com/switchdoclabs 上获取。

如果接线后您的 I2C 电机驱动板和电机没有反应，请尝试按下 I2C 电机驱动板上的 Reset 按钮。（该按钮位于图 4-4 的右下角。）图 4-8 显示了组装好的电机和 I2C 电机驱动板。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_551_0.png)

图 4-8：直流电机设置。

要设置软件，请执行以下步骤：

- 1. 在主目录中通过输入以下内容创建一个目录：

```
cd
mkdir dcMotor
cd dcMotor
```

现在您已位于 dcMotor 目录中。

- 2. 在 Raspberry Pi 上使用终端面板中的以下命令克隆库，以安装 SDL_Pi_GroveI2CMotorDrive Python3 库：

```
git clone https://github.com/switchdoclabs/SDL_Pi_GroveI2CMotorDrive.git
```

git `clone` 命令会克隆位于该地址的 git 仓库，并将其复制到您的树莓派上。如果在终端面板中输入 `ls`，您将看到以下输出：

```
pi@RPi3-60:~ /dcMotor $ ls
SDL_Pi_GroveI2CMotorDrive
```

- 3. 使用 nano（或您喜欢的文本编辑器），创建一个名为 dcMotorTest.py 的文件并输入以下代码：

```
import sys
sys.path.append("./SDL_Pi_GroveI2CMotorDrive")

import SDL_Pi_GroveI2CMotorDrive
import time

#0b1010 defines the output polarity
#10 means the M+ is "positive" while the M- is "negative"
MOTOR_FORWARD = 0b1010
MOTOR_BACKWARD = 0b0101

try:
    m = SDL_Pi_GroveI2CMotorDrive.motor_drive()

    #FORWARD
    print("Forward")
    #defines the speed of motor 1 and motor 2;
    m.MotorSpeedSetAB(100,100)
    m.MotorDirectionSet(MOTOR_FORWARD)
    time.sleep(2)

    #BACK
    print("Back")
    m.MotorSpeedSetAB(100, 100)
    #0b101 Rotating in the opposite direction
    m.MotorDirectionSet(MOTOR_BACKWARD)
    time.sleep(2)

    #STOP
    print("Stop")
    m.MotorSpeedSetAB(0, 0)
    time.sleep(1)

    #increase speed
    for i in range(100):
        print("Speed:", i)
        m.MotorSpeedSetAB(i, i)
        time.sleep(.02)
    print("Stop")
    m.MotorSpeedSetAB(0, 0)

except IOError:
    print("Unable to find the I2C motor drive")
    print("Hit Reset Button on I2C Motor Drive and Try Again")
```

该程序让两个电机全速正转（100），全速反转，停止电机，以慢速反转并逐渐加速到全速，然后再次停止电机。

该软件的关键在于对 SDL_Pi_GroveI2CMotorDrive 库的调用。该库支持以下函数：

- MotorSpeedSetAB(MotorSpeedA, MotorSpeedB)：此函数设置 A 电机（M1）和 B 电机（M2）的电机速度。电机速度范围为 0-100。
- MotorDirectionSet(Direction)：此函数通过使用程序中设置的常量（即 MOTOR_FORWARD = 0b1010 和 MOTOR_BACKWARD = 0b0101）来控制电机是正转还是反转。

SDL_Pi_GroveI2CMotorDrive 库使用 smbus 库，这是众多可用的 I2C Python 库之一。例如，在 smbus 库中，您发送

