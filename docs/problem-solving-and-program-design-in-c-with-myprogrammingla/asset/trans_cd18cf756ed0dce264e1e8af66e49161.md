

## 图 7.29（续）

```
81. * Post: The row, column, and color of the cell
82. * clicked are returned through row and column.
83. */
84. void reportResult(int *row, int *column, int *color)
85. {
86.     int x, y; /* (x, y) position of mouse click */
87.
88.     clearmouseclick(WM_LBUTTONDOWN);
89.     while ( !ismouseclick(WM_LBUTTONDOWN) ) {
90.         delay(100);
91.     }
92.     getmouseclick(WM_LBUTTONDOWN, x, y);
93.
94.     /* Convert x (y) pixel position to row (column) */
95.     *row = y / CELL_SIZE;
96.     *column = x / CELL_SIZE;
97.     *color = getpixel(x, y); /* get pixel color */
98. }
99.
100. /* Recolors a selected grid cell with a new color and pattern.
101. * Pre: The cell position, color,
102. * and pattern are defined
103. * Post: The selected cell is filled with pattern
104. */
105. void recolor(int r, int c, int color, int pattern)
106. {
107.     setfillstyle(pattern, color);
108.     bar(c*CELL_SIZE, r*CELL_SIZE, /* top-left corner */
109.         c*CELL_SIZE + CELL_SIZE, /* bottom-right */
110.         r*CELL_SIZE + CELL_SIZE); /* corner */
111. }
```

方式。矩形具有存储在 grid [r][c] 中的颜色值。接下来，在每个条形周围绘制一个白色矩形边框。

绘制网格后，主函数提示用户通过单击来选择一个单元格。方法 reportResult 确定单击的单元格并返回其坐标。下面的第一条语句

```
clearmouseclick(WM_LBUTTONDOWN);
while ( !ismouseclick(WM_LBUTTONDOWN) ) {
    delay(100);
}
```

## 图 7.30
### 二维网格

![](img/944e01ebbdc28f505e9d5f582696b394_457_0.png)

清除过去可能发生的任何左键单击。while 循环一直执行，直到用户单击左键。函数调用 delay(100) 导致程序暂停 100 毫秒。将预定义的图形常量 WM_LBUTTONDOWN 传递给处理鼠标单击的函数，会导致这些函数响应左键单击。

鼠标单击发生后，语句

```
getmouseclick(WM_LBUTTONDOWN, x, y);
```

将单击像素的坐标存储在 (x, y) 中。语句

```
*row = y / CELL_SIZE;
*column = x / CELL_SIZE;
```

将像素坐标转换为行和列值，并将其返回给主函数。图形函数 getpixel 返回一个表示所选单元格颜色值的整数。

```
*color = getpixel( x, y ); /* get pixel color */
```

color、row 和 column 的值是 reportResult 的输出。

reportResult 返回后，主函数在显示单元格的网格位置之前，将 row 和 column 各加 1，因为非程序员倾向于将网格的第一行视为第 1 行而不是第 0 行。控制台窗口中会出现以下行：

```
You clicked the cell in row 3, column 3
```

## 表 7.4 图形库中的函数

| 函数 | 作用 |
| :--- | :--- |
| drawpoly(int size, int poly[]) | 绘制一个带有 size 个顶点的封闭多边形。poly[0]、poly[1] 是第一个点的 (x, y)，poly[2]、poly[3] 是第二个点的 (x, y)，以此类推。最后一对数组元素 poly[size-2] 和 poly[size-1] 应与 poly[0] 和 poly[1] 相同。 |
| fillpoly(int size, int poly[]) | 用之前对 setfillstyle 的调用中指定的颜色和填充样式填充指定的多边形。 |
| int getpixel(int x, int y) | 返回像素 (x, y) 处的颜色值。 |
| clearmouseclick(int) | 清除参数的任何待处理事件。 |
| getmouseclick(int, int&, int&) | 当其第一个参数指定的事件发生时，通过其第二个和第三个参数返回鼠标的 (x, y) 位置。 |
| ismouseclick(int) | 如果其第一个参数指定的事件发生，则返回 true；否则返回 false。 |
| int rand() | 返回一个随机整数。 |
| srand(time(NULL)) | 使用基于系统时钟的值为随机数生成器播种。 |
| delay(int) | 导致程序暂停参数指定的毫秒数。 |

接下来，主函数调用函数 recolor，在单击的单元格中绘制相同颜色的 HATCH_FILL 图案。图 7.30 显示了用户单击第 3 行第 3 列单元格后的网格。表 7.4 显示了新函数。

