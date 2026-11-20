

- 如果 if 和 else 块中有多条语句，必须将它们括在 { } 内

```c
if ( condition )
{
   statement1 ; statement2 ;
}
else
{
   statement3 ; statement4 ;
}
```

- if 和 else 语句的默认作用域仅为下一条语句。因此，要执行多条语句，必须将它们写在一对花括号中。

- 条件是使用关系运算符 <、>、<=、>=、==、!= 构建的

- if 不一定总是与 else 关联。但是，else 必须始终与 if 关联

- if-else 语句可以嵌套在另一个 if-else 语句中

- a = b 是赋值。a == b 是比较

- 在 if ( a == b == c ) 中，a == b 的结果将与 c 进行比较

- 如果条件为真，则替换为 1；如果为假，则替换为 0

- 任何非零数均为真，0 为假

- ; 是空语句。执行时它不执行任何操作

## 更复杂的决策

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_70_0.png)

> "生活是复杂的，生活中的决策也是如此..."

如果我在大四成绩优异，且 GRE 和 TOEFL 成绩良好，且获得良好推荐，或者如果我找不到前景好的工作且家庭条件允许，那么我会考虑去美国读 MS。这种复杂的决策如何在 C 语言中实现？本章将向您展示如何实现...

## C 内容

- 逻辑运算符的使用 - 检查范围
  - else if 子句
- 逻辑运算符的使用 - 是/否问题
- ! 运算符
- 运算符优先级回顾
- 条件运算符
- 程序
- 练习
- KanNotes

我们都会遇到这种情况：要执行的操作取决于多个条件。例如，如果公司分配市中心位置、提供良好的薪酬待遇并允许 4 周的入职期，我将加入该公司。在编程中，执行的操作也可能基于多个条件的结果。可以使用逻辑运算符优雅地处理此类编程情况。本章探讨逻辑运算符的使用以及另一种称为条件运算符的运算符。

## 逻辑运算符的使用 - 检查范围

C 语言允许使用三个逻辑运算符，即 &&、|| 和 !。这些运算符应分别读作‘AND’、‘OR’和‘NOT’。其中，&& 和 || 运算符允许两个或多个条件。让我们看看它们在程序中如何使用。请考虑以下示例：

示例 4.1：学生在 5 门不同科目中获得的分数通过键盘输入。学生根据以下规则获得等级：

- 百分比大于或等于 60 - 一等
- 百分比在 50 到 59 之间 - 二等
- 百分比在 40 到 49 之间 - 三等
- 百分比小于 40 - 不及格

编写一个程序来计算学生获得的等级。

编写此示例程序有两种方法。这些方法如下所示。

```c
/* Method – 1 */
#include <stdio.h>
int main()
{
    int m1, m2, m3, m4, m5, per;
    printf("Enter marks in five subjects");
    scanf("%d %d %d %d %d", &m1, &m2, &m3, &m4, &m5);
    per = (m1 + m2 + m3 + m4 + m5) * 100 / 500;
    if (per >= 60)
        printf("First division\n");
    else
    {
        if (per >= 50)
            printf("Second division\n");
        else
        {
            if (per > 40)
                printf("Third division\n");
            else
                printf("Fail\n");
        }
    }
    return 0;
}
```

这是一个简单直接的程序。请注意，该程序使用了嵌套 if-else。尽管程序运行正常，但它有三个缺点：

- (a) 随着条件数量的增加，缩进层级也随之增加。结果，整个程序会向右延伸。以至于整个程序在屏幕上都无法完全显示。因此，如果程序出错，定位问题所在会变得困难。
- (b) 难以匹配对应的 if 和 else。
- (c) 难以匹配对应的花括号。

使用“逻辑运算符”可以消除上述所有三个问题。以下程序说明了这一点：

```c
/* Method - II */
#include <stdio.h>
int main()
{
    int m1, m2, m3, m4, m5, per;
    printf("Enter marks in five subjects");
    scanf("%d %d %d %d %d", &m1, &m2, &m3, &m4, &m5);
    per = (m1 + m2 + m3 + m4 + m5) / 500 * 100;
    if (per >= 60)
        printf("First division\n");
    if ((per >= 50) && (per < 60))
        printf("Second division\n");
    if ((per >= 40) && (per < 50))
        printf("Third division\n");
    if (per < 40)
        printf("Fail\n");
    return 0;
}
```

在第二个 if 语句中，&& 运算符用于组合两个条件。只有当两个条件都求值为真时，才会打印“Second division”。

上述三个缺点在此程序中都已克服。但是，该程序也有负面的一面。即使第一个条件为真，仍会检查所有其他条件。这会增加程序的执行时间。可以使用下一节讨论的 **else if** 子句来避免此问题。

## else if 子句

让我们现在使用 else if 块重写示例 4.1 的程序。

```c
/* else if ladder demo */
if (per >= 60)
    printf("First division\n");
else if (per >= 50)
    printf("Second division\n");
else if (per >= 40)
    printf("Third division\n");
else
    printf("Fail\n");
```

使用 if - else if - else 可以减少语句的缩进。这里，只有当所有条件都失败时，最后的 else 才会生效。因此，最后的 **else** 处理“以上都不是”的情况。

此外，如果某个条件满足，则不会检查其下的其他条件。如果所有条件都失败时无需采取明确操作，则可以省略 else 语句。

## 逻辑运算符的使用 - 是/否问题

逻辑运算符的另一个有用场景是，当我们想要编写最终结果只有两个答案（是或否）的复杂逻辑程序时。以下示例说明了这一点：

示例 4.2：一家公司在以下情况下为其司机投保：

- 如果司机已婚。
- 如果司机未婚、男性且年龄超过 30 岁。
- 如果司机未婚、女性且年龄超过 25 岁。

在所有其他情况下，司机不予投保。如果司机的婚姻状况、性别和年龄为输入，请编写程序来确定是否应为司机投保。

程序的最终结果是——要么应为司机投保，要么不应为司机投保。因此，可以使用逻辑运算符方便地编写程序。为此，让我们先确定应为司机投保的情况。它们是——司机已婚、司机是年龄超过 30 岁的未婚男性、司机是年龄超过 25 岁的未婚女性。由于所有这些情况都会导致司机投保，因此可以使用 && 和 || 将它们组合在一起，如下面的程序所示。

```c
/* Insurance of driver - using logical operators */
#include <stdio.h>
int main()
{
    char sex, ms;
    int age;
    printf("Enter age, sex, marital status");
    scanf("%d %c %c", &age, &sex, &ms);
    if ((ms == 'M') || (ms == 'U' && sex == 'M' && age > 30) ||
         (ms == 'U' && sex == 'F' && age > 25))
        printf("Driver should be insured\n");
    else
        printf("Driver should not be insured\n");
    return 0;
}
```

在此程序中，需要注意的是：

- 只有当括号内的条件之一求值为真时，才会为司机投保。
- 要使第二组括号中的表达式求值为真，表达式中由 && 分隔的每个条件都必须求值为真。
- 即使第二组括号中的某个条件求值为假，整个表达式也会求值为假。
- 上述最后两个论点也适用于第三组括号。

