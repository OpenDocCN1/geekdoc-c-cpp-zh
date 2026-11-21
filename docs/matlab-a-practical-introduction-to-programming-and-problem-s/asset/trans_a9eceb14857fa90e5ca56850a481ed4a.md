

然而，这并不十分通用，因此并不推荐。

对于矩阵，MATLAB 会按列展开矩阵。例如，请考虑下面这个随机的 2 x 3 矩阵：

```
>> mat = [5 9 8; 4 1 10]
mat =
     5     9     8
     4     1    10
```

指定一个转换字符，然后是换行符，将按列打印矩阵中的元素。首先打印的是第一列的值，然后是第二列，依此类推。

```
>> fprintf('%d\n', mat)
5
4
9
1
8
10
```

如果指定三个 %d 转换字符，fprintf 将在每行输出中横向打印三个数字，但矩阵仍按列展开。它首先打印第一列的两个数字（横跨第一行输出），然后是第二列的第一个值，依此类推。

```
>> fprintf('%d %d %d\n', mat)
5 4 9
1 8 10
```

不过，如果使用三个 %d 转换字符打印矩阵的转置，矩阵将按创建时的形式打印。

```
>> fprintf('%d %d %d\n', mat') % Note the transpose
5 9 8
4 1 10
```

对于向量和矩阵，即使无法指定格式，disp 函数通常也比 fprintf 更易于使用，因为它以直观的方式显示结果。例如，

```
>> mat = [15 11 14; 7 10 13]
mat =
    15    11    14
     7    10    13

>> disp(mat)
    15    11    14
     7    10    13
```

```
>> vec = 2:5
vec =
 2   3   4   5
>> disp(vec)
 2   3   4   5
```

## 2.4 带输入和输出的脚本

现在将所有这些结合起来，我们可以实现本章开头的算法。以下脚本计算并打印圆的面积。它首先提示用户输入半径，读取半径，然后根据该半径计算并打印圆的面积。

```
script2.m
% This script calculates the area of a circle
% It prompts the user for the radius
% Prompt the user for the radius and calculate
% the area based on that radius
fprintf('Note: the units will be inches.\n')
radius = input('Please enter the radius: ');
area = pi * (radius^2);
% Print all variables in a sentence format
fprintf('For a circle with a radius of %.2f inches,\n', ...
    radius)
fprintf('the area is %.2f inches squared\n',area)
```

执行脚本会产生以下输出：

```
>> script2
Note: The units will be inches.
Please enter the radius: 3.9
For a circle with a radius of 3.90 inches,
the area is 47.78 inches squared
```

请注意，前两个赋值语句（包括输入）的输出通过在末尾加上分号来抑制。在脚本中通常这样做，以便程序显示的内容的精确格式由 fprintf 函数控制。

## 练习 2.3

编写一个脚本，分别提示用户输入一个字符和一个数字，并以字段宽度为 4 打印字符，将数字左对齐在字段宽度为 5 且保留两位小数的格式中打印。通过输入不同宽度的数字来测试此功能。

## 2.5 生成和自定义简单图表的脚本

MATLAB 具有许多绘图功能。通常希望自定义图表，而创建脚本比在命令行窗口中逐条输入命令更容易实现这一点。因此，本章将介绍MATLAB编程中的简单图表及其自定义方法。

输入 help 将显示包含图形函数的帮助主题，包括 graph2d 和 graph3d。输入 help graph2d 将显示一些二维图形函数，以及用于操作坐标轴和在图表上添加标签和标题的函数。

### 2.5.1 plot 函数

目前，我们将使用 plot 函数从一个非常简单的单点图开始。

以下脚本 plotonepoint 绘制一个点。为此，首先在单独的变量中给出点的 x 和 y 坐标值。该点使用红色星号（*）绘制。然后通过指定 x 轴和 y 轴的最小值和最大值来自定义图表。然后使用 xlabel、ylabel 和 title 函数在 x 轴、y 轴和图表本身上添加标签。

所有这些都可以从命令行窗口完成，但使用脚本要容易得多。以下显示了完成此任务的脚本 plotonepoint 的内容。x 坐标表示一天中的时间（例如，上午 11 点），y 坐标表示该时间的华氏温度。

```
plotonepoint.m
% This is a really simple plot of just one point!
% Create coordinate variables and plot a red ‘*’
x = 11;
y = 48;
plot(x,y,'r*')
% Change the axes and label them
axis([ 9 12 35 55 ])
xlabel('Time')
ylabel('Temperature')
% Put a title on the plot
title('Time and Temp')
```

