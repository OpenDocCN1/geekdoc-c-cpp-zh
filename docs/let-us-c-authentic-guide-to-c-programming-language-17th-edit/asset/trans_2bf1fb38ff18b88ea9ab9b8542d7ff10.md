

这里 == 是相等运算符，!= 是不等运算符。请注意，= 用于赋值，而 == 用于比较两个量。现在让我们通过一个示例来了解 if - else 和关系运算符在程序中的用法。

## 示例 3.1：购买某些物品时，如果购买数量超过 1000，则提供 10% 的折扣。如果通过键盘输入数量和每件价格，请编写一个程序来计算总费用。

下面给出了实现此逻辑的程序。

```
/* Calculation of total expenses */
#include <stdio.h>
int main( )
{
    int qty, dis ;
    float rate, tot ;
    printf( "Enter quantity and rate " ) ;
    scanf( "%d %f", &qty, &rate) ;
    if ( qty > 1000 )
        dis = 10 ;
    else
        dis = 0 ;
    tot = ( qty * rate ) - ( qty * rate * dis / 100 ) ;
    printf( "Total expenses = Rs. %f\n", tot ) ;
    return 0 ;
}
```

以下是与程序的一些示例交互。

```
Enter quantity and rate 1200 15.50
Total expenses = Rs. 16740.000000

Enter quantity and rate 200 15.50
Total expenses = Rs. 3100.000000
```

在程序的第一次运行中，条件评估为 true，因为 1200（qty 的值）大于 1000。因此，变量 dis 获得值 10。使用这个新值，计算并打印总费用。

在第二次运行中，条件评估为 false，因为 200（qty 的值）不大于 1000。因此，dis 这次获得值 0。因此，减号后面的表达式评估为零，从而不提供任何折扣。

注意 if 后面和 else 后面的语句是如何使用制表符缩进的。我们将在本书中采用这种样式。还要注意，如果在条件不成立时不希望执行任何操作，可以省略 else 及其所属的语句。

## if - else 中的多个语句

在程序中，可能会出现这种情况：当 if 后面的表达式满足时，我们希望执行多条语句。如果要执行这样的多条语句，则必须将它们放在一对花括号内，如下面的示例所示：

## 示例 3.2：在一家公司，员工的薪酬如下：

如果他的基本工资低于 1500 卢比，则 HRA = 基本工资的 10%，DA = 基本工资的 90%。如果他的工资等于或高于 1500 卢比，则 HRA = 500 卢比，DA = 基本工资的 98%。如果通过键盘输入员工的工资，请编写一个程序来计算他的总薪资。

实现此逻辑的程序如下所示。

```
/* Calculation of gross salary */
#include <stdio.h>
int main( )
{
    float bs, gs, da, hra ;
    printf( "Enter basic salary " ) ;
    scanf( "%f", &bs ) ;
    if ( bs < 1500 )
    {
        hra = bs * 10 / 100 ;
        da = bs * 90 / 100 ;
    }
    else
    {
        hra = 500 ;
        da = bs * 98 / 100 ;
    }
}
```

图 3.2 将帮助你理解程序中的控制流。

![](img/b89c7894022dcee44acd869c71d258b6_60_0.png)

## 图 3.2

关于该程序值得注意的几点...

- (a) if 之后直到（但不包括）else 之前的语句组称为“if 块”。同样，else 之后的语句构成“else 块”。
- (b) 注意，else 正好写在 if 的下方。if 块中的语句和 else 块中的语句都已向右缩进。本书贯穿遵循此格式约定，以便你更好地理解程序的工作原理。
- (c) 如果 if 块中只有一条语句要执行，else 块中也只有一条语句，我们本可以省略这对花括号。
- (d) if 和 else 的默认作用域是紧随其后的语句。要覆盖此默认作用域，必须使用一对花括号，如上例所示。

## 嵌套 if-else

在 if 块或 else 块中编写另一个 if-else 结构是完全可以的。这称为“嵌套”，如下面的代码片段所示：

```
if ( i == 1 )
    printf ( "You would go to heaven\n" ) ;
else
{
    if ( i == 2 )
        printf ( "Hell was created with you in mind\n" ) ;
    else
        printf ( "How about mother earth\n" ) ;
}
```

