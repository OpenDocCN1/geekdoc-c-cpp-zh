

5. 一个 C 程序有以下声明

```c
#include <stdio.h>
int main()
{
    int a = 124;
    int b = 250;
    float f = 1.25;
    float e = 1.25E+1;
    char r = 1;
    char s = 'p';
}
```

求当 x = expression 时 x 的值，依次将以下内容代入 expression。每次代入时，假设之前没有进行其他操作，初始值保持不变：

- (a) +++
- (c) b--
- (e) a += b
- (g) f/e
- (i) a * b
- (k) r == s
- (m) f += e
- (o) f * e
- (q) 3 + a / 4 + b / 25 - 10
- (s) a < b
- (u) a * 2 + 2 * a / b
- (w) r + 32
- (y) (a > b) || (b > 200)
- (i) (b > a) && (e >= f) && (s >= r)
- (iii) !(b > a)
- (v) a * a + b * b + 2 * a * b
- (vii) 2 * (r *= s) * a = a.

- (b) --a
- (d) - b
- (f) a -= b
- (h) f % e
- (j) a / b
- (l) r != s
- (n) f -= e
- (p) a * b * 10
- (r) f + 3.5 / 0.7 - 2.1 * e / 10
- (t) a != b
- (v) r != s
- (x) (a > b) && (b > 200)
- (z) (e >= f) && (s != 's')
- (ii) (e == f) || ((b == a)) || ((s == 'p'))
- (iv) !(r == 1)
- (vi) (r - s)

6. (a) 编写程序求一元二次方程 ax² + bx + c = 0 的根

提示：Root1 = (-b + (b² - 4ac ) / 2a Root2 = (-b - (b² - 4ac) / 2a

- (b) 判断一元二次方程的根是否为实数。
- (c) 判断方程是否只有虚根。
- (d) 判断方程何时有两个相等的根。

- 7. 编写程序判断给定的小于 11 的无符号整数是否为质数。
- 8. 编写程序判断给定整数是否能被另一个整数整除。
- 9. 编写程序判断一个数是否能被 2、3、4、5 和 6 整除。
- 10. 编写程序将两个浮点数相乘，并以指数计数法输出 double 类型的乘积。

## 第 6 章 决策控制结构

### 章节目标

在本章中，我们将学习以下内容：

- [ ] if 语句
- [ ] if...else 语句
- [ ] if...else 语句的嵌套
- [ ] 与逻辑运算符结合使用
- [ ] 条件运算符或三元运算符

第 1 章讨论了指令流的选择模式。它与严格按顺序执行指令形成对比。在解决某些问题时，根据特定事件或结果的发生，我们可以遵循不同的程序执行路径。if 和 else 关键字在程序不同段落之间进行分支时非常方便。C 语言的语法清晰明确，用于处理分支操作。我们将讨论 C 语言提供的分支结构。关系运算符和逻辑运算符可与分支结构结合使用。在本章中，我们还将学习三元运算符。

### if 语句

if 语句的语法如下。

```
if (condition)
{statements}
```

如果条件为真，则 if 后面的单个语句或语句组将被执行。如果要执行多个语句，则将语句括在花括号内。如果是单个语句，则不需要花括号。注意，条件应括在圆括号内。如果条件为假，则将执行 `if` 语句所属语句之后的下一条语句。示例 E6x1 将使概念清晰。程序执行时，从键盘输入两个整数。如果它们相等，则程序将打印 "you typed equal numbers"，否则不打印任何内容。

```c
/*Example E6x1
This program demonstrates the use of if*/
#include <stdio.h>
int main()
{
    unsigned int a,b;
    printf ("enter two integers\n");
    scanf("%u %u", &a, &b);
    if (a==b)
    {
        printf("you typed equal numbers\n");
    }
}
```

每个左花括号都必须有匹配的右花括号。在上面的示例中，第一个右花括号对应 `if` 语句，第二个对应 `main` 函数。先输入两个相等的无符号整数来执行程序。您将得到以下输出。

```
enter two integers
56 56
you typed equal numbers
```

满意后，您可以尝试输入不相等的数字。您将不会收到任何消息。

### if...else 语句

在上面的程序中，当数字不相等时，我们没有收到任何消息；可以通过使用 `else` 语句来避免这种情况。

`if...else` 的用法如下。

```
if (condition true)
{
statements s1
}
else
{
statements s2
}
statements s3;
```

`else` 语句总是与 `if` 关联。

如果条件为真，则将执行语句 `s1`。执行它们后，程序将跳过 `else` 块，控制转到 `else` 块之后的语句 `s3`。

如果条件为假，则将执行 `else` 块中的语句，即 s2，随后执行语句 s3。

当条件为假时，语句 s1 根本不会被执行。花括号的使用清楚地表明哪些语句属于 `if` 块，哪些属于 `else` 块。

示例 E6x2 说明了 if...else 的用法。

```c
/*Example E6x2
This program demonstrates use of if... else*/
#include <stdio.h>
int main()
{
    unsigned int a,b;
    printf ("enter two integers\n");
    scanf("%u%u", &a, &b);
    if (a==b)
    {
        printf("you typed equal numbers\n");
    }
    else
    {
        printf("numbers not equal\n");
    }
}
```

> 当输入不相等的数字时，程序的输出如下：
> enter two integers
> 17 13
> numbers not equal

### if...else 语句的嵌套

在迄今看到的两个示例中，我们见证了单个 `if` 语句的使用。在前一个示例中，我们看到了 `if` 后跟 `else`。但是，程序中 `if` 使用的次数没有限制。这也适用于 `else`，但 `else` 只能跟在 `if` 语句之后。

因此，程序中可以有以下内容：

```
{
if (condition)
{
if (condition2)
{statements-s1}
else
if (condition3)
{statements-s2,}
}
else
{statements-s4}
statements-s5
}
```

这称为嵌套 if 和 else 语句。随着嵌套层级的增加，分析将变得困难，逻辑错误也会更频繁。

在上面的示例中，当 condition1 为假时，将执行 statements-s4。如果 condition1 为真且 condition2 也为真，则将执行 statements-s1。

如果 condition1 为真且 condition2 和 condition3 都为假，则将直接执行 statements-s5。请参见 if/循环嵌套的复杂性。作为良好的编程实践，应尽可能避免这种情况。

- 要执行 statements-s2
- condition1 必须为真；
- condition2 必须为假，
- 并且 condition3 必须为真。

尝试自己分析。解决上述问题有更好的方法，将在后面讨论。

示例：输入三个不相等的整数，分别称为 x、y 和 z。编写程序找出这三个数中最大的一个。

在编写程序之前，我们必须先编写算法。不应直接开始编程。

### 算法 6.1

查找三个整数中最大值的算法。

- 步骤 1. 打印提示输入三个整数的消息
- 步骤 2. 获取三个数字并将其存储在 &x、&y 和 &z 中。
- 步骤 3. 检查 x>y
- 步骤 4. 如果为假，转到步骤 9
- 步骤 5. 如果为真
- 步骤 6. 检查 x>z
- 步骤 7. 如果为真，输出 x 是最大的；结束
- 步骤 8. 如果为假，输出 z 是最大的；结束
- 步骤 9. 检查 y>z
- 步骤 10. 如果为真，输出 y 是最大的；结束
- 步骤 11. 否则，输出 z 是最大的。结束

让我们现在将这些步骤编码为 C 程序，即示例 E6x3。

```c
/*Example E6x3
This program demonstrates the use of the nested if... else*/
#include <stdio.h>
int main()
{
int x,y,z;
printf("enter three unequal integers\n");
scanf("%d%d%d", &x, &y, &z);
```

