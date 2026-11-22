

PDL 及其等效流程图。读者可自行决定在程序开发过程中使用哪种方法。

## 4.1 使用 PDL 和流程图

PDL 是一种自由格式的类英文文本，用于描述程序中的控制流和数据流。PDL 不是一种编程语言。它是一些关键字的集合，使程序员能够以逐步且逻辑的方式描述程序的操作。在本节中，我们将学习基本的 PDL 语句及其等效流程图。当需要开发中型到大型程序时，PDL 相对于流程图的优势将变得显而易见。

### 4.1.1 BEGIN–END

每个 PDL 程序描述应以 BEGIN 开始，以 END 语句结束。PDL 描述中的关键字应加以突出显示，以便于阅读。程序语句应缩进，并在 PDL 关键字之间进行描述。示例如图 4.1 所示，并附带等效流程图。

![](img/1211a917271e756b4192a7e17be95088_54_0.png)

图 4.1：BEGIN–END 语句及其等效流程图。

### 4.1.2 顺序结构

对于正常的顺序结构，程序语句应使用英文文本编写，以描述要执行的操作。示例如图 4.2 所示，并附带等效流程图。

- 启动电机
- 打开 L
- 打开 M
- 等待 2 s

![](img/1211a917271e756b4192a7e17be95088_55_0.png)

图 4.2：顺序结构及其等效流程图。

```
IF L = 1 THEN
Check valve
Turn ON Y
ENDIF
```

![](img/1211a917271e756b4192a7e17be95088_55_1.png)

图 4.3：使用 IF–THEN–ENDIF 语句。

```
IF L = 1 THEN
Check valve
Turn ON Y
ELSE
Turn OFF X
Turn ON motor
ENDIF
```

![](img/1211a917271e756b4192a7e17be95088_55_2.png)

图 4.4：使用 IF–THEN–ELSE–ENDIF 语句。

### 4.1.4 DO—ENDDO

当需要在程序中创建迭代，或条件或无条件循环时，应使用 DO—ENDDO 语句。每个 DO 语句应以 ENDDO 结束。其他关键字，如 FOREVER 或 WHILE，可在 DO 语句之后使用，分别表示无限循环或条件循环。图 4.5 显示了一个执行 10 次的 DO—ENDDO 循环示例。图 4.6 显示了使用 FOREVER 语句创建的无限循环。图中还显示了等效流程图。

```
...... times
DO 10 times
    Turn ON L
    Wait 2 s
    Turn OFF L
    Wait 2 s
ENDDO
......
```

![](img/1211a917271e756b4192a7e17be95088_56_0.png)

图 4.5：使用 DO—ENDDO 语句。

```
DO FOREVER
    Turn ON L
    Wait 2 s
    Turn OFF L
    Wait 2 s
ENDDO
......
```

![](img/1211a917271e756b4192a7e17be95088_56_1.png)

图 4.6：使用 DO—FOREVER 语句。

### 4.1.5 REPEAT–UNTIL

REPEAT–UNTIL 类似于 DO–WHILE，但在此情况下，REPEAT–UNTIL 块内的语句至少执行一次，而 DO–WHILE 内的语句可能根本不会执行，如果在进入 DO 语句之前条件不满足。示例如图 4.7 所示，并附带等效流程图。

```
REPEAT
Turn ON L
Wait 2 s
Turn OFF L
Wait 2 s
UNTIL button pressed
.......
```

![](img/1211a917271e756b4192a7e17be95088_57_0.png)

图 4.7：使用 REPEAT–UNTIL 语句。

### 4.1.6 调用子程序

在某些应用中，程序由主程序和若干子程序（或函数）组成。PDL 中的子程序激活应通过在子程序名称前添加 CALL 语句来表示。在流程图中，应使用两侧带有垂直线的矩形来表示子程序的调用。图 4.8 显示了子程序调用的示例，包括 PDL 描述和流程图。如果需要，可选地列出函数的输入–输出数据。以下示例显示如何将温度作为输入传递给函数 DISPLAY：

```
CALL DISPLAY(i: temperature)
```

在以下函数调用中，温度被传递给名为 CONV 的函数。该函数将温度格式化为显示格式，并将其返回给调用程序：

