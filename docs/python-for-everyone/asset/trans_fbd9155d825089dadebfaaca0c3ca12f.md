

## 图形程序中的文本输入

在使用 graphics 模块的程序中，可以像在任何其他 Python 程序中一样读取和验证用户输入。只需在调用 wait 方法之前调用 input 函数。例如，

```
from graphics import GraphicsWindow
from sys import exit
win = GraphicsWindow()
canvas = win.canvas()
x = int(input("Please enter the x coordinate: "))
y = int(input("Please enter the y coordinate: "))
if x < 0 or y < 0:
    exit("Error: x and y must be >= 0.")
canvas.drawOval(x - 5, y - 5, 10, 10)
win.wait()
```

示例 3.2 展示了一个带有输入验证的更复杂的图形应用程序。

### 相交圆

![](img/750b92790cdabe8df976962ba8bc905d_154_0.png)

**问题描述** 开发一个图形程序，绘制两个圆，每个圆由其中心和半径定义，并确定这两个圆是否相交。

给定两个圆，每个圆由一个中心点和半径定义，我们可以确定它们是否相交。

![](img/750b92790cdabe8df976962ba8bc905d_154_1.png)

两个圆可能在一个点相交，在两个点相交，或者在两个圆重合时在无限多个点相交。如果圆不相交，一个圆可能完全包含在另一个圆内，或者两个圆可能完全分离。

你的任务是编写一个图形程序，从用户那里获取两个圆的参数，并在图形窗口中绘制每个圆，并显示一条报告圆是否相交的消息。每个圆应在用户输入其参数并由程序验证后立即绘制。结果消息应水平居中显示在窗口底部，并应为以下之一：

- 两个圆完全分离。
- 一个圆包含在另一个圆内。
- 两个圆在一个点相交。
- 两个圆重合。
- 两个圆在两个点相交。

每个圆的中心应位于图形窗口内，半径应至少为 5 像素。

### 步骤 1 确定从用户提取的数据和适当的输入验证测试。

为了定义和绘制一个圆，用户必须输入中心点的 x 和 y 坐标以及半径。因为圆将使用 graphics 模块在图形窗口中绘制，这些参数必须是整数。

从用户提取的数据必须经过验证，以确保圆在窗口中可见且足够大以供查看。图形窗口的大小可以在创建时指定。

```
WIN_WIDTH = 500
WIN_HEIGHT = 500
win = GraphicsWindow(WIN_WIDTH, WIN_HEIGHT)
```

用于创建窗口的常量变量也可用于验证中心坐标。每组输入所需的验证测试包括

- 如果 x < 0 或 x > WIN_WIDTH 或 y < 0 或 y > WIN_HEIGHT
- 退出程序并指示中心坐标无效。
- 如果半径 < MIN_RADIUS
- 退出程序并指示半径大小无效。

### 步骤 2 绘制圆。

graphics 模块不定义绘制圆的方法。但它确实定义了 drawOval 方法：

```
canvas.drawOval(x, y, width, height)
```

此方法需要包围椭圆的边界框的左上角坐标和尺寸（宽度和高度）。

![](img/750b92790cdabe8df976962ba8bc905d_155_0.png)

要绘制圆，我们对宽度和高度参数使用相同的值。这将是圆的直径。作为提醒，圆的直径是其半径的两倍：

```
diameter = 2 x radius
```

因为用户输入圆中心的 x 和 y 坐标，我们需要计算边界框左上角的坐标。

![](img/750b92790cdabe8df976962ba8bc905d_155_1.png)

这很简单，因为圆中心与边界框顶部或圆中心与边界框左侧之间的距离等于圆的半径。

左侧 - centerX - 半径
顶部 - centerY - 半径

### 步骤 3 确定两个圆是否相交。

要确定两个圆是否相交，我们必须计算两个中心点之间的欧几里得距离

$d = \sqrt{(x_1 - x_0)^2 + (y_1 - y_0)^2}$

并按如下方式将其与两个圆的半径进行比较：

