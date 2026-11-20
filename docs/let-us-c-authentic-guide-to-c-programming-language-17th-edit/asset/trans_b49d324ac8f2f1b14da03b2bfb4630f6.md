

if (yr % 400 == 0)
    printf("Leap year\n");
    printf("Not a Leap year\n");
}
else
{
    if (yr % 4 == 0)
    printf("Leap year\n");
    else
    printf("Not a leap year\n");
}
return 0;
}

## 输出

Enter a year: 2020
Leap year

![](img/b89c7894022dcee44acd869c71d258b6_65_0.png)

### [A] 以下程序的输出将是什么：

- (a) #include <stdio.h>
int main()
{
    int a = 300, b, c;
    if (a >= 400)
    b = 300;
    c = 200;
    printf("%d %d\n", b, c);
    return 0;
}

- (b) #include <stdio.h>
int main()
{
    int x = 10, y = 20;
    if (x == y) ;
    printf("%d %d\n", x, y);
    return 0;
}

- (c) #include <stdio.h>
int main()
{
    int x = 3;
    float y = 3.0;
    if (x == y)
        printf("x and y are equal\n");
    else
        printf("x and y are not equal\n");
    return 0;
}

- (d) #include <stdio.h>
int main()
{
    int x = 3, y, z;
    y = x = 10;
    z = x < 10;
    printf("x = %d y = %d z = %d\n", x, y, z);
    return 0;
}

- (e) #include <stdio.h>
int main()
{
    int i = 65;
    char j = 'A';
    if (i == j)
        printf("C is WOW\n");
    else
        printf("C is a headache\n");
    return 0;
}

### [B] 指出以下程序中的错误（如果有）：

- (a) #include <stdio.h>
int main()
{
    float a = 12.25, b = 12.52;
    if (a = b)
    printf("a and b are equal\n");
    return 0;
}

- (b) #include <stdio.h>
int main()
{
    int j = 10, k = 12;
    if (k == j)
    {
        k = j;
        j = k;
    }
    return 0;
}

- (c) #include <stdio.h>
int main()
{
    if ('X' < 'x')
        printf("Ascii value of X is smaller than that of x\n");
}

- (d) #include <stdio.h>
int main()
{
    int x = 10;
    if (x >= 2) then
        printf("%d\n", x);
    return 0;
}

- (e) #include <stdio.h>
int main()
{
    int x = 10, y = 15;
    if (x % 2 == y % 3)
        printf("Carpathians\n");
}

- (f) #include <stdio.h>
int main()
{
    int a, b;
    scanf("%d %d", &a, &b);
    if (a > b) ;
        printf("This is a game\n");
    else
        printf("You have to play it\n");
    return 0;
}

### [C] 判断以下陈述是正确还是错误：

- (a) ; 是一个有效的语句。
- (b) Ifs 可以嵌套。
- (c) 如果 if 或 else 块中有多个语句，它们应括在一对 { } 内。
- (d) If 可以出现在 if 块中，但不能出现在 else 块中。
- (e) 默认情况下，if 块中只有一个语句，else 块中也只有一个语句。
- (f) 执行空语句时什么都不会发生。

| 左列 | 右列 |
|------|------|
| (a) 多个语句 | (1) 赋值运算符 |
| (b) else 块 | (2) 比较运算符 |
| (c) ; | (3) 关系运算符 |
| (d) < > >= <= == != | (4) 可选 |
| (e) == | (5) { } |
| (f) + - * / % | (6) 算术运算符 |
| (g) = | (7) 空语句 |
| (h) 默认控制指令 | (8) if - else |
| (i) 决策控制指令 | (9) 顺序 |

### [E] 以下哪些是有效的 if

- (a) if (-25)
- (b) if (3.14)
- (c) if (a)
- (d) if (a + b)
- (e) if (a >= b)

### [F] 尝试以下问题。

- (a) 从键盘输入一个五位数。编写一个程序，获取反转后的数字，并确定原始数字和反转后的数字是否相等。

- (b) 如果从键盘输入 Ram、Shyam 和 Ajay 的年龄，编写一个程序来确定三人中最年轻的是谁。

