

## 异常

编写代码时，你自然会遇到一些无法控制的问题。假设你要求用户除以两个数字，而他们试图除以零。这将创建一个错误并中断你的代码。

## 异常对象

与其停止代码的流程，Python 包含异常对象来处理代码中的意外错误。你可以通过创建可能发生异常的条件来应对错误。

### 步骤 1

你可以通过简单地尝试将一个数字除以零来创建异常错误。这将报告 ZeroDivisionError: division by zero 消息，如屏幕截图所示。ZeroDivisionError 部分是异常类，有很多这样的类。

```
Python 3.5.2 (v3.5.2:4def2a2, Oct 14 2015, 17:33:37)
[GCC 4.2.1 (Apple Inc. build 5666) (dot 3)] on darwin
Type "copyright", "credits" or "license()" for more information.
>>> 10/0
Traceback (most recent call last):
  File "<pyshell#0>", line 1, in <module>
    10/0
ZeroDivisionError: division by zero
>>>
```

### 步骤 2

大多数异常在 Python 遇到代码中固有错误时会自动引发。但是，你可以创建自己的异常，这些异常旨在捕获潜在错误并对其做出反应，而不是让代码失败。

- SystemExit
- KeyboardInterrupt
- GeneratorExit
- StopIteration
- StandardError
- ArithmeticError
- FloatingPointError
- OverflowError
- ZeroDivisionError
- AssertionError
- AttributeError
- EnvironmentError
- EOFError
- ImportError
- LookupError
- IndexError
- KeyError
- MemoryError
- NameError
- UnboundLocalError
- ReferenceError
- RuntimeError
- NotImplementedError
- SyntaxError
- IndentationError
- TabError
- SystemError
- TypeError
- ValueError
- Warning
- DeprecationWarning
- PendingDeprecationWarning
- RuntimeWarning
- SyntaxWarning
- UserWarning
- FutureWarning

### 步骤 3

你可以使用 raise 异常函数在 Python 中创建自己的错误处理代码。假设你的代码让你在宇宙中 warp，但过多的 warp 会导致 warp 核心破裂。为了防止游戏因 warp 核心超新星爆炸而退出，你可以创建一个自定义异常：

`raise Exception("warp core breach")`

```
Python 3.5.2 (v3.5.2:4def2a2, Oct 14 2015, 17:33:37)
[GCC 4.2.1 (Apple Inc. build 5666) (dot 3)] on darwin
Type "copyright", "credits" or "license()" for more information.
>>> raise Exception("warp core breach")
Traceback (most recent call last):
  File "<pyshell#1>", line 1, in <module>
    raise Exception("warp core breach")
Exception: warp core breach
>>>
```

### 步骤 4

要捕获代码中的任何错误，你可以将潜在错误包含在 try 块中。该块由 try、except、else 组成，代码保存在 try 中，如果有异常则执行某些操作，否则执行其他操作。

```
import sys
# import your operations here
try:
    pass
except Exception:
    # exception handling do this ---->
    pass
except Exception as e:
    # exception e, exception do this ---->
    pass
else:
    # If there is no exception, then do this ---->
    pass
```

### 步骤 5

例如，使用除以零错误。你可以创建一个异常，使代码能够处理错误而不会因问题导致 Python 退出：

```
try:
    a = int(input("Enter the first number: "))
    b = int(input("Enter the second number: "))
    print(a / b)
except ZeroDivisionError:
    print("You have tried to divide by zero!")
else:
    print("You didn't divide by zero. Well done!")
```

![](img/140ffc487d82ceeb0aea36a604da7885_62_0.png)

### 步骤 6

你可以使用异常来处理各种有用的任务。沿用我们之前教程中的示例，假设你想打开一个文件并向其中写入：

```
try:
    txt = open("/home/pi/Documents/textfile.txt", "r+")
    txt.write("This is a test. Normal service will shortly resume!")
except IOError:
    print("Error: unable to write the file. Check permissions")
else:
    print("Content written to file successfully. Have a nice day.")
    txt.close()
```

![](img/140ffc487d82ceeb0aea36a604da7885_62_2.png)

### 步骤 7

显然，由于文件 textfile.txt 不是以只读方式打开（“r”部分），这行不通。因此，在这种情况下，你使用 IOError 类创建了一个异常，告知用户权限不正确。

![](img/140ffc487d82ceeb0aea36a604da7885_62_4.png)

### 步骤 8

自然，你可以通过将已知的“r”只读实例更改为“w”写入来快速修复问题。这样，将创建文件并写入内容，然后提交更改到文件。最终结果将报告一组不同的情况，在此例中，代码成功执行。

![](img/140ffc487d82ceeb0aea36a604da7885_62_1.png)

### 步骤 9

你也可以使用 finally 块，它在我们的示例中以类似方式工作，但不能与 else 一起使用。要使用步骤 6 中的示例：

