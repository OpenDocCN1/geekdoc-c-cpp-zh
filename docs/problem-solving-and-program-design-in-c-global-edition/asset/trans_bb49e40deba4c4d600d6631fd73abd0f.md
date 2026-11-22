

## 图 3.25
调用 scale(num_1, num_2) 后的数据区域

![](img/e2e5ec857f54673e4aa2136a3f11f564_165_0.png)

图 3.25 显示了在函数调用 scale(num_1, num_2) 执行时，main 函数的数据区域和 scale 函数的数据区域。值 2.5 和 -2 分别被传递给形式参数 x 和 n。局部变量 scale_factor 初始未定义；函数体的执行将该变量的值更改为 0.01。

局部变量 scale_factor 只能在函数 scale 中访问。同样，在函数 main 中声明的变量 num_1 和 num_2 只能在函数 main 中访问。如果你希望子程序函数使用存储在 num_1 中的值，则在调用函数时必须将 num_1 作为实际参数提供。

## 使用驱动程序测试函数

> 驱动程序 是一个短函数，通过定义参数、调用另一个函数并显示其结果来测试该函数

函数是一个独立的程序模块，因此可以与使用它的程序分开单独测试。要运行此类测试，你应该编写一个短驱动函数，用于定义函数参数、调用函数并显示返回值。例如，图 3.24 中的函数 main 充当驱动程序来测试函数 scale。

## 第 3.5 节练习

### 自查

- 1. 求下列各项的值：
  - a. scale(3.14159, 3)
  - b. find_circum(5.0)
  - c. print_boxed(find_circum(5.0))
  - d. find_area(1.0)
  - e. scale(find_area(10.0), -2)
- 2. 解释示例 3.6 中对 scale 调用的函数参数颠倒的效果——即 scale(num_2, num_1)。
- 3. 使用函数参数如何使编写更大、更有用的程序成为可能？

### 编程

- 1. 修改平垫圈程序（图 3.5）以使用子程序函数 find_area、find_rim_area、find_unit_weight 和 instruct。显示完整程序。
- 2. 编写一个函数，计算必须在何时出发才能在指定时间到达某个目的地。你只需处理出发当天之后到达的情况。函数输入包括以 24 小时制整数表示的到达时间（晚上 8:30 = 2030）、到目的地的距离（千米）以及你计划平均行驶的速度（km/hr）。函数结果应为所需出发时间（四舍五入到最近的分钟），以 24 小时制整数表示。另外，编写一个驱动程序来测试你的函数。

## 3.6 计算机图形学简介（可选）

- 文本模式
- C 程序仅显示字符的显示模式
- 图形模式
- C 程序在输出窗口中绘制图形模式和形状的显示模式

在正常计算机显示模式（称为文本模式）中，我们使用 printf 将字符行显示到标准输出设备（即控制台）。在第 3.3 节中，我们展示了如何使用文本模式编写 C 函数来绘制简单的火柴人图形。在从本节开始的几个可选章节中，我们将讨论另一种显示模式（称为图形模式），它使 C 程序能够在输出窗口中绘制图片或图形模式。要编写图形程序，你必须学习如何使用特殊的图形函数，这些函数使你能够在屏幕上的任何位置绘制线条和各种几何形状（例如矩形、圆形和椭圆），并以不同的方式对它们进行着色和阴影处理。

多种编程语言包含图形库。虽然 C 没有标准图形库，但已开发出多个可与 C 配合使用的库。我们将学习一个名为 WinBGIm 的简单图形库，它基于 Borland Turbo Pascal Graphics，并增加了鼠标控制。该库由科罗拉多大学博尔德分校计算机科学系的 Michael Main 教授开发。我们学习的原理将适用于你未来可能使用的其他图形库。

## 窗口的组成

在文本模式下，你不太关心屏幕上显示的每行字符的位置。在图形编程中，你控制在窗口中绘制的每条线或每个形状的位置。因此，你必须了解窗口大小以及如何引用窗口中的单个图像元素（称为像素）。