请注意，第二个 if-else 结构嵌套在第一个 else 块中。如果第一个 if 中的条件为 false，则检查第二个 if 中的条件。如果它也为 false，则执行第二个 else。

你可以观察到，每次将一个 if-else 结构嵌套在另一个 if-else 结构中时，它也会被缩进，以增加程序的清晰度。养成这种缩进习惯；否则，你最终会编写出没有人（包括你自己）在以后能轻松理解的程序。请注意，无论是否缩进程序，都不会改变程序中指令的执行流程。

在上述程序中，一个 if-else 出现在第一个 if 语句的“else 块”中。同样，在其他一些程序中，if-else 也可能出现在“if 块”中。if 和 else 嵌套的深度没有限制。

## 注意事项

虽然 if 语句中通常使用条件，但任何有效的表达式也可以。因此，以下所有 if 语句都是有效的。

```
if ( 5 )
    printf( "This works" ) ;
if ( a = 10 )
    printf( "Even this works" ) ;
if ( -5 )
    printf( "Surprisingly even this works" ) ;
```

请注意，在 C 语言中，非零值被视为 true，而 0 被视为 false。在第一个 if 中，表达式的值为 5，由于 5 是非零值，因此被视为 true。因此执行 printf( )。

在第二个 if 中，10 被赋值给 a，因此 if 现在简化为 if ( a ) 或 if ( 10 )。由于 10 是非零值，它为 true，因此 printf( ) 又开始工作。

在第三个 if 中，-5 是一个非零数，因此为 true。所以 printf( ) 又开始工作。即使将 -5 替换为像 3.14 这样的浮点数，也会被视为 true。因此问题不在于数字是整数还是浮点数，也不在于它是正还是负。问题在于它是零还是非零。

使用 if 语句时的另一个常见错误是在条件后写一个分号（;），如下所示。

```
scanf( "%d", &i ) ;
if ( i == 5 ) ;
    printf( "You entered 5\n" ) ;
```

分号会导致编译器将语句解释为如果你以如下方式编写：

```
if ( i == 5 ) ;
    printf( "You entered 5\n" ) ;
```

在这里，如果条件评估为 true，则 ;（空语句，执行时不做任何事情）会被执行，随后执行 printf( )。如果条件不成立，则直接执行 printf( )。因此，无论条件评估为 true 还是 false，**printf()** 都必定会被执行。请记住，编译器不会将其指出为错误，因为就语法而言，没有任何问题，但逻辑肯定已经出错。

![](img/b89c7894022dcee44acd869c71d258b6_63_0.png)

## 问题 3.1

如果通过键盘输入物品的成本价和售价，请编写一个程序来确定卖家是否盈利或亏损。同时确定他赚了多少利润或亏了多少。

### 程序

```
/* Calculate profit or loss */
#include <stdio.h>
int main( )
{
    int cp, sp ;
    printf ( "\nEnter cost price and selling price: " ) ;
    scanf ( "%f %f", &cp, &sp ) ;
    p = sp - cp ;
    l = cp - sp ;
    if ( p > 0 )
        printf ( "The seller made a profit of Rs. %f\n", p ) ;
    if ( p < 0 )
        printf ( "The seller incurred loss of Rs. %f\n", l ) ;
    if ( p == 0 )
        printf ( "There is no loss, no profit\n" ) ;
    return 0 ;
}
```

### 输出

```
Enter cost price and selling price: 25 15
The seller incurred loss of Rs. 10.000000
```

## 问题 3.2

通过键盘输入任意整数。编写一个程序来判断它是奇数还是偶数。

### 程序

```
/* Check whether a number is even or odd */
#include <stdio.h>
int main( )
{
    int n ;
    printf ( "\nEnter any number: " ) ;
    scanf ( "%d", &n ) ;
    if ( n % 2 == 0 )
        printf ( "The number is even\n" ) ;
    else
        printf ( "The number is odd\n" ) ;
    return 0 ;
}
```

### 输出

```
Enter any number: 45
The number is odd
```

## 问题 3.3

通过键盘输入任意年份。编写一个程序来确定该年份是否为闰年。

### 程序

```
/* Check whether a year is leap or not */
#include <stdio.h>
int main( )
{
    int yr ;
    printf ( "\nEnter a year: " ) ;
    scanf ( "%d", &yr ) ;
    if ( yr % 100 == 0 )
    {
```

