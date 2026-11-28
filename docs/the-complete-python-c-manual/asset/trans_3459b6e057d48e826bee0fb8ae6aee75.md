

## 异常

编码时，你自然会遇到一些无法控制的问题。假设你要求用户除以两个数字，而他们试图除以零。这会创建一个错误并中断你的代码。

### 异常对象

与其停止代码的流程，Python 包含异常对象，用于处理代码中的意外错误。你可以通过创建可能发生异常的条件来应对错误。

### 步骤 1

你可以通过简单地尝试将一个数字除以零来创建异常错误。这将报告 ZeroDivisionError: 除以零 消息，如屏幕截图所示。ZeroDivisionError 部分是异常类，有很多这样的类。

![](img/b81521b57a17d06e8550659ac0dc5b51_61_0.png)

### 步骤 3

你可以使用 raise 异常函数在 Python 中创建自己的错误处理代码。假设你的代码让你在宇宙中 warp，但过多的 warp 会导致 warp 核心破裂。为了防止游戏因 warp 核心超新星爆炸而退出，你可以创建自定义异常：

```
raise Exception("warp core breach")
```

![](img/b81521b57a17d06e8550659ac0dc5b51_61_1.png)

### 步骤 2

当 Python 遇到代码中本质上错误的内容时，大多数异常会自动引发。但是，你可以创建自己的异常，旨在包含潜在错误并对其做出反应，而不是让代码失败。

![](img/b81521b57a17d06e8550659ac0dc5b51_61_2.png)

### 步骤 4

要捕获代码中的任何错误，你可以将潜在错误封装在 try: 块中。该块包含 try、except、else，代码保存在 try: 中，如果有异常则执行某些操作，否则执行其他操作。

![](img/b81521b57a17d06e8550659ac0dc5b51_61_3.png)

### 步骤 5

例如，使用除以零的错误。你可以创建一个异常，使代码能够处理错误而不会因为问题而导致 Python 退出：

```python
try:
    a=int(input("Enter the first number: "))
    b=int(input("Enter the second number: "))
    print(a/b)
except ZeroDivisionError:
    print("You have tried to divide by zero!")
else:
    print("You didn't divide by zero. Well done!")
```

![](img/b81521b57a17d06e8550659ac0dc5b51_62_0.png)

### 步骤 8

当然，你可以通过将“r”只读实例更改为“w”写入实例来快速修复问题。正如你已经知道的，这将创建文件并写入内容，然后将更改提交到文件。最终结果将报告一组不同的情况，在此例中，代码成功执行。

![](img/b81521b57a17d06e8550659ac0dc5b51_62_1.png)

### 步骤 6

你可以使用异常来处理各种有用的任务。使用我们之前教程中的示例，假设你想打开文件并写入它：

```python
try:
    txt = open("/home/pi/Documents/textfile.txt", "r")
    txt.write("This is a test. Normal service will shortly resume!")
except IOError:
    print("Error: unable to write the file. Check permissions")
else:
    print("Content written to file successfully. Have a nice day.")
    txt.close()
```

![](img/b81521b57a17d06e8550659ac0dc5b51_62_2.png)

### 步骤 9

你还可以使用 finally: 块，其工作方式类似，但不能与 else 一起使用。要使用步骤 6 中的示例：

```python
try:
    txt = open("/home/pi/Documents/textfile.txt", "r")
    try:
        txt.write("This is a test. Normal service will shortly resume!")
    finally:
        print("Content written to file successfully. Have a nice day.")
        txt.close()
except IOError:
    print("Error: unable to write the file. Check permissions")
```

![](img/b81521b57a17d06e8550659ac0dc5b51_62_3.png)

### 步骤 7

显然，这行不通，因为文件 textfile.txt 是以只读方式打开的（“r”部分）。在这种情况下，Python 不会告诉你做错了什么，而是你使用 IOError 类创建了一个异常，告知用户权限不正确。

![](img/b81521b57a17d06e8550659ac0dc5b51_62_4.png)

### 步骤 10

与之前一样，由于你使用了“r”只读权限，将会发生错误。如果将其更改为“w”，则代码将在不显示 IDLE Shell 中错误的情况下执行。不用说，第一次就把异常代码写对可能有点棘手。不过，多加练习，你就会掌握诀窍。

![](img/b81521b57a17d06e8550659ac0dc5b51_62_5.png)

## Python 图形

