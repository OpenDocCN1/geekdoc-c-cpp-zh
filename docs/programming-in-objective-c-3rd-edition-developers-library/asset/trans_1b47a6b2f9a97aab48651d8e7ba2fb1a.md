

你已经看到，模运算符 % 用于计算一个整数除以另一个整数的余数。这使得它成为判断一个整数是否能被 2 整除的理想运算符。如果除以 2 后的余数为 0，则它是偶数；否则，它是奇数。

现在让我们编写一个程序，判断用户输入的整数值是偶数还是奇数，并在终端显示相应的消息——参见程序 6.3。

## 程序 6.3

```
// Program to determine if a number is even or odd

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int  number_to_test, remainder;

    NSLog (@"Enter your number to be tested: ");
    scanf ("%i", &number_to_test);

    remainder = number_to_test % 2;

    if ( remainder == 0 )
        NSLog (@"The number is even.");

    if ( remainder != 0 )
        NSLog (@"The number is odd.");

    [pool drain];
    return 0;
}
```

## 程序 6.3 输出

请输入要测试的数字：
2455
该数字是奇数。

## 程序 6.3 输出（重新运行）

请输入要测试的数字：
1210
该数字是偶数。

输入数字后，计算除以 2 后的余数。第一个 if 语句测试该余数的值，看它是否等于零。如果是，则显示消息“The number is even.”。

第二个 if 语句测试余数，看它是否不等于零，如果是，则显示一条声明该数字是奇数的消息。

每当第一个 if 语句成功时，第二个必须失败，反之亦然。如果你还记得本节开头关于奇偶数的讨论，我们说过，如果一个数能被 2 整除，则它是偶数；否则，它是奇数。

在编写程序时，这个“else”概念被频繁要求，因此提供了一种特殊结构来处理这种情况。在 Objective-C 中，这被称为 if-else，其一般格式如下：

```
if ( expression )
    program statement 1
else
    program statement 2
```

if-else 实际上只是 if 语句一般格式的扩展。如果表达式求值的结果为真，则执行紧随其后的程序语句 1；否则，执行程序语句 2。在任何一种情况下，程序语句 1 或程序语句 2 会有一个被执行，但不会两个都执行。

你可以将 if-else 语句融入之前的程序中，用一个 if-else 语句替换两个 if 语句。你会看到，这个新的程序结构实际上有助于降低程序的复杂度，并提高其可读性。

## 程序 6.4

```
// Determine if a number is even or odd (Ver. 2)

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int number_to_test, remainder;

    NSLog (@"Enter your number to be tested:");
    scanf ("%i", &number_to_test);

    remainder = number_to_test % 2;

    if ( remainder == 0 )
        NSLog (@"The number is even.");
    else
        NSLog (@"The number is odd.");

    [pool drain];
    return 0;
}
```

## 程序 6.4 输出

请输入要测试的数字：
1234
该数字是偶数。

## 程序 6.4 输出（重新运行）

请输入要测试的数字：
6551
该数字是奇数。

不要忘记，双等号 (==) 是相等性测试，而单等号是赋值运算符。忘记这一点并在 if 语句中意外使用赋值运算符，可能会带来很多麻烦。

## 复合关系测试

在本章中，你迄今使用的 if 语句建立了两个数字之间的简单关系测试。程序 6.1 将 number 的值与零进行比较，而程序 6.2 将分数的分母与零进行比较。有时，设置更复杂的测试是可取的，甚至是必要的。例如，假设你想统计考试成绩在 70 到 79 之间（包含两端）的分数数量。在这种情况下，你希望将分数的值不仅与一个极限进行比较，而是与两个极限 70 和 79 进行比较，以确保它在指定范围内。

Objective-C 语言提供了执行这类复合关系测试所需的机制。复合关系测试只是一个或多个简单关系测试，通过逻辑 AND 或逻辑 OR 运算符连接而成。这些运算符分别由字符对 && 和 ||（两个竖线字符）表示。例如，以下 Objective-C 语句仅在 grade 的值大于等于 70 且小于等于 79 时，才会使 grades_70_to_79 的值加 1：

```
if ( grade >= 70 && grade <= 79 )
++grades_70_to_79;
```

类似地，以下语句会在 index 小于 0 或大于 99 时执行 NSLog 语句：

```
if ( index < 0 || index > 99 )
NSLog (@"Error: index out of range");
```

复合运算符可用于在 Objective-C 中形成极其复杂的表达式。Objective-C 语言赋予程序员在形成表达式时的终极灵活性，但这种灵活性往往是程序员滥用的功能。更简单的表达式几乎总是更易于阅读和调试。

在形成复合关系表达式时，请大量使用括号来帮助提高表达式的可读性，并避免因为对逻辑或表达式中运算符优先级的错误假设而惹上麻烦。（&& 运算符的优先级低于任何算术或关系运算符，但高于 || 运算符。）空格也有助于提高表达式的可读性。在 == 和 || 运算符周围加上额外的空格，可以直观地将这些运算符与它们连接的表达式区分开来。

为了说明在实际程序示例中使用复合关系测试，让我们编写一个程序来测试一年是否是闰年。我们都知道，如果一年能被 4 整除，则它是闰年。然而，你可能没有意识到，能被 100 整除的年份不是闰年，除非它也能被 400 整除。

试着思考如何为这种条件设置测试。首先，你可以计算年份除以 4、100 和 400 后的余数，并将这些值分别赋给命名适当的变量，例如 rem_4、rem_100 和 rem_400。然后，你可以测试这些余数，以确定是否满足闰年的所需条件。

如果我们重新表述之前对闰年的定义，可以说，如果一年能被 4 整除但不能被 100 整除，或者能被 400 整除，则它是闰年。停下来片刻，思考这句话，并验证它是否与之前陈述的定义等效。既然我们已用这些术语重新表述了定义，将其转换为程序语句就变成了一项相对简单的任务，如下所示：

```
if ( (rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
    NSLog (@"It's a leap year.");
```

以下子表达式周围的括号不是必需的：

```
rem_4 == 0 && rem_100 != 0
```

这是因为表达式无论如何都会以这种方式求值：请记住，&& 的优先级高于 ||。

事实上，在这个特定示例中，以下测试同样有效：

```
if ( rem_4 == 0 && rem_100 != 0 || rem_400 == 0 )
```

如果在测试前添加一些语句来声明变量，并使用户能够从终端输入年份，你就会得到一个判断年份是否为闰年的程序，如程序 6.5 所示。

## 程序 6.5

```
// This program determines if a year is a leap year

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int year, rem_4, rem_100, rem_400;

    NSLog (@"Enter the year to be tested: ");
    scanf ("%i", &year);
```
