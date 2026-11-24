

### 程序运行

```
Enter your exam answers: acddbcbcac
You missed 4 questions: aXdXcXbXcX
Your score is: 64 percent
```

![](img/750b92790cdabe8df976962ba8bc905d_217_0.png)

- 35. 如何查找字符串中第二个大写字母的位置？
- 36. 如何打印字符串中包含的所有标点符号（?!.,;:）的符号和位置？
- 37. 如果电话号码格式要求右括号后跟一个空格，则第 4.7.3 节的代码需要做哪些更改？
- 38. 设计一个循环来检查字符串，验证它是否包含交替的 "x" 和 "o" 字符序列。
- 39. 如何验证字符串是否包含有效的整数值？

**练习** 现在你可以尝试本章末尾的这些练习：P4.3, P4.10。

## 4.9 应用：随机数与模拟

> 在模拟中，你使用计算机来模拟一项活动。

模拟程序使用计算机来模拟现实世界（或虚构世界）中的一项活动。模拟通常用于预测气候变化、分析交通、选股，以及科学和商业领域中的许多其他应用。在许多模拟中，会使用一个或多个循环来修改系统的状态并观察变化。你将在接下来的章节中看到示例。

### 4.9.1 生成随机数

现实世界中的许多事件很难以绝对精度预测，但我们有时可以非常了解其平均行为。例如，一家商店可能根据经验知道每五分钟会有一位顾客到来。当然，这是一个平均值——顾客并不是每隔五分钟到达一次。为了准确建模客户流量，你需要考虑这种随机波动。那么，如何在计算机中运行这样的模拟呢？

> 你可以通过调用随机数生成器来引入随机性。

Python 库中有一个随机数生成器，它生成看起来完全随机的数字。调用 random() 会产生一个大于等于 0 且小于 1 的随机浮点数。再次调用 random()，你会得到一个不同的数字。random 函数定义在 random 模块中。以下程序调用 random() 十次。

```
ch04/randomtest.py
1 ##
2 # This program prints ten random numbers between 0 and 1.
3 #
4 #
from random import random

for i in range(10) :
    value = random()
    print(value)
```

### 程序运行

```
0.580742512361
0.907222103296
0.102851584902
0.196652864583
0.957267274444
0.439101769744
0.299604096629
0.679313379668
0.903726139666
0.801120553331
```

实际上，这些数字并非完全随机。它们来自长时间不重复的数字序列。这些序列实际上是由相当简单的公式计算得出的；它们的表现就像随机数（参见练习 P4.26）。因此，它们通常被称为伪随机数。

### 4.9.2 模拟掷骰子

在实际应用中，你需要将随机数生成器的输出转换为特定范围。例如，要模拟掷骰子，你需要 1 到 6 之间的随机数。

![](img/750b92790cdabe8df976962ba8bc905d_218_0.png)

Python 提供了一个用于在给定范围内生成随机整数的独立函数。该函数

```
randint(a, b)
```

定义在 random 模块中，返回一个介于 a 和 b 之间（包含边界本身）的随机整数生成器。

以下是一个模拟掷一对骰子的程序：

```
ch04/dice.py

##
# This program simulates tosses of a pair of dice.
#

from random import randint

for i in range(10) :
    # Generate two random numbers between 1 and 6, inclusive.
    d1 = randint(1, 6)
    d2 = randint(1, 6)

    # Print the two values.
    print(d1, d2)
```

### 程序运行

```
1 5
6 4
1 1
4 5
6 4
3 2
4 2
3 5
5 2
4 5
```

### 4.9.3 蒙特卡洛方法

蒙特卡洛方法是一种巧妙的方法，用于寻找无法精确求解问题的近似解。（该方法以著名的蒙特卡洛赌场命名。）以下是一个典型示例。计算 \(\pi\) 的值很困难，但你可以通过以下模拟相当好地近似它。

![](img/750b92790cdabe8df976962ba8bc905d_219_0.png)

模拟向半径为 1 的圆所在正方形内投掷飞镖。这很简单：在 -1 到 1 之间生成随机的 x 和 y 坐标。

如果生成的点位于圆内，我们将其计为命中。当 \(x^2 + y^2 \le 1\) 时就是这种情况。由于我们的投掷完全是随机的，我们预期命中次数 / 尝试次数的比率大约等于圆面积与正方形面积的比率，即 \(\pi / 4\)。因此，我们对 \(\pi\) 的估计值为 \(4 * hits / tries\)。这种方法仅使用简单的算术就能得出 \(\pi\) 的估计值。

![](img/750b92790cdabe8df976962ba8bc905d_219_1.png)

要生成 -1 到 1 之间的随机浮点数值，你可以这样计算：

```
r = random() # 0 <= r < 1
x = -1 + 2 * r # -1 <= x < 1
```