在屏幕上处理文本（无论是作为游戏还是程序）固然很好，但总会有那么一段时间，一点图形表示也不会错。Python 3 有多种方式可以包含图形，而且出乎意料地强大。

### 进入图形模式

你可以绘制简单的图形、线条、正方形等等，也可以使用众多可用的 Python 模块之一，来呈现一些壮观的效果。

### 步骤 1

开始学习 Python 图形的最佳图形模块之一是 Turtle。顾名思义，Turtle 模块基于许多学校使用的海龟机器人，可以编程在大片地板纸上绘制图案。Turtle 模块可以通过 `import turtle` 导入。

![](img/b81521b57a17d06e8550659ac0dc5b51_63_0.png)

### 步骤 3

命令 `turtle.circle(50)` 在屏幕上绘制圆形，50 为大小。如果你愿意，可以尝试不同的大小，比如 100、150 及更大；你可以通过输入 `turtle.circle(50, 180)` 绘制弧形，其中大小为 50，但你告诉 Python 只绘制圆的 180°。

![](img/b81521b57a17d06e8550659ac0dc5b51_63_1.png)

### 步骤 2

让我们先绘制一个简单的圆形。新建文件，然后输入以下代码：

```
import turtle
turtle.circle(50)
turtle.getscreen()._root.mainloop()
```

像往常一样按 F5 保存代码并执行。现在将打开一个新窗口，‘Turtle’将绘制一个圆形。

![](img/b81521b57a17d06e8550659ac0dc5b51_63_2.png)

### 步骤 4

圆形代码的最后部分告诉 Python 保持打开状态，以便用户可以单击关闭。现在，让我们制作一个正方形：

```
import turtle
print("Drawing a square...")
for t in range(4):
    turtle.forward(100)
    turtle.left(90)
turtle.getscreen()._root.mainloop()
```

你可以看到，我们插入了一个循环来绘制正方形的边。

![](img/b81521b57a17d06e8550659ac0dc5b51_63_3.png)

### 步骤 5

你可以向正方形代码添加一行来添加颜色：

```
turtle.color("Red")
```

然后你甚至可以通过输入以下内容将字符更改为实际的海龟：

```
turtle.shape("turtle")
```

你还可以使用命令 turtle.begin_fill() 和 turtle.end_fill() 将所选颜色填充到正方形中；此例中为红色轮廓，黄色填充。

![](img/b81521b57a17d06e8550659ac0dc5b51_64_0.png)

### 步骤 6

你可以看到，Turtle 模块可以绘制相当不错的形状，并且随着你开始掌握其工作原理，会变得稍微复杂一些。输入此示例：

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

这是一种不同的方法，但非常有效。

![](img/b81521b57a17d06e8550659ac0dc5b51_64_1.png)

![](img/b81521b57a17d06e8550659ac0dc5b51_64_2.png)

### 步骤 7

显示图形的另一种方法是使用 Pygame 模块。pygame 有多种方式可以帮助你将图形输出到屏幕，但目前让我们看看如何显示预定义图像。首先打开浏览器并找到一张图像，然后将其保存到保存 Python 代码的文件夹中。

![](img/b81521b57a17d06e8550659ac0dc5b51_64_3.png)

### 步骤 8

现在让我们通过导入 pygame 模块来获取代码：

```python
import pygame
pygame.init()
img = pygame.image.load("RPi.png")
white = (255, 255, 255)
w = 900
h = 450
screen = pygame.display.set_mode((w, h))
screen.fill((white))
screen.blit(img,(0,0))
pygame.display.flip()
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
```

![](img/b81521b57a17d06e8550659ac0dc5b51_64_4.png)

### 步骤 9

在上一步中，你导入了 pygame，启动了 pygame 引擎，并要求它导入我们保存的树莓派徽标图像，保存为 RPi.png。接下来，你定义了显示图像的窗口背景颜色和窗口大小，与实际图像尺寸一致。最后，你有一个循环来关闭窗口。

```python
w = 900
h = 450
screen = pygame.display.set_mode((w, h))
screen.fill((white))
screen.blit(img,(0,0))
pygame.display.flip()
while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
```

### 步骤 10

像之前一样按 F5 保存并执行代码，你的图像将在新窗口中显示。随意尝试颜色、大小等，并花时间查看 pygame 模块中的众多函数。

![](img/b81521b57a17d06e8550659ac0dc5b51_64_5.png)