- (c) 编写一个程序，检查三角形是否有效，当三角形的三个角从键盘输入时。如果所有三个角的和等于 180 度，则三角形有效。

- (d) 编写一个程序，求从键盘输入的数字的绝对值。

- (e) 给定矩形的长和宽，编写一个程序来判断矩形的面积是否大于其周长。例如，长 = 5 且宽 = 4 的矩形，其面积大于其周长。

- (f) 给定三个点 (x1, y1)、(x2, y2) 和 (x3, y3)，编写一个程序来检查这三个点是否都在一条直线上。

- (g) 给定圆心坐标 (x, y) 和半径，编写一个程序来确定一个点是否在圆内、在圆上或在圆外。（提示：使用 sqrt() 和 pow() 函数）

- (h) 给定一个点 (x, y)，编写一个程序来判断它是否在 X 轴上、Y 轴上或在原点上。

- (i) 根据公历，01/01/01 是星期一。如果从键盘输入任意年份，编写一个程序来找出该年 1 月 1 日是星期几。

程序中进行决策的三种方式：

- 1) 使用 if-else 语句
- 2) 使用条件运算符
- 3) 使用 switch 语句

决策控制指令的一般形式：

```
if (condition)
    statement1;
else
    statement2;
{ } 在这里是可选的
```

```
if (condition)
{
    statement1; statement2;
}
else
{
    statement3; statement4;
}
{ } 在这里是必要的
```

if 和 else 语句的默认作用域仅为下一条语句。因此，要执行多个语句，必须将它们写在一对花括号中。

条件是使用关系运算符 <, >, <=, >=, ==, != 构建的。

if 不必总是与 else 关联。但是，else 必须始终与 if 关联。

if-else 语句可以嵌套在另一个 if-else 语句中。

a = b 是赋值。a == b 是比较

在 if (a == b == c) 中，a == b 的结果与 c 进行比较

如果条件为真，它被替换为 1，如果为假，它被替换为 0

任何非零数都为真，0 为假

; 是空语句。执行时它不做任何事情

## 4 更复杂的决策制定

![](img/b89c7894022dcee44acd869c71d258b6_71_0.png)

> "生活是复杂的，生活中的决策也是如此..."

如果我在最后一年成绩好，并且我的 GRE 和 TOEFL 分数好，并且我获得良好的推荐，或者如果我没有找到前景好的工作并且我的家庭条件允许，那么我会考虑去美国读 MS。这样的复杂决策如何在 C 中实现？本章将向您展示...

## 目录

- 使用逻辑运算符 - 检查范围
  - else if 子句
- 使用逻辑运算符 - 是/否问题
- ! 运算符
- 运算符优先级回顾
- 条件运算符
- 程序
- 练习
- KanNotes

我们都会遇到这样的情况：我们采取的行动基于多个条件。例如，如果公司分配一个地铁位置，给我一份好薪水包，并允许 4 周的入职期，我将加入一家公司。在编程中，执行的操作也可能基于多个条件的结果。这种编程情况可以使用逻辑运算符优雅地处理。本章探讨逻辑运算符的使用以及另一种称为条件运算符的运算符。

## 使用逻辑运算符 - 检查范围

C 允许使用三个逻辑运算符，即 &&、|| 和 !。它们分别读作 'AND'、'OR' 和 'NOT'。其中，&& 和 || 运算符允许两个或多个条件。让我们看看它们在程序中如何使用。考虑以下示例：

示例 4.1：学生在 5 门不同科目中获得的分数通过键盘输入。学生根据以下规则获得等级：
百分比等于或高于 60 - 一等
百分比在 50 到 59 之间 - 二等
百分比在 40 到 49 之间 - 三等
百分比低于 40 - 不及格

编写一个程序来计算学生获得的等级。

编写此示例程序有两种方法。这些方法如下所示。

```c
/* Marks.c */
#include <stdio.h>
int main()
{
    int m1, m2, m3, m4, m5, per;
    printf("Enter marks in five subjects ");
    scanf("%d %d %d %d ", &m1, &m2, &m3, &m4, &m5);
    per = (m1 + m2 + m3 + m4 + m5) * 100 / 500;
    if (per >= 60)
    printf("First division\n");
    else
    if (per >= 50)
    printf("Second division\n");
```