当 r 从 0（包含）变化到 1（不包含）时，x 从 -1 + 2 × 0 = -1（包含）变化到 -1 + 2 × 1 = 1（不包含）。在我们的应用中，x 永远达不到 1 并不重要。满足方程 x = 1 的点位于面积为 0 的直线上。

以下是执行该模拟的程序：

ch04/montecarlo.py

```
1 ##
2 # This program computes an estimate of pi by simulating dart throws onto a square.
3 #
4
5 from random import random
6
7 TRIES = 10000
8
9 hits = 0
10 for i in range(TRIES) :
11
12 # Generate two random numbers between -1 and 1
13 r = random()
14 x = -1 + 2 * r
15 r = random()
16 y = -1 + 2 * r
17
18 # Check whether the point lies in the unit circle
19 if x * x + y * y < 1 :
20 hits = hits + 1
21
22 # The ratio hits / tries is approximately the same as the ratio
23 # circle area / square area = pi / 4.
24 piEstimate = 4.0 * hits / TRIES
25 print("Estimate for pi:", piEstimate)
```

### 程序运行

Estimate for pi: 3.1464

- 40. 如何使用 random 方法模拟抛硬币？
- 41. 如何模拟随机抽取一张扑克牌？
- 42. 为什么 dice.py 的循环体调用 randint(1, 6) 两次？
- 43. 在许多游戏中，你掷一对骰子来得到 2 到 12 之间的值。这种模拟掷一对骰子的方法有什么问题？
  sum = randint(2, 12)
- 44. 如何生成大于等于 0 且小于 100 的随机浮点数？

**练习** 现在你可以尝试本章末尾的这些练习：R4.27, P4.7, P4.25。

## 示例 4.2 靶心

![](img/750b92790cdabe8df976962ba8bc905d_220_0.png)

问题描述 开发一个图形程序，在浅灰色背景上绘制一个带有交替黑白圆环的靶子，中心有一个红色的靶心。靶子中圆环的数量应从用户处获取，但必须在 2 到 10 之间。每个圆环宽 25 像素，靶心的直径应为圆环宽度的两倍。最外层圆环必须为黑色，之后每个圆环在白色和黑色之间交替。最后，图形窗口的大小应基于靶子的大小，最外层圆环距窗口四周各 10 像素。

![](img/750b92790cdabe8df976962ba8bc905d_220_1.png)

### 步骤 1 定义常量变量。

你应该为问题描述中指定的约束和大小定义常量变量。如果需要，这也使得更改这些约束变得容易。

问题描述中指定了几个魔术数字：

```
MIN_NUM_RINGS = 2
MAX_NUM_RINGS = 10
RING_WIDTH = 25
TARGET_OFFSET = 10
```

### 步骤 2 从用户处获取圆环数量。

由于靶子中包含的圆环数量有限制，我们需要验证用户输入。

```
numRings = int(input("Enter # of rings in the target: "))
While number of rings is outside the valid range
Print an error message.
numRings = int(input("Re-enter # of rings in the target: "))
```

### 步骤 3 确定如何绘制圆环。

每个圆环可以绘制为一个填充圆，各个圆相互叠加绘制。内部圆将填充较大圆的中心部分，从而形成圆环效果。

### 步骤 4 确定图形窗口的大小。

窗口的大小基于靶子的大小，即最外层圆环的大小。要确定最外层圆环的半径，可以将所有圆环的宽度和靶心的半径（等于一个圆环的宽度）相加。我们知道圆环的数量和每个圆环的宽度，因此计算如下

```
outer ring radius = (number of rings + 1) x ring width
```

靶子的大小仅仅是最外层圆环的直径，即其半径的 2 倍：

```
target size = 2 x outer ring radius
```

最后，靶子距窗口边框 TARGET_OFFSET 像素。考虑到偏移量和靶子的大小，我们可以这样计算窗口大小：

```
window size = target size + 2 x TARGET_OFFSET
```

### 步骤 5 绘制靶子的圆环。

要绘制靶子的圆环，我们从最外层圆开始，逐层向内绘制。我们可以使用一个基本的 for 循环，为每个圆环迭代一次，并包含以下几个步骤：

- Initialize circle parameters.
- for i in range(numRings) :
- Select circle color.
- Draw the circle.
- Adjust circle parameters.

要选择绘制圆所用的颜色，我们可以根据循环变量 i 的值来决定。因为循环变量从 0 开始，每当循环变量为偶数时就会绘制黑色圆，每当循环变量为奇数时就会绘制白色圆。

```
If i is even
canvas.setColor("black")
Else
canvas.setColor("white")
```

要绘制圆，请使用 drawOval 画布方法，将边界框的宽度和高度都设置为圆的直径。drawOval 方法还需要边界框左上角的位置：

```
canvas.drawOval(x, y, diameter, diameter)
```

每个内部圆的直径将减少 2 倍的圆环宽度，边界框的位置将在两个方向上各向内移动一个圆环宽度。