在调用 axis 函数时，传递一个向量。前两个值是 x 轴的最小值和最大值，最后两个值是 y 轴的最小值和最大值。执行此脚本将弹出一个带有图表的 Figure 窗口（参见图 2.1）。

为了更通用，脚本可以提示用户输入时间和温度，而不仅仅是赋值。然后，可以根据 x 和 y 的任何值使用 axis 函数，如下例所示：

```
axis( [ x-2 x+2 y-10 y+10 ] )
```

此外，尽管它们是点的 x 和 y 坐标，但名为 time 和 temp 的变量可能比 x 和 y 更易于记忆。

![](img/bc8d48fdf2085fada03ec857f02d9145_72_0.png)

图 2.1 单个数据点图

## 练习 2.4

修改脚本 plotonepoint，提示用户输入时间和温度，并根据这些值设置坐标轴。

要绘制多个点，将创建 x 和 y 向量来存储 (x,y) 点的值。例如，要绘制以下点：

- (1,1)
- (2, 5)
- (3, 3)
- (4, 9)
- (5, 11)
- (6, 8)

首先创建一个包含 x 值的 x 向量（由于它们从 1 到 6，步长为 1，可以使用冒号运算符），然后创建一个包含 y 值的 y 向量。以下将在命令行窗口中创建 x 和 y 向量，然后绘制它们（参见图 2.2）。

```
>> x = 1:6;
>> y = [1 5 3 9 11 8];
>> plot(x,y)
```

请注意，点之间用直线连接。此外，坐标轴根据数据设置；例如，x 值范围从 1 到 6，y 值范围从 1 到 11，因此坐标轴是这样设置的。

![](img/bc8d48fdf2085fada03ec857f02d9145_73_0.png)

图 2.2 从向量绘制的数据点图

还要注意，在这种情况下，x 值是 y 向量的索引（y 向量有六个值，因此索引从 1 迭代到 6）。在这种情况下，不需要创建 x 向量。例如，>> plot(y) 将在不使用 x 向量的情况下绘制完全相同的图形。

### 自定义图表：颜色、线条类型、标记类型

如这里所示，如果图表非常简单，可以在命令行窗口中绘制。但是，很多时候希望用标签、标题等自定义图表，因此在脚本中这样做更合理。使用 plot 的 help 函数将显示许多选项，例如线条类型和颜色。

在之前的脚本 plotonepoint 中，字符串 'r*' 指定了点类型为红色星号。可能的颜色有：

- b 蓝色
- c 青色
- g 绿色
- k 黑色
- m 品红色
- r 红色
- y 黄色

可使用的图表符号或标记有：

- o 圆形
- d 菱形
- h 六角星
- p 五角星
- + 加号
- . 点
- s 正方形
- * 星号
- v 向下三角形
- < 向左三角形
- > 向右三角形
- ^ 向上三角形
- x x 形标记

线条类型也可以按以下方式指定：

- -- 虚线
- -. 点划线
- : 点线
- - 实线

如果未指定线条类型，则点之间绘制实线，如上一个示例所示。

### 2.5.2 简单相关图表函数

其他有助于自定义图表的函数包括 clf、figure、hold、legend 和 grid。这里简要介绍了这些函数；使用 help 了解更多信息：

clf 通过删除 Figure 窗口中的所有内容来清除它。

figure 在不带任何参数调用时创建一个新的空 Figure 窗口。以 figure(n) 的形式调用它（其中 n 为整数）是创建和维护多个 Figure 窗口以及单独引用每个窗口的一种方法。

hold 是一个切换开关，它会冻结 Figure 窗口中的当前图形，以便新图形会叠加在当前图形上。单独使用 hold 是一个切换开关，因此调用一次此函数会打开 hold，下次则会关闭它。或者，可以使用命令 hold on 和 hold off。

legend 将传递给它的字符串按 Figure 窗口中图表的顺序显示在图例框中。

grid 在图表上显示网格线。单独调用时，它是一个切换开关，用于打开和关闭网格线。或者，可以使用命令 grid on 和 grid off。

还有许多其他图表类型。我们将在第 11 章中看到更多，但另一种简单的图表类型是条形图。

例如，以下 bar 脚本创建两个独立的 Figure 窗口。首先，它清除 Figure 窗口。然后，它创建一个 x 向量和两个不同的 y 向量（y1 和 y2）。在第一个 Figure 窗口中，它使用条形图绘制 y1 值。在第二个 Figure 窗口中，它将 y1 值绘制为黑色线条，打开 hold 以便下一个图形会叠加，并将 y2 值绘制为黑色圆圈。它还在此图表上添加图例并使用网格。由于这是通用数据，因此省略了标签和标题。

