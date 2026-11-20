

| 表达式 | 值 |
| :--- | :--- |
| a = 1 || 6 && b > 5 | 1 |
| a == 9 || b < 3 | |
| ! (a < 10) | |
| ! (a > 5 && c) | |
| 5 && b < 8 || !c | |

## [B] 以下程序的输出是什么？

```c
#include <stdio.h>
int main()
{
    int i = 4, z = 12;
    if (i = 5 || z > 50)
        printf("\nDean of students affairs\n");
    else
        printf("Dosa\n");
    return 0;
}
```

```c
#include <stdio.h>
int main()
{
    int i = 4, j = -1, k = 0, w, x, y, z;
    w = i || j || k;
    x = i && j && k;
    y = i || j && k;
    z = i && j || k;
    printf("\nw = %d x = %d y = %d z = %d\n", w, x, y, z);
    return 0;
}
```

```c
#include <stdio.h>
int main()
{
    int x = 20, y = 40, z = 45;
    if (x > y && x > z)
        printf("biggest = %d\n", x);
    else if (y > x && y > z)
        printf("biggest = %d\n", y);
    else if (z > x && z > y)
        printf("biggest = %d\n", z);
    return 0;
}
```

## [C] 指出以下程序中的错误（如果有）：

```c
#include <stdio.h>
int main()
{
    char spy = 'a', password = 'z';
    if (spy == 'a' || password == 'z')
        printf("All the birds are safe in the nest\n");
    return 0;
}
```

```c
#include <stdio.h>
int main()
{
    int i = 10, j = 20;
    if (i == 5) && (j = 10)
        printf("Have a nice day\n");
    return 0;
}
```

- (c)
```c
#include <stdio.h>
int main()
{
    int x = 10, y = 20;
    if (x > 2 && y <= 50)
    printf("%d\n", x);
    return 0;
}
```

- (d)
```c
#include <stdio.h>
int main()
{
    int x = 2;
    if (x == 2 && x != 0) ;
    printf("Hello\n");
    else
    printf("Bye\n");
    return 0;
}
```

- (e)
```c
#include <stdio.h>
int main()
{
    int j = 65;
    printf("j >= 65 ? %d : %c\n", j);
    return 0;
}
```

- (f)
```c
#include <stdio.h>
int main()
{
    int i = 10, j;
    i >= 5 ? j = 10 : j = 15;
    printf("%d %d\n", i, j);
    return 0;
}
```

- (g)
```c
#include <stdio.h>
int main()
{
    int a = 5, b = 6;
    (a = b ? printf("%d\n", a)) ;
    return 0;
}
```

- (h)
```c
#include <stdio.h>
int main()
{
    int n = 9;
    (n == 9 ? printf("Correct\n") : printf("Wrong\n"));
    return 0;
}
```

## [D] 尝试以下题目：

- (a) 如果通过键盘输入三角形的三边长度，请编写程序检查该三角形是等腰三角形、等边三角形、不等边三角形还是直角三角形。

- (b) 在数字世界中，颜色采用红绿蓝（RGB）格式指定，R、G、B 的值在 0 到 255 的整数范围内变化。在印刷出版中，颜色采用青品黄黑（CMYK）格式说明，C、M、Y、K 的值在 0.0 到 1.0 的实数范围内变化。请编写一个程序，根据以下公式将 RGB 颜色转换为 CMYK 颜色：
White = Max(Red / 255, Green / 255, Blue / 255)
Cyan = ((White - Red / 255) / White)
Magenta = ((White - Green / 255) / White)
Yellow = ((White - Blue / 255) / White)
Black = 1 - White
注意，如果 RGB 值全部为 0，则 CMY 值全部为 0，K 值为 1。

- (c) 某种钢材的等级根据以下条件评定：
  - (i) 硬度必须大于 50
  - (ii) 碳含量必须小于 0.7
  - (iii) 抗拉强度必须大于 5600

等级如下：
如果三个条件都满足，等级为 10
如果条件 (i) 和 (ii) 满足，等级为 9
如果条件 (ii) 和 (iii) 满足，等级为 8
如果条件 (i) 和 (iii) 满足，等级为 7
如果只满足一个条件，等级为 6
如果没有满足任何条件，等级为 5

请编写一个程序，要求用户输入待评定钢材的硬度、碳含量和抗拉强度，并输出钢材的等级。

