

### 步骤 5

让我们看看能否让球在窗口中弹跳，直到你关闭程序。

```
xa = 5
ya = 10
while True:
    canvas.move(ball1,xa,ya)
    pos=canvas.coords(ball1)
    if pos[3] >=600 or pos[1] <=0:
        ya = -ya
    if pos[2] >=800 or pos[0] <=0:
        xa = -xa
    gui.update()
    time.sleep(.025)
```

### 步骤 6

删除你在第 2 步中输入的代码，并将第 5 步中的代码插入到其位置；同样，位于 ball1 = canvas.create_oval(5,5,60,60, fill='red') 和 gui.mainloop() 行之间。保存代码并正常运行。如果你输入的代码正确，则会看到红球在窗口边缘弹跳，直到你关闭程序。

### 步骤 7

弹跳动画在 While True 循环中进行。首先，在循环之前我们有 xa 和 ya 的值，分别为 5 和 10。pos=canvas.coords(ball1) 行获取球在窗口中的位置值。当它到达窗口的边界（800 或 600）时，会将值设为负数；从而在屏幕上移动球。

![](img/e4c13757d4e90165bf028d9da386af01_82_0.png)

### 步骤 8

然而，Pygame 是一个用于制作高级动画的更好模块。首先，创建一个新文件并输入：

```
import pygame
from random import randrange
MAX_STARS = 250
STAR_SPEED = 2
def init_stars(screen):
    """ Create the starfield """
    global stars
    stars = []
    for i in range(MAX_STARS):
        # A star is represented as a list with this format: [X,Y]
        star = [randrange(0,screen.get_width() - 1),
                randrange(0,screen.get_height() - 1)]
        stars.append(star)
def move_and_draw_stars(screen):
    """ Move and draw the stars """
    global stars
    for star in stars:
        star[1] += STAR_SPEED
        if star[1] >= screen.get_height():
            star[1] = 0
            star[0] = randrange(0,639)
        screen.set_at(star,(255,255,255))
```

### 步骤 9

现在添加以下内容：

```
def main():
     pygame.init()
     screen = pygame.display.set_mode((640,480))
     pygame.display.set_caption("Starfield Simulation")
     clock = pygame.time.Clock()
     init_stars(screen)
     while True:
         # Lock the framerate at 50 FPS
         clock.tick(50)
         # Handle events
         for event in pygame.event.get():
             if event.type == pygame.QUIT:
                 return
         screen.fill((0,0,0))
         move_and_draw_stars(screen)
         pygame.display.flip()
if __name__ == "__main__":
     main()
```

![](img/e4c13757d4e90165bf028d9da386af01_82_1.png)

### 步骤 10

保存并运行代码。你会同意，模拟的星空代码看起来非常出色。想象一下，这可能是某个游戏代码的开端，甚至是演示文稿的开始？使用 Pygame 和 Tkinter 的组合，你的 Python 动画将看起来非常精彩。

![](img/e4c13757d4e90165bf028d9da386af01_82_2.png)

## 创建你自己的模块

如果将大型程序拆分为较小的部分，并按需导入所需部分作为模块，则大型程序会更易于管理。学习如何构建自己的模块也能更容易地理解它们的工作原理。

### 构建模块

模块是包含代码的 Python 文件，使用 .py 扩展名保存。然后使用熟悉的 import 命令将它们导入 Python。

### 步骤 1

让我们先创建一组基本数学函数。将数字乘以 2、3，或者对数字进行平方或乘幂（power）。在 IDLE 中创建一个新文件并输入：

```
def timestwo(x):
    return x * 2
def timesthree(x):
    return x * 3
def square(x):
    return x * x
def power(x,y):
    return x ** y
```

![](img/e4c13757d4e90165bf028d9da386af01_83_0.png)

### 步骤 2

在上述代码下方，输入用于调用代码的函数：

```
print (timestwo(2))
print (timesthree(3))
print (square(4))
print (power(5,3))
```

将程序另存为 basic_math.py 并执行它以获取结果。

![](img/e4c13757d4e90165bf028d9da386af01_83_1.png)

### 步骤 3

