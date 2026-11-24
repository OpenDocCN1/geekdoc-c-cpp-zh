

重新用这些术语定义后，将其转换为程序语句就变得相对简单，如下所示：

单击此处查看代码图片

```c
if ( (rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
    printf( "It's a leap year.\n");
```

子表达式周围的括号

```c
rem_4 == 0 && rem_100 != 0
```

不是必需的，因为表达式的求值方式本身就是这样。如果在这条测试前面添加一些语句来声明变量并允许用户从终端输入年份，你最终会得到一个判断年份是否为闰年的程序，如程序 5.5 所示。

## 程序 5.5 判断年份是否为闰年

单击此处查看代码图片

```c
// Program to determine if a year is a leap year
#include <stdio.h>
int main (void)
{
    int year, rem_4, rem_100, rem_400;
    printf ("Enter the year to be tested: ");
    scanf ("%i", &year);
    rem_4 = year % 4;
    rem_100 = year % 100;
    rem_400 = year % 400;
    if ( (rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
        printf ("It's a leap year.\n");
    else
        printf ("Nope, it's not a leap year.\n");
    return 0;
}
```

## 程序 5.5 输出

单击此处查看代码图片

```
Enter the year to be tested: 1955
Nope, it's not a leap year.
```

## 程序 5.5 输出（重新运行）

![](img/53cbcce157d8fbfeb3d05bfec667ca97_101_0.png)

```
Enter the year to be tested: 2000
It's a leap year.
```

## 程序 5.5 输出（第二次重新运行）

![](img/53cbcce157d8fbfeb3d05bfec667ca97_101_1.png)

```
Enter the year to be tested: 1800
Nope, it's not a leap year.
```

前面的例子展示了一个不是闰年的年份（因为不能被 4 整除，1955），一个是闰年的年份（因为能被 400 整除，2000），以及一个不是闰年的年份（因为能被 100 整除但不能被 400 整除，1800）。为了完成测试用例的运行，你还应该尝试一个能被 4 整除但不能被 100 整除的年份。这留作练习由你完成。

如前所述，C 语言在形成表达式方面给你提供了极大的灵活性。例如，在前面的程序中，你不必计算中间结果 rem_4、rem_100 和 rem_400——你可以直接在 if 语句中执行计算，如下所示：

![](img/53cbcce157d8fbfeb3d05bfec667ca97_101_2.png)

```c
if ( ( year % 4 == 0 && year % 100 != 0 ) || year % 400 == 0 )
```

使用空格来分隔各个运算符，仍然使前面的表达式可读。如果你决定不添加空格并删除不必要的括号组，你会得到一个如下所示的表达式：

![](img/53cbcce157d8fbfeb3d05bfec667ca97_101_3.png)

```c
if(year%4==0&&year%100!=0||year%400==0)
```

这个表达式完全有效，并且（信不信由你）与紧挨着其前面显示的表达式执行结果完全相同。显然，那些额外的空格在很大程度上有助于理解复杂表达式。

## 嵌套 if 语句

在 if 语句的一般格式中，请记住，如果括号内表达式的求值结果为 TRUE，则紧随其后的语句会被执行。这个程序语句完全可以是另一个 if 语句，如下面的语句所示：

单击此处查看代码图片

```c
if ( gameIsOver == 0 )
    if ( playerToMove == YOU )
        printf ( "Your Move\n" );
```

如果 gameIsOver 的值为 0，则会执行以下语句，即另一个 if 语句。这个 if 语句将 playerToMove 的值与 YOU 进行比较。如果两个值相等，则消息“Your Move”会在终端上显示。因此，printf 语句仅在 gameIsOver 等于 0 且 playerToMove 等于 YOU 时才会执行。事实上，这个语句也可以使用复合关系运算符以等价的方式表述，如下所示：

单击此处查看代码图片

```c
if ( gameIsOver == 0 && playerToMove == YOU )
    printf ( "Your Move\n" );
```

“嵌套” if 语句的一个更实际示例是，如果你在前面的示例中添加了一个 else 子句，如下所示：

单击此处查看代码图片