## 第 7.10 节练习

### 自测

- 1. 绘制以下数组对应的多边形。
  {100, 200, 300, 400, 200, 500, 300, 250, 400, 100, 200}

- 2. 要绘制一个包含 10 行 20 列且单元格高度是宽度两倍的网格，需要做哪些更改？

### 编程

- 1. 绘制一个六角星形的多边形。
- 2. 绘制一个类似马形的多边形。

- 3. 编写并测试自测练习 2 的程序。

- 4. 修改函数 drawGrid 以显示井字棋棋盘。使用颜色值 RED 表示玩家 X 的移动，GREEN 表示玩家 O 的移动，背景色表示未填充的单元格。玩家 X 的移动位于第一行中间，第二行的第一个和第三个单元格，以及第三行的第三个单元格。玩家 O 应位于第一行的第一个单元格，第二行的中间单元格，以及第三行的第一个单元格。

- 5. 在图 7.29 中，主函数在声明 gridArray 时指定了数组元素值。更改声明，使不指定数组值。编写并调用一个函数 loadGrid，该函数通过从数据流读取元素值来加载数组。

## 7.11 常见编程错误

使用数组时最常见的错误是下标越界错误。当使用的下标值超出数组声明指定的范围时，就会发生越界引用。对于数组 celsius，

```
int celsius[100];
```

当 celsius 与小于 0 或大于 99 的值的下标一起使用时，会发生下标越界错误。如果 i 的值为 150，引用下标变量 celsius[i] 可能会导致诸如以下错误消息：

```
access violation at line no. 28
```

然而，在许多情况下，不会产生运行时错误消息——程序只会产生错误的结果。在 ANSI C 中，防止下标越界错误完全由程序负责。下标越界错误不是语法错误；因此，它们要么直到程序执行时才会被检测到，甚至往往那时也不会被检测到。它们最常由错误的下标表达式、循环计数器错误或非终止循环引起。在花费大量时间进行调试之前，您应仔细检查所有可疑的下标计算，查找越界错误。在调试程序中查看下标变量的连续值，或插入打印相关下标值的诊断输出语句。

如果下标越界错误发生在索引循环内部，请验证循环控制变量的初始值和最终值时下标是否在范围内。如果这些值在范围内，则循环中的所有其他下标引用也很可能在范围内。

如果下标越界错误发生在由数组下标以外的变量控制的循环中，请检查循环控制变量是否按要求更新。如果没有，循环可能会重复的次数超过预期，从而导致下标越界错误。如果控制变量更新步骤位于条件内部或被意外遗漏，就可能发生此错误。

将数组用作函数参数时，即使数组是输出参数，也要小心不要对数组名应用取地址运算符。但是，请记住要对作为输出参数传递的数组元素使用 &。

请务必在函数原型中使用正确的形式声明数组输入和输出参数。阅读 C 代码时，请记住声明为

```
int *z
```

的指针参数可能表示单个整数输入参数或整数数组参数。仔细注释您自己的原型，并为数组参数使用替代声明形式

```
int z[]
```

以帮助读者理解您的代码。

如果您在内存非常有限的计算机系统上工作，可能会发现某些正确的 C 程序会生成指示访问违例的运行时错误消息。使用数组可能导致程序为函数数据区域需要大量内存。为函数数据区域预留的内存部分称为堆栈。您可能需要告诉操作系统，需要增加堆栈大小才能运行使用大型数组的程序。

定义枚举类型时，请记住，类型的值列表（枚举常量）中只能出现标识符。小心不要在另一个类型中或在需要您的类型定义的函数中，将这些标识符之一重复用作变量名。请记住，没有内置设施来输入/输出作为枚举类型有效值的标识符。您必须扫描并显示底层整数表示，或编写自己的输入/输出函数。请记住，C 不会验证存储在枚举类型变量中的整数的有效性——这是程序员的责任。

## 章节复习

- 1. 数据结构是内存中相关数据项的分组。
- 2. 数组是一种用于存储同类型数据项集合的数据结构。
- 3. 单个数组元素通过在数组名后紧跟每个维度的方括号下标来引用。
- 4. 一维数组 x 的初始元素引用为 x[0]。如果 x 有 n 个元素，则最终元素引用为 x[n-1]。
- 5. 计数器从 0 运行到数组大小减 1 的索引 for 循环，使我们能够通过使用循环计数器作为数组下标，按顺序引用一维数组的所有元素。嵌套 for 循环提供对多维数组元素的顺序访问。

