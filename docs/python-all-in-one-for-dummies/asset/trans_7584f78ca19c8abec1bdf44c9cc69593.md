

## 什么是 RGB？

RGB 代表红绿蓝，RGB LED 使用三个 LED（红、绿和蓝）来产生多种颜色。RGB 是一种加色模型，以各种方式添加每种颜色来复现一系列颜色。例如，如果您想要红色，请将红色 LED 设置为 100%，绿色和蓝色 LED 设置为 0%。如果您想要白色，请将所有三个 LED 设置为 100%。大多数情况下，100% 开启由 255 表示，0% 为 0。例如，浅粉色为 (R=255, G=204, B=229)。选择 RGB 颜色的一个好网站是 https://www.w3schools.com/colors/colors_rgb.asp。

## rainbowCycle()

rainbowCycle() 调用启动一个彩虹循环，使用所有 12 个可编程 LED 并运行多种颜色。尽管每个单元上只有 RGB LED，但驱动程序通过单独改变每个 LED 的亮度来创建许多不同的颜色。

```
rainbowCycle(wait_ms = 20, iterations = 3)
```

wait_ms 参数设置每次颜色变化之间的延迟（以毫秒为单位）。默认延迟为 20ms。iterations 参数设置在返回前要执行的完整颜色循环次数（每个颜色循环有 256 种不同的颜色）；默认为 3 个循环。

## colorWipe()

colorWipe() 函数将所有 12 个可编程 LED 设置为相同颜色或关闭：

```
colorWipe(color)
```

例如，colorWipe(color(0,0,0)) 将所有 LED 设置为关闭。color 参数指定使用 colorWipe() 函数时要使用的 RGB 值。（有关 color() 函数，请参见本章后面。）

## theaterChaseRainbow()

theaterChaseRainbow() 函数在所有 12 个 LED 上启动一个 40 秒的“追逐 LED”图案：

```
theaterChaseRainbow(wait_ms = 50)
```

wait_ms 参数设置每次移动之间的延迟（以毫秒为单位）。默认值为 50 毫秒。

## setPixelColor()

setPixelColor() 函数将单个可编程 RGB LED（编号从 0 到 11）设置为特定颜色：

```
setPixelColor(pixel, color, brightness)
```

color 参数指定使用 color() 函数要设置的颜色，例如 color(255,255,32)。

brightness 参数设置整个可编程 RGB 字符串的亮度（0–255）。您选择的颜色将按所选最大亮度进行缩放。

## color()

color() 函数是一个辅助函数，将 R、G 和 B 值转换为内部可编程 RGB 驱动程序使用的单个 24 位整数：

```
color(red, green, blue, white = 0)
```

red、green 和 blue 参数是整数，范围从 0（关闭）到 255（完全开启）。white=0 参数用于 RGB 可编程 LED。

## allLEDSoff()

allLEDSoff() 函数关闭机器人上的所有 LED，包括前两个 LED 和 12 个 LED 的字符串：

```
allLEDSoff()
```

## 超声波距离传感器函数

超声波距离传感器通过发送高频声波脉冲，然后计算声波反射回接收器所需的时间来工作。因为我们知道声音的速度，所以可以计算传感器前方的距离。该方法并不完美（我们宁愿使用激光！），但它是一个很好的入门距离传感器。超声波传感器比激光慢，焦点不够准确（焦点是指光束的扩散），这会导致对某些复杂物体的读数不准确。

## fetchUltraDistance()

fetchUltraDistance() 函数对机器人头部的超声波距离传感器进行测量，并以厘米（cm）返回距离：

```
fetchUltraDistance()
```

## 主电机函数

我们机器人上的主电机驱动后轮并移动机器人。电机函数用于指示主电机运行的速度和时长。

## motorForward()

motorForward() 函数以指定速度驱动机器人向前行驶 delay 秒，然后关闭电机：

```
motorForward(speed, delay)
```

speed 参数设置驱动电机接口的 PWM GPIO 引脚的占空比。范围从 0（关闭）到 100（快速）。

delay 参数告诉驱动程序运行电机的时间，以秒为单位。

## motorBackward()

motorBackward() 函数以指定速度驱动机器人向后行驶 delay 秒，然后关闭电机：

```
motorBackward(speed, delay)
```

