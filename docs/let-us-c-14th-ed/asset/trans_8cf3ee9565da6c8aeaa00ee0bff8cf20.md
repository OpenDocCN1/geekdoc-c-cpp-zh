

| x | y | !x | !y | x && y | x || y |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 0 | 0 |
| 0 | 非零 | 1 | 0 | 0 | 1 |
| 非零 | 0 | 0 | 1 | 0 | 1 |
| 非零 | 非零 | 0 | 0 | 1 | 1 |

图 4.3

## 条件运算符

条件运算符 ? 和 : 有时被称为三元运算符，因为它们接受三个参数。事实上，它们构成一种简化的 if-then-else。其一般形式为，

```
expression 1 ? expression 2 : expression 3
```

该表达式的意思是：“如果表达式 1 为真（即其值非零），则返回的值将是表达式 2，否则返回的值将是表达式 3”。让我们通过几个示例来理解这一点。

```
int x, y;
scanf("%d", &x);
y = (x > 5 ? 3 : 4);
```

如果 x 大于 5，该语句将把 3 存储在 y 中，否则将把 4 存储在 y 中。

等效的 if-else 形式为，

```
if (x > 5)
    y = 3;
else
    y = 4;
```

```
char a;
int y;
scanf("%c", &a);
y = (a >= 65 && a <= 90 ? 1 : 0);
```

如果 a >= 65 && a <= 90 计算结果为真，则 1 将被赋值给 y，否则将把 0 赋值给 y。

关于条件运算符，有以下几点需要注意：

- (a) 条件运算符不一定只用于算术语句。以下示例说明了这一点：

```
Ex.: int i;
     scanf("%d", &i);
     (i == 1 ? printf("Amir") : printf("All and sundry"));
Ex.: char a = 'z';
     printf("%c", (a > 'a' ? 'A' : '!'));
```

- (b) 条件运算符可以嵌套，如下所示。

```
int big, a, b, c;
big = (a > b ? (a > c ? 3 : 4) : (b > c ? 6 : 8));
```

- (c) 查看以下条件表达式：

```
a > b ? g = a : g = b;
```

这将导致错误“Lvalue Required”。可以通过将 : 部分中的语句用一对括号括起来来克服此错误。如下所示。

```
a > b ? g = a : (g = b);
```

在没有括号的情况下，编译器认为 b 被赋值给第二个 = 左侧表达式的结果。因此它报告一个错误。

条件运算符的局限性在于，在 ? 或 : 之后，只能出现一个 C 语句。在实践中，很少存在这种要求。因此，在严肃的 C 语言编程中，条件运算符的使用频率不如 if-else 高。

## 总结

- (a) 如果 if-else 链的结果只有两个答案之一，则应将该链替换为 else-if 子句或逻辑运算符。
- (b) && 和 || 是二元运算符，而 ! 是一元运算符。
- (c) 在 C 语言中，每个测试表达式都以零和非零值进行求值。零值被视为假，非零值被视为真。
- (d) 如果 'if 块' 中只有一条语句且 'else 块' 中只有一条语句，则条件运算符可以作为 if-else 语句的替代方案。
- (e) 与条件运算符一起使用的赋值语句必须用一对括号括起来。

## 练习

### [A] 如果 a = 10, b = 12, c = 0，求下表中表达式的值：

| 表达式 | 值 |
| :--- | :--- |
| a != 6 && b > 5 | 1 |
| a == 9 || b < 3 | |
| !(a < 10) | |
| !(a > 5 && c) | |
| 5 && c != 8 || !c | |

### [B] 以下程序的输出将是什么：

```
#include <stdio.h>
int main()
{
    int i = 4, z = 12;
    if (i = 5 || z > 50)
    printf("Dean of students affairs\n");
    else
    printf("Dosa\n");
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int i = 4, j = -1, k = 0, w, x, y, z;
    w = i || j || k;
    x = i && j && k;
    y = i || j && k;
    z = i && j || k;
    printf("w = %d x = %d y = %d z = %d\n", w, x, y, z);
    return 0;
}
```