```
CALL CONV(i: temperature, o: formatted temperature)
```

......
打开 L
等待 2 s
关闭 L
等待 2 s
CALL DISPLAY
......

![](img/1211a917271e756b4192a7e17be95088_58_0.png)

图 4.8：调用子程序。

### 4.1.7 子程序结构

子程序应分别以关键字 BEGIN/name 和 END/name 开始和结束，其中 name 是子程序的名称。在流程图表示中，应在 BEGIN 框内绘制一条水平线，并将子程序名称写在框的下半部分。图 4.9 显示了子程序结构的示例，包括 PDL 描述和流程图。

中断服务例程可以使用相同的方法表示，但可以在函数名前插入关键字 ISR 以标识该函数实际上是一个中断服务例程。例如，在图 4.9 中，假设函数 DISPLAY 是一个中断服务例程，则函数体可以写为

```
BEGIN/DISPLAY
Turn ON L
Wait 2 s
Turn OFF L
Wait 2 s
END/DISPLAY
```

![](img/1211a917271e756b4192a7e17be95088_58_1.png)

图 4.9：子程序结构。

## 4.2 示例

本节给出了一些示例，以展示如何在程序开发中使用 PDL 和流程图。

### 示例 4.1

需要编写一个程序，将十六进制数 "A" 到 "F" 转换为十进制格式。使用 PDL 显示算法，并绘制流程图。假设要转换的数称为 HEX_NUM，输出数称为 DEC_NUM。

### 解答 4.1

所需的 PDL 为

```
BEGIN
    IF HEX_NUM = "A" THEN
        DEC_NUM = 10
    ELSE IF HEX_NUM = "B" THEN
        DEC_NUM = 11
    ELSE IF HEX_NUM = "C" THEN
        DEC_NUM = 12
    ELSE IF HEX_NUM = "D" THEN
        DEC_NUM = 13
    ELSE IF HEX_NUM = "E" THEN
        DEC_NUM = 14
    ELSE IF HEX_NUM = "F" THEN
        DEC_NUM = 15
    ENDIF
END
```

所需的流程图如图 4.10 所示。请注意，编写 PDL 语句比绘制流程图形状并在其中写文本要容易得多。

![](img/1211a917271e756b4192a7e17be95088_60_0.png)

图 4.10：流程图解答。

### 示例 4.2

程序部分的 PDL 如下：

```
J = 0
M = 0
DO WHILE J < 10
  DO WHILE M < 20
    Flash the LED
    Increment M
  ENDDO
  Increment J
ENDDO
```

展示如何用流程图实现此 PDL。

### 解答 4.2

所需的流程图如图 4.11 所示。同样请注意，即使是简单的嵌套 DO WHILE 循环，流程图也可能非常复杂。

![](img/1211a917271e756b4192a7e17be95088_61_0.png)

图 4.11：流程图解答。

### 示例 4.3

需要编写一个程序来计算 1 到 100 之间整数的和。使用 PDL 显示算法，并绘制流程图。假设和将存储在名为 SUM 的变量中。

### 解答 4.3

所需的 PDL 为

```
BEGIN
SUM = 0
I = 1
DO 100 TIMES
SUM = SUM + I
Increment I
ENDDO
END
```

所需的流程图如图 4.12 所示。

![](img/1211a917271e756b4192a7e17be95088_62_0.png)

图 4.12：流程图解答。

### 示例 4.4

需要编写一个程序来计算 1 到 10 之间（包含 1 和 10）所有偶数的和。使用 PDL 显示算法，并绘制流程图。假设和将存储在名为 SUM 的变量中。

### 解答 4.4

所需的 PDL 为

```
BEGIN
SUM = 0 ;
CNT = 1
REPEAT
IF CNT is even number THEN
SUM = SUM + CNT
ENDIF
INCREMENT CNT
UNTIL CNT > 10
END
```

所需的流程图如图 4.13 所示。请注意，即使是如此简单的问题，流程图也可能非常复杂。

![](img/1211a917271e756b4192a7e17be95088_63_0.png)

图 4.13：流程图解答。