speed 参数设置驱动电机接口的 PWM GPIO 引脚的占空比。范围从 0（关闭）到 100（快速）。

delay 参数告诉驱动程序运行电机的时间，以秒为单位。

## stopMotor()

stopMotor() 函数立即停止主电机：

```
stopMotor()
```

只有在另一个线程中驱动电机时，此函数才有用。您可以将线程视为与主程序同时运行的另一个完整程序。在本小书的第 4 章中，我们将向您展示如何为机器人构建多线程程序。这种复杂的编程技术对编写机器人代码有一些显著的好处，我们将在该章中探讨。

## 舵机函数

舵机函数控制机器人上的三个舵机：头部转向、头部倾斜和前轮舵机。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_611_0.png)

以下所有舵机函数常量（例如“完全向左”）都定义在 calValues.py 文件中。有关校准值的信息以及如何使用 calibrateServos.py 程序设置它们，请参阅本小书第 2 章。

### headTurnLeft()

headTurnLeft() 函数将机器人头部完全转向左侧：

```
headTurnLeft()
```

### headTurnRight()

headTurnRight() 函数将机器人头部完全转向右侧：

```
headTurnRight()
```

### headTurnMiddle()

headTurnMiddle() 函数将机器人头部转向机器人前方的中间位置：

```
headTurnMiddle()
```

### headTurnPercent()

headTurnPercent() 函数将头部从 0（完全向左）转到 100（完全向右）：

```
headTurnPercent(percent)
```

headTurnPercent() 函数有助于更精确地瞄准头部。同样，“完全向左”和“完全向右”定义在 calValues.py 文件中。有关校准值的信息以及如何使用 calibrateServos.py 程序设置它们，请参阅本小书第 2 章。

percent 参数的值范围为 0 到 100，表示从左到右的线性百分比。请注意，值 50 可能不完全在中间，因为您的舵机可能没有设置在其范围的正中间。

### headTiltDown()

headTiltDown() 函数将机器人头部完全向下倾斜：

```
headTiltDown()
```

### headTiltUp()

headTiltUp() 函数将机器人头部完全向上倾斜：

```
headTiltUp()
```

### headTiltMiddle()

headTiltMiddle() 函数将机器人头部倾斜，使其直接从机器人前方指向外部：

```
headTiltMiddle()
```

### headTiltPercent()

headTiltPercent() 函数将头部从 0（完全向下）转到 100（完全向上）：

```
headTiltPercent(percent)
```

此函数有助于更精确地瞄准头部。同样，“完全向下”和“完全向上”定义在 calValues.py 文件中。有关校准值的信息以及如何使用 calibrateServos.py 程序设置它们，请参阅本小书第 2 章。

percent 参数的值范围为 0 到 100，表示从下到上的线性百分比。请注意，值 50 可能不完全在中间，因为您的舵机可能没有设置在其范围的正中间（由舵机校准过程设置），也因为机器人的构建方式。

### wheelsLeft()

wheelsLeft() 函数将机器人的前轮完全向左转：

```
wheelsLeft()
```

### wheelsRight()

wheelsRight() 函数将机器人的前轮完全向右转：

```
wheelsRight()
```

### wheelsMiddle()

wheelsMiddle() 函数将机器人的前轮转到中间位置：

```
wheelsMiddle()
```

### wheelsPercent()

wheelsPercent() 函数将车轮从 0（完全向左）转到 100（完全向右）：

```
wheelsPercent(percent)
```

此函数有助于更精确地设置机器人前轮的方向。同样，“完全向左”和“完全向右”定义在 calValues.py 文件中。有关校准值的信息以及如何使用 calibrateServos.py 程序设置它们，请参阅本小书第 2 章。

percent 参数的值范围为 0 到 100，表示从左到右的线性百分比。请注意，值 50 可能不完全在中间，因为您的舵机可能没有设置在其范围的正中间（由舵机校准过程设置），也因为机器人的构建方式。

### 通用舵机函数

我们包含了一个通用函数，用于一次性控制所有舵机。调用此函数会将所有舵机移动到中心位置。

### centerAllServos()

centerAllServos() 函数将所有舵机置于其范围的中心位置，如 calValues.py 文件中所定义：

```
centerAllServos()
```