现在，你将把函数定义从程序中移出到一个单独的文件中。选中函数定义，然后选择“编辑” > “剪切”。选择“文件” > “新文件”，并在新窗口中使用“编辑” > “粘贴”。现在你有两个单独的文件，一个包含函数定义，另一个包含函数调用。

![](img/e4c13757d4e90165bf028d9da386af01_83_2.png)

### 步骤 4

如果你现在再次尝试执行 basic_math.py 代码，将显示错误“NameError: name 'timestwo' is not defined”。这是因为代码不再能访问函数定义。

![](img/e4c13757d4e90165bf028d9da386af01_83_3.png)

### 步骤 5

返回到包含函数定义的新建窗口，然后单击“文件” > “另存为”。将此文件命名为 minimath.py，并将其保存到与原始 basic_math.py 程序相同的位置。现在关闭 minimath.py 窗口，使 basic_math.py 窗口保持打开。

![](img/e4c13757d4e90165bf028d9da386af01_83_4.png)

### 步骤 6

返回 basic_math.py 窗口：在代码顶部输入：

```
from minimath import *
```

这将把函数定义作为模块导入。按 F5 保存并执行程序以查看效果。

![](img/e4c13757d4e90165bf028d9da386af01_84_0.png)

### 步骤 7

现在你可以进一步使用代码来使程序更高级，充分利用新创建的模块。通过创建用户可选择的基本菜单来包含一些用户交互。

```
print("Select operation.\n")
print("1.Times by two")
print("2.Times by Three")
print("3.Square")
print("4.Power of")
choice = input("\nEnter choice (1/2/3/4):")
```

![](img/e4c13757d4e90165bf028d9da386af01_84_1.png)

### 步骤 8

现在我们可以添加用户输入，以获取代码将要处理的数字：

```
num1 = int(input("\nEnter number: "))
```

这将把用户输入的数字保存为变量 num1。

![](img/e4c13757d4e90165bf028d9da386af01_84_2.png)

### 步骤 9

最后，你现在可以创建一系列 if 语句来确定对数字执行什么操作，并利用新创建的函数定义：

```
if choice == '1':
    print(timestwo(num1))
elif choice == '2':
    print(timesthree(num1))
elif choice == '3':
    print(square(num1))
elif choice == '4':
    num2 = int(input("Enter second number: "))
    print(power(num1, num2))
else:
    print("Invalid input")
```

![](img/e4c13757d4e90165bf028d9da386af01_84_3.png)

### 步骤 10

请注意，对于最后一个可用选项“乘幂”，我们添加了第二个变量 num2。这会将第二个数字传递给名为 power 的函数定义。保存并执行程序以查看效果。

![](img/e4c13757d4e90165bf028d9da386af01_84_4.png)

## 什么是 AVAXHOME？

## AVAXHOME

最大的互联网门户，为你提供各种内容：全新书籍、热门电影、新鲜杂志、热门游戏、最新软件、最新音乐发行。

无限满足，低价一览
廉价持续访问热门媒体
保护你的下载免受“老大哥”监控
比种子追踪器更安全

18 年无缝运营，用户满意

- 所有语言
- 全新内容
- 一个网站

![](img/e4c13757d4e90165bf028d9da386af01_86_0.png)

AvaxHome - 你的终极之地

我们拥有满足你所有需求的一切。只需打开 https://avxlive.icu

## C++ 简介

![](img/e4c13757d4e90165bf028d9da386af01_87_0.png)

> 按代码行数衡量编程进度，就像按重量衡量飞机制造进度一样。
> - 比尔·盖茨（微软联合创始人）

![](img/e4c13757d4e90165bf028d9da386af01_88_0.png)

C++ 是一种出色的高级编程语言，广泛应用于多种技术中。从你喜爱的移动应用、主机和 PC 游戏，到整个操作系统，都是以 C++ 为核心，并配合一系列软件开发工具包和自定义库开发而成。

C++ 是你日常使用的大多数事物背后的驱动力，这使得它成为一种复杂且异常强大的语言，要掌握它并非易事。在本节中，我们将探讨如何在计算机上安装 C++ IDE 和编译器。

- 88 为什么选择 C++？
- 90 你需要的设备
- 92 如何在 Windows 上设置 C++
- 94 如何在 Mac 上设置 C++
- 96 如何在 Linux 上设置 C++
- 98 其他可安装的 C++ IDE

