

一些程序员倾向于将 `++` 或 `--` 放在变量名之后，如 `n++` 或 `bean_counter--`。对于 `for` 语句中所示的示例，这是个人偏好的问题。但是，如你在第10章“指针”中将学到的，运算符的前置或后置特性在更复杂的表达式中使用时确实会起作用。

## 对齐输出

你可能在程序4.3的输出中注意到一个略显令人不安的地方，即第10个三角数并没有完全对齐在之前的三角数下方。这是因为数字10占用两个打印位置，而之前的n值（1到9）只占用一个打印位置。因此，值55在显示中实际上被“推后”一位。如果你用以下`printf()`语句替换程序4.3中的相应语句，可以纠正这个小问题。

Click here to view code image

```
printf ("%2i\n", n, triangularNumber);
```

要验证此更改是否奏效，以下是修改后程序的输出（我们将其称为程序4.3A）。

## 程序4.3A输出

| n | 1到n的和 |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |
| 6 | 21 |
| 7 | 28 |
| 8 | 36 |
| 9 | 45 |
| 10 | 55 |

对`printf()`语句的主要更改是包含字段宽度说明。字符`%2i`告诉`printf()`例程，你不仅想在该特定点显示整数的值，还希望显示的整数大小在显示中占用两列。任何通常占用少于两列的整数（即整数0到9）都会显示带前导空格。这称为_右对齐_。

因此，通过使用%2i的字段宽度说明，你保证至少使用两列来显示n的值，从而确保triangularNumber的值对齐。

如果要显示的值所需的列数超过字段宽度指定的列数，`printf()`将简单地忽略字段宽度说明，并使用显示该值所需的尽可能多的列。

字段宽度说明也可用于显示非整数值。你将在即将出现的程序中看到一些这方面的示例。

### 程序输入

**程序4.2**计算第200个三角数——仅此而已。如果你想改为计算第50个或第100个三角数，则必须返回并修改程序，使`for`循环执行正确的次数。你还必须更改`printf()`语句以显示正确的消息。

一个更简单的解决方案可能是，你可以以某种方式让程序询问你想计算哪个三角数。然后，在你提供答案后，程序可以为你计算所需的三角数。在C中，可以使用名为`scanf()`的例程来实现这样的解决方案。`scanf()`例程在概念上与`printf()`例程非常相似。`printf()`例程用于在终端显示值，而`scanf()`例程允许你将值键入_到_程序中。**程序4.4**询问用户应计算哪个三角数，接着计算该数字，然后显示结果。

## 程序4.4 向用户请求输入

Click here to view code image

```c
#include <stdio.h>

int main (void)
{
   int n, number, triangularNumber;

   printf ("What triangular number do you want? ");
   scanf ("%i", &number);

   triangularNumber = 0;

   for ( n = 1; n <= number; ++n )
      triangularNumber += n;

   printf ("Triangular number %i is %i\n", number,
          triangularNumber);
   return 0;
}
```

在程序4.4的输出中，用户键入的数字（100）以粗体显示，以将其与程序显示的输出区分开来。

## 程序4.4输出

Click here to view code image

```
What triangular number do you want? 100
Triangular number 100 is 5050
```

根据输出，数字100是由用户键入的。然后程序继续计算第100个三角数，并在终端显示结果5050。如果用户希望计算那些特定的三角数，他本可以键入数字10或30。

程序4.4中的第一个printf()语句用于提示用户键入一个数字。当然，提醒用户你想要输入什么总是件好事。消息打印后，将调用scanf()例程。传递给scanf()的第一个参数是格式字符串，它与printf()使用的格式字符串非常相似。在这种情况下，格式字符串告诉系统的不是要显示什么类型的值，而是要从终端读取什么类型的值。与printf()一样，%i字符用于指定整数值。

传递给scanf()例程的第二个参数指定存储用户键入值的位置。在此情况下，变量number前面的&字符是必要的。不过，不用担心它在这里的功能。第10章将详细讨论这个字符，它实际上是一个运算符。在scanf()函数调用中，始终记得在变量名前加上前导&。如果你忘记了，会导致不可预测的结果，并可能导致程序异常终止。

根据前面的讨论，你现在可以看到，程序4.4中的scanf()调用指定要从终端读取一个整数值并将其存储在变量number中。该值表示用户想要计算的特定三角数。

在键入此数字后（按下键盘上的“Return”或“Enter”键以表明数字输入已完成），程序接着计算所请求的三角数。这与程序4.2的做法相同——唯一的区别是，不再使用200作为限制，而是使用number。

计算所需的三角数后，将显示结果，程序执行随即完成。

## 注意

在带有小键盘的键盘上按Enter键可能不会将你输入的数字发送到程序。请改用键盘上的Return键。

计算所需的三角数后，将显示结果，程序执行随即完成。

## 嵌套for循环

程序4.4让用户可以灵活地让程序计算任何所需的三角数。但是，如果用户有一组要计算的五个三角数，她可以简单地执行五次程序，每次键入列表中下一个要计算的三角数。

实现这一相同目标的另一种方法，就学习C语言而言是一种更有趣的方法，就是让程序来处理这种情况。最好的方法是在程序中插入一个循环，只需重复整个计算系列五次。到目前为止，你知道for语句可用于设置这样的循环。程序4.5及其相关输出说明了这种技术。

## 程序4.5 使用嵌套for循环

Click here to view code image

```c
#include <stdio.h>

int main (void)
{
    int n, number, triangularNumber, counter;

    for ( counter = 1; counter <= 5; ++counter ) {
        printf ("What triangular number do you want? ");
        scanf ("%i", &number);

        triangularNumber = 0;

        for ( n = 1; n <= number; ++n )
            triangularNumber += n;

        printf ("Triangular number %i is %i\n", number,
               triangularNumber);
    }
    return 0;
}
```

## 程序4.5输出

Click here to view code image

```
What triangular number do you want? 12
Triangular number 12 is 78

What triangular number do you want? 25
Triangular number 25 is 325

What triangular number do you want? 50
Triangular number 50 is 1275

What triangular number do you want? 75
Triangular number 75 is 2850

What triangular number do you want? 83
Triangular number 83 is 3486
```

该程序包含两层for语句。最外层的for语句

Click here to view code image

```
for ( counter = 1; counter <= 5; ++counter )
```

指定程序循环将精确执行五次。可以看出，counter的值最初设置为1，并按1递增，直到它不再小于或等于5（换句话说，直到它达到6）。

与之前的程序示例不同，变量counter在程序的其他任何地方都没有使用。它的功能仅作为for语句中的循环计数器。尽管如此，因为它是一个变量，必须在程序中声明。

程序循环实际上由所有剩余的程序语句组成，如大括号所示。如果你按以下方式概念化该程序的操作，可能更容易理解：

Click here to view code image

```
For 5 times
{
    Get the number from the user.
```