```c
if ( gameIsOver == 0 )
    if ( playerToMove == YOU )
        printf ( "Your Move\n" );
    else
        printf ( "My Move\n" );
```

此语句的执行过程如前所述。但是，如果 gameIsOver 等于 0 且 playerToMove 的值不等于 YOU，则会执行 else 子句。这会在终端上显示消息“My Move”。如果 gameIsOver 不等于 0，则会跳过紧随其后的整个 if 语句，包括其关联的 else 子句。

请注意，else 子句是与测试 playerToMove 值的 if 语句关联，而不是与测试 gameIsOver 值的 if 语句关联。一般规则是，else 子句始终与最后一个不包含 else 的 if 语句关联。

你可以进一步在前面示例的最外层 if 语句中添加一个 else 子句。如果 gameIsOver 的值不是 0，则会执行这个 else 子句。

单击此处查看代码图片

```c
if ( gameIsOver == 0 )
    if ( playerToMove == YOU )
        printf ("Your Move\n");
    else
        printf ("My Move\n");
else
    printf ("The game is over\n");
```

正确使用缩进在很大程度上有助于理解复杂语句的逻辑。

当然，即使你使用缩进来表示你认为 C 语言中语句会如何解释，它也可能并不总是与编译器实际解释语句的方式一致。例如，从前面的示例中删除第一个 else 子句

单击此处查看代码图片

```c
if ( gameIsOver == 0 )
    if ( playerToMove == YOU )
        printf ("Your Move\n");
else
    printf ("The game is over\n");
```

并不会导致语句按其格式所示进行解释。相反，该语句的解释如下

单击此处查看代码图片

```c
if ( gameIsOver == 0 )
    if ( playerToMove == YOU )
        printf ("Your Move\n");
else
    printf ("The game is over\n");
```

这是因为 else 子句与最后一个未关联 else 的 if 语句相关联。在这些情况下，你可以使用花括号来强制不同的关联，即当最内层的 if 不包含 else，但外层的 if 包含 else 时。花括号的作用是“关闭” if 语句。因此，

单击此处查看代码图片

```c
if ( gameIsOver == 0 ) {
    if ( playerToMove == YOU )
        printf ("Your Move\n");
}
else
    printf ("The game is over\n");
```

达到了预期效果，当 gameIsOver 的值不是 0 时，会显示消息“The game is over”。

## else if 构造

你已经看到，当你针对两个可能的条件进行测试时——要么数字是偶数，要么是奇数；要么年份是闰年，要么不是——`else` 语句就会发挥作用。但是，你必须做出的编程决策并不总是如此非黑即白。考虑编写一个程序的任务：如果用户输入的数字小于零，则显示 -1；如果输入的数字等于零，则显示 0；如果数字大于零，则显示 1。（这实际上就是通常所说的 `sign` 函数的实现。）显然，在这种情况下，你必须进行三次测试——以确定输入的数字是负数、零还是正数。我们简单的 `if-else` 构造在这里不起作用。当然，在这种情况下，你总是可以使用三个独立的 `if` 语句，但这个解决方案并不总是适用于一般情况——尤其是当所做的测试不是互斥的时候。

你可以通过在 `else` 子句中添加一个 `if` 语句来处理刚才描述的情况。因为跟在 `else` 后面的语句可以是任何有效的 C 程序语句，所以它看起来可以是另一个 `if`。因此，在一般情况下，你可以写成

```
if ( expression 1 )
    program statement 1
else
    if ( expression 2 )
        program statement 2
    else
        program statement 3
```

这实际上将 `if` 语句从二值逻辑决策扩展到了三值逻辑决策。你可以继续按照刚才所示的方式，将 `if` 语句添加到 `else` 子句中，以有效地将决策扩展到 `n` 值逻辑决策。

前面的构造使用非常频繁，因此通常被称为 `else if` 构造，并且通常与之前所示的格式不同，格式如下

```
if ( expression 1 )
    program statement 1
else if ( expression 2 )
    program statement 2
else
    program statement 3
```

后述的这种格式化方法提高了语句的可读性，并更清楚地表明正在做出三路决策。

程序 5.6 说明了 `else if` 构造的使用，通过实现前面讨论过的 `sign` 函数。