```
try:
    txt = open("/home/pi/Documents/textfile.txt", "r+")
    txt.write("This is a test. Normal service will shortly resume!")
except IOError:
    print("Error: unable to write the file. Check permissions")
finally:
    print("Content written to file successfully. Have a nice day.")
    txt.close()
```

![](img/140ffc487d82ceeb0aea36a604da7885_62_3.png)

### 步骤 10

与之前一样，会发生错误，因为你使用了，然后代码将在不在 IDLE Shell 中显示错误的情况下执行。不用说，第一次正确编写异常代码可能有点棘手。不过，多加练习，你就会掌握诀窍。

![](img/140ffc487d82ceeb0aea36a604da7885_62_5.png)

## Python 图形

无论是作为游戏还是程序，在屏幕上处理文本都很棒，但总会有那么一段时间，一点图形表示不会错。Python 3 有多种方式来包含图形，而且它们也出人意料地强大。

### 图形化

你可以绘制简单的图形、线条、正方形等等，也可以使用众多可用的 Python 模块之一，来呈现一些壮观的效果。

### 步骤 1

开始学习的最佳图形模块之一是 Turtle。顾名思义，Turtle 模块基于许多学校使用的海龟机器人，可以编程在地板上的一张大纸上画画。可以使用以下命令导入 Turtle 模块：import turtle

![](img/140ffc487d82ceeb0aea36a604da7885_63_0.png)

### 步骤 2

让我们从绘制一个简单的圆开始。新建文件，然后输入以下代码：

```
import turtle
turtle.circle(50)
turtle.getscreen()._root.mainloop()
```

与往常一样，按 F5 保存代码并执行。现在将打开一个新窗口，'Turtle' 将绘制一个圆。

![](img/140ffc487d82ceeb0aea36a604da7885_63_2.png)

### 步骤 3

命令 turtle.circle(50) 在屏幕上绘制圆，50 是大小。如果你愿意，可以尝试不同的大小，比如 100、150 及更大；你可以绘制圆以外的形状：turtle.circle(50, 180)，其中大小是 50，但你告诉 Python 只绘制圆的 180°。

![](img/140ffc487d82ceeb0aea36a604da7885_63_1.png)

### 步骤 4

圆代码的最后一部分告诉 Python 保持打开，以便用户可以单击关闭。它正在导入 turtle

```
import turtle
print("Drawing a square.")
for t in range(4):
    turtle.forward(100)
    turtle.left(90)
turtle.getscreen()._root.mainloop()
```

你可以看到，我们插入了一个循环来绘制正方形的边。

![](img/140ffc487d82ceeb0aea36a604da7885_63_3.png)

### 步骤 5

你可以向正方形代码添加一行来添加一些颜色：

`turtle.color("red")`

然后你甚至可以通过输入 turtle.shape("turtle") 将字符更改为实际的海龟。你也可以使用命令 turtle.begin_fill() 和 turtle.end_fill() 用所选颜色填充正方形；在此例中，红色轮廓，黄色填充。

![](img/140ffc487d82ceeb0aea36a604da7885_64_0.png)

### 步骤 6

你可以看到，Turtle 模块可以绘制出相当不错的形状，并且随着你开始掌握其工作原理，会变得稍微复杂一些。输入此示例。

```
from turtle import *
color('red', 'yellow')
begin_fill()
while True:
    forward(200)
    left(170)
    if abs(pos()) < 1:
        break
end_fill()
done()
```

![](img/140ffc487d82ceeb0aea36a604da7885_64_2.png)

### 步骤 7

显示图形的另一种方法是使用 Pygame 模块。pygame 有多种方式可以帮助你将图形输出到屏幕，但目前让我们看看如何显示预定义图像。首先打开浏览器并找到一张图像，然后将其保存到保存 Python 代码的文件夹中。

![](img/140ffc487d82ceeb0aea36a604da7885_64_3.png)

### 步骤 8

现在让我们通过导入 pygame 模块来获取代码：

```
import pygame
pygame.init()

img = pygame.image.load("RPi.png")

white = (255, 255, 255)
w = 900
h = 450
screen = pygame.display.set_mode((w, h))
screen.fill(white)
screen.blit(img, (0, 0))
pygame.display.flip()

while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
```

![](img/140ffc487d82ceeb0aea36a604da7885_64_1.png)

### 步骤 9

在上一步中，你导入了 pygame，启动了 pygame 引擎，并要求它导入我们保存的背景颜色图像，保存为 RPi.png。接下来，你定义了窗口大小以显示图像，并根据实际图像尺寸设置背景颜色。最后，你有一个循环来关闭窗口。

```
w = 900
h = 450
screen = pygame.display.set_mode((w, h))
screen.fill((255, 255, 255))
screen.blit(img, (0, 0))
pygame.display.flip()

while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
```

### 步骤 10

按 F5 保存并执行代码，你的图像操作将在新窗口中显示。也看看 pygame 模块中的许多函数。

![](img/140ffc487d82ceeb0aea36a604da7885_64_4.png)