像素 是计算机屏幕上的一个图像元素

你可以将窗口可视化为像素的 x-y 网格。假设你的窗口尺寸为 400 x 300。图 3.26 显示了四个角像素的坐标。左上角的像素的 x-y 坐标为 (0, 0)，右上角的像素的 x-y 坐标为 (400, 0)。

请注意，y 方向上的像素编号与我们习惯的不同。像素 (0, 0) 位于屏幕左上角，y 坐标值随向下移动而增加。在正常的 x-y 坐标系统中，点 (0, 0) 位于左下角。

## 一些常用图形函数

图形程序是一系列调用图形函数来完成工作的语句。图 3.27 是一个使用多个关键函数的程序。函数 getmaxwidth 和 getmaxheight 返回计算机屏幕上 X 和 Y 方向的最后一个像素的位置。一些典型的屏幕尺寸是 14 英寸屏幕的 640 x 480 和 15 英寸屏幕的 1366 x 768，但最大窗口会略小一些。因此，语句

```
bigx = getmaxwidth();    /* get largest x-coordinate. */
bigy = getmaxheight();   /* get largest y-coordinate. */
initwindow(bigx, bigy,   "Full screen window – press a character to close window");
```

## 图 3.26 窗口中引用像素

![](img/e2e5ec857f54673e4aa2136a3f11f564_167_0.png)

## 图 3.27 绘制相交线条

```
/* Displays screen size and draws intersecting lines */
#include <graphics.h>

int
main(void)
{
    int bigX;         /* largest x-coordinate */
    int bigY;         /* largest y-coordinate */

    bigX = getmaxwidth();   /* get largest x-coordinate */
    bigY = getmaxheight();  /* get largest y-coordinate */
    initwindow(bigX, bigY,
        "Full screen window – press a key to close");

    /* Draw intersecting lines */
    /* Draw white line from (0, 0) to (bigX, bigY) */
    line(0, 0, bigX, bigY);
    setcolor(BLUE);         /* Change color to blue */
    /* Draw blue line from (bigX, 0) to (0, bigY) */
    line(bigX, 0, 0, bigY);

    /* Display window size in console */
    printf("Window size is %d X %d", bigX, bigY);

    /* Close screen when ready */
    getch();                /* pause until user presses a key */
    closegraph();           /* close the window */

    return(0);
}
```

Window size is 1018 X 736

弹出一个最大宽度和高度的窗口，第三个参数作为窗口标签（见图 3.28）。窗口位置由可选的第四个和第五个参数设置。如果缺少它们，窗口的左上角位于 (0, 0)。

在语句
line(0, 0, bigX, bigY); /* Draw white line from(0, 0) to (bigX, bigY) */
setcolor(BLUE); /* Change color to blue */
line(bigX, 0, 0, bigY); /* Draw blue line from (bigX, 0) to (0, bigY) */

## 图 3.28 由 lines.c 绘制的窗口

![](img/e2e5ec857f54673e4aa2136a3f11f564_169_0.png)

对函数 line 的两次调用在此窗口中绘制一对相交线条。setcolor 方法将绘制颜色从白色（默认颜色）更改为蓝色，用于第二条线。然后，语句

```
getch(); /* pause until user presses a key */
closegraph(); /* close the window */
```

调用 getch 函数（也是 graphics.h 的一部分）来暂停程序，直到用户按下一个键。按下键后，或用户单击右上角的关闭图标 [icon] 时，closegraph 函数关闭窗口。最后，以 printf 开头的语句在控制台窗口中以普通文本输出显示窗口大小。

## 程序风格 驼峰命名法

在可选图形章节中，我们对变量名使用 CamelBack 表示法，而不是通常的 C 命名约定。这意味着我们将在变量名中将每个新单词的开头大写，而不是在单词之间使用下划线符号。例如，bigX 而不是 big_x，myLastName 而不是 my_last_name。