- (d) 身体质量指数（BMI）定义为人的体重（千克）与身高（米）平方的比值。请编写一个程序，接收体重和身高，计算 BMI，并根据以下表格报告 BMI 类别：

| BMI 类别 | BMI |
|---|---|
| 饥饿 | < 15 |
| 厌食症 | 15.1 到 17.5 |
| 体重不足 | 17.6 到 18.5 |
| 理想 | 18.6 到 24.9 |
| 超重 | 25 到 25.9 |
| 肥胖 | 30 到 30.9 |
| 病态肥胖 | >= 40 |

## [E] 回答以下问题：

- (a) 使用条件运算符确定：
  - (1) 通过键盘输入的字符是否为小写字母。
  - (2) 通过键盘输入的字符是否为特殊符号。

- (b) 使用条件运算符编写程序，确定通过键盘输入的年份是否为闰年。

- (c) 编写程序，找出通过键盘输入的三个数中的最大数。使用条件运算符。

- (d) 编写程序，接收以度为单位的角度值，并检查该角度的正弦平方与余弦平方之和是否等于 1。

- (e) 使用条件运算符重写以下程序。

```c
#include <stdio.h>
int main()
{
    float sal;
    printf("Enter the salary");
    scanf("%f", &sal);
    if (sal >= 25000 && sal <= 40000)
        printf("Manager\n");
    else
        if (sal >= 15000 && sal < 25000)
            printf("Accountant\n");
        else
            printf("Clerk\n");
    return 0;
}
```

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_88_0.png)

- 可以使用逻辑运算符进行更复杂的决策判断

- 逻辑运算符是 &&、|| 和 !

- 逻辑运算符在 2 种情况下很有用：
  - 1) 检查范围
  - 2) 解决是/否问题

- 另一种决策控制指令的形式是：
```
if ( condition1 )
      statement1 ;
  else if ( condition2 )
      statement2 ;
  else if ( condition3 )
      statement3 ;
  else
      statement4 ;
  <- else goes to work if all 3 ifs fail
```

- 层次：
  ! * / % + - < > <= >= &= || =

- 一元运算符 - 只需要 1 个操作数。例如：! sizeof

- 二元运算符 - 需要 2 个操作数。例如：+ - * / % < > <= > = == != &= ||

- sizeof 是一个运算符。它返回实体占用的字节数。

- sizeof 运算符的用法：
  a = sizeof ( int ) ;
  b = sizeof ( num ) ;

- !(a <= b) 等同于 (a > b) 。!(a >= b) 等同于 (a < b)

- a = !b 不会改变 b 的值

- a = !a 的意思是，如果 a 是 1 则将其设为 0，如果 a 是 0 则将其设为 1

- “需要 lvalue” 错误意味着 = 号左侧有问题

- 条件运算符 ? : 是三元运算符。一般形式：
  expression1 ? expression2 : expression3

- ? : 每部分只能包含 1 条语句

- ? : 可以嵌套

- ? : 必须成对出现。: 不是可选的

- 如果与 ? : 一起使用赋值操作，请始终加上括号

## 5 循环控制语句

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_90_0.png)

> “旋转木马……”

如果你想求 100 组三个数的平均值，你会实际运行 100 次程序吗？显然不会，总有更好的办法。本章将向你展示如何完成此操作...

## 目录

- 循环
- while 循环
  - 技巧与陷阱
  - 更多运算符
- 程序
- 练习
- KanNotes

## 循环

计算机的多功能性在于其能够重复执行一组指令。这涉及以指定次数重复程序的某部分，或直到满足特定条件为止。这种重复操作通过循环控制指令完成。重复程序某部分有三种方法。它们是：

- (a) 使用 while 语句
- (b) 使用 for 语句
- (c) 使用 do-while 语句

让我们先来理解 while 循环。

### while 循环

while 循环非常适合在条件保持为真时重复执行某些指令的情况。让我们通过一个例子来理解这一点。假设我们想要计算 3 组本金、年数和利率的单利。以下是可以实现此目的的程序...

```c
/* Calculation of simple interest for 3 sets of p, n and r */
#include <stdio.h>
int main()
{
    int p, n, count;
    float r, si;
    count = 1;
    while (count <= 3)
    {
        printf("\nEnter values of p, n and r ");
        scanf("%d %d %f", &p, &n, &r);
        si = p * n * r / 100;
        printf("Simple interest = Rs. %f", si);
```