- 如果 d > r0 + r1，两个圆不相交且完全分离。
- 如果 d < |r0 - r1|，两个圆不相交且一个包含在另一个内。
- 如果 d = r0 + r1，两个圆在一个点相交。
- 如果 d = 0 且 r0 = r1，两个圆重合。
- 否则，两个圆在两个点相交。

有了这个解释，数学条件可以轻松转换为算法形式，以选择适当的消息。

```
Set dist to the Euclidean distance between the two center points.
If dist > r0 + r1
    Set message to "The circles are completely separate."
Else If dist < abs(r0 - r1)
    Set message to "One circle is contained within the other."
Else If dist == r0 + r1,
    Set message to "The circles intersect at a single point."
Else if dist == 0 and r0 == r1
    Set message to "The circles are coincident."
Else
    Set message to "The circles intersect at two points."
```

### 步骤 4 确定消息在图形窗口中的绘制位置。

消息必须水平居中显示在图形窗口底部。drawText() 方法在给定点周围绘制居中的文本。对于 y 坐标，距窗口底部 15 像素是一个不错的位置。对于 x 坐标，我们需要窗口水平中心的坐标。由于之前为窗口大小定义了常量变量，指定文本位置相当简单：

```
canvas.drawText(WIN_WIDTH / 2, WIN_HEIGHT - 15)
```

### 步骤 5 在 Python 中实现你的解决方案。

完整的程序如下所示：

# ch03/circles.py

```
##
# Draws and determines if two circles intersect. The parameters of both
# circles are obtained from the user.
#
from graphics import GraphicsWindow
from math import sqrt
from sys import exit
#
# Define constant variables.
MIN_RADIUS = 5
WIN_WIDTH = 500
WIN_HEIGHT = 500

# Create the graphics window and get the canvas.
win = GraphicsWindow(WIN_WIDTH, WIN_HEIGHT)
canvas = win.canvas()

# Obtain the parameters of the first circle.
print("Enter parameters for the first circle:")
x0 = int(input(" x-coord: "))
y0 = int(input(" y-coord: "))
if x0 < 0 or x0 > WIN_WIDTH or y0 < 0 or y0 > WIN_HEIGHT:
    print("Error: the center of the circle must be within the area of the window.")
    exit("Error: the center of the circle must be within the area of the window.")

r0 = int(input(" radius: "))
if r0 < MIN_RADIUS:
    print("Error: the radius must be > ", MIN_RADIUS)
    exit("Error: the radius must be > ", MIN_RADIUS)

# Draw the first circle.
canvas.setOutline("blue")
canvas.drawOval(x0 - r0, y0 - r0, 2 * r0, 2 * r0)

# Obtain the parameters of the second circle.
print("Enter parameters for the second circle:")
x1 = int(input(" x-coord: "))
y1 = int(input(" y-coord: "))
if x1 < 0 or x1 > WIN_WIDTH or y1 < 0 or y1 > WIN_HEIGHT:
    print("Error: the center of the circle must be within the area of the window.")
    exit("Error: the center of the circle must be within the area of the window.")

r1 = int(input(" radius: "))
if r1 < MIN_RADIUS:
    print("Error: the radius must be > ", MIN_RADIUS)
    exit("Error: the radius must be > ", MIN_RADIUS)

# Draw the second circle.
canvas.setOutline("red")
canvas.drawOval(x1 - r1, y1 - r1, 2 * r1, 2 * r1)

# Determine if the two circles intersect and select appropriate message.
dist = sqrt((x1 - x0) ** 2 + (y1 - y0) ** 2)

if dist > r0 + r1:
    message = "The circles are completely separate."
elif dist < abs(r0 - r1):
    message = "One circle is contained within the other."
elif dist == r0 + r1:
    message = "The circles intersect at a single point."
elif dist == 0 and r0 == r1:
    message = "The circles are coincident."
else:
    message = "The circles intersect at two points."

# Display the result at the bottom of the graphics window.
canvas.setOutline("black")
canvas.drawText(WIN_WIDTH // 2, WIN_HEIGHT - 15, message)

# Wait until the user closes the window.
win.wait()
```