```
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

```
#include <stdio.h>
int main()
{
    int i = -1, j = 1, k, l;
    k = i && j;
    l = i || j;
    printf("%d %d\n", i, j);
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int i = -4, j, num;
    j = (num < 0 ? 0 : num * num);
    printf("%d\n", j);
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int k, num = 30;
    k = (num > 5 ? (num <= 10 ? 100 : 200) : 500);
    printf("%d\n", num);
    return 0;
}
```

### [C] 指出以下程序中的错误（如果有）：

```
#include <stdio.h>
int main()
{
    int code, flag;
    if (code == 1 && flag == 0)
    printf("The eagle has landed\n");
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    char spy = 'a', password = 'z';
    if (spy == 'a' or password == 'z')
    printf("All the birds are safe in the nest\n");
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int i = 10, j = 20;
    if (i = 5 && if (j = 10))
    printf("Have a nice day\n");
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int x = 10, y = 20;
    if (x >= 2 and y <= 50)
    printf("%d\n", x);
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int x = 2;
    if (x == 2 && x = 0);
    printf("Hello\n");
    else
    printf("Bye\n");
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int i = 10, j = 10;
    if (i && j == 10)
    printf("Have a nice day\n");
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int j = 65;
    printf("j >= 65 ? %d : %c\n", j);
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int i = 10, j;
    i >= 5 ? j = 10 : j = 15;
    printf("%d %d\n", i, j);
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int a = 5, b = 6;
    (a == b ? printf("%d\n", a);
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int n = 9;
    (n == 9 ? printf("Correct\n") : printf("Wrong\n"));
    return 0;
}
```

### [D] 尝试以下练习：

- (a) 从键盘输入任意年份，编写程序判断该年份是否为闰年。使用逻辑运算符 && 和 ||。

- (b) 从键盘输入任意字符，编写程序判断输入的字符是大写字母、小写字母、数字还是特殊符号。

下表显示了各种字符的 ASCII 值范围：

| 字符 | ASCII 值 |
| :--- | :--- |
| A – Z | 65 – 90 |
| a – z | 97 – 122 |
| 0 – 9 | 48 – 57 |
| 特殊符号 | 0 – 47, 58 – 64, 91 – 96, 123 - 127 |

- (c) 某种钢材的等级根据以下条件进行评定：
  - (i) 硬度必须大于 50
  - (ii) 碳含量必须小于 0.7
  - (iii) 抗拉强度必须大于 5600

等级如下：
如果满足所有三个条件，等级为 10
如果满足条件 (i) 和 (ii)，等级为 9
如果满足条件 (ii) 和 (iii)，等级为 8
如果满足条件 (i) 和 (iii)，等级为 7
如果只满足一个条件，等级为 6
如果没有满足任何条件，等级为 5

编写一个程序，要求用户输入所考虑钢材的硬度、碳含量和抗拉强度，并输出钢材的等级。

- (d) 如果从键盘输入三角形的三条边，编写程序检查三角形是否有效。如果两边之和大于三条边中最长的一边，则三角形有效。

- (e) 如果从键盘输入三角形的三条边，编写程序检查三角形是等腰三角形、等边三角形、不等边三角形还是直角三角形。

- (f) 在拳击中，拳击手的重量级别根据以下表格确定。编写一个程序，接收重量作为输入并打印拳击手的重量级别。

| 拳击手级别 | 磅重 |
| :--- | :--- |
| 蝇量级 | < 115 |
| 雏量级 | 115 - 121 |
| 羽量级 | 122 - 153 |
| 中量级 | 154 - 189 |
| 重量级 | >= 190 |

- (g) 在数字世界中，颜色以红绿蓝（RGB）格式指定，R、G、B 的值在 0 到 255 的整数尺度上变化。在印刷出版中，颜色以青品红黄黑（CMYK）格式提及，C、M、Y 和 K 的值在 0.0 到 1.0 的实数尺度上变化。编写一个程序，根据以下公式将 RGB 颜色转换为 CMYK 颜色：
- 白色 = Max(Red / 255, Green / 255, Blue / 255)

