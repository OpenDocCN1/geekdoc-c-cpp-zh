

```
scanf ("%i", &number_to_test);

remainder = number_to_test % 2;

if ( remainder == 0 )
NSLog (@"The number is even.");

if ( remainder != 0 )
NSLog (@"The number is odd.");
}

return 0;
}
```

### 程序 6.3 输出

点击此处查看代码图像

```
Enter your number to be tested:
2455
The number is odd.
```

### 程序 6.3 输出（重新运行）

点击此处查看代码图像

```
Enter your number to be tested:
1210
The number is even.
```

在输入数字后，计算除以 2 后的余数。第一个 if 语句测试该余数的值，看它是否等于零。如果是，则显示消息 "The number is even."。

第二个 if 语句测试余数是否不等于零，如果是，则显示一条声明该数字为奇数的消息。

每当第一个 if 语句成功时，第二个必须失败，反之亦然。如果你还记得本节开头关于奇偶数的讨论，我们说过如果一个数能被 2 整除，则它是偶数；否则，它是奇数。

编写程序时，这个 "else" 概念非常常用，因此提供了一种特殊结构来处理这种情况。在 Objective-C 中，这称为 if-else，其一般格式如下：

```
if ( expression )
program statement 1
else
program statement 2
```

if-else 实际上只是 if 语句一般格式的扩展。如果表达式求值结果为真，则执行紧随其后的程序语句 1；否则，执行程序语句 2。在任何一种情况下，都会执行程序语句 1 或程序语句 2，但不会两者都执行。

你可以将 if-else 语句融入之前的程序中，用一个 if-else 语句替换两个 if 语句。你将看到这个新的程序结构实际上如何在某种程度上降低程序的复杂性，并提高其可读性。

### 程序 6.4

点击此处查看代码图像

```
// Determine if a number is even or odd (Ver. 2)

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number_to_test, remainder;

        NSLog (@"Enter your number to be tested:" );
        scanf ("%i", &number_to_test);

        remainder = number_to_test % 2;

        if ( remainder == 0 )
            NSLog (@"The number is even.");
        else
            NSLog (@"The number is odd.");
    }

    return 0;
}
```

### 程序 6.4 输出

点击此处查看代码图像

```
Enter your number to be tested:
1234
The number is even.
```

### 程序 6.4 输出（重新运行）

点击此处查看代码图像

```
Enter your number to be tested:
6551
The number is odd.
```

不要忘记，双等号 (==) 是相等性测试，而单等号是赋值运算符。忘记这一点并在 if 语句中意外使用赋值运算符可能会导致很多麻烦。

## 复合关系测试

本章迄今为止你使用的 if 语句在两个数字之间建立了简单的关系测试。程序 6.1 将 number 的值与零进行比较，而程序 6.2 将分数的分母与零进行比较。有时，设置更复杂的测试是可取的，甚至是必要的。例如，假设你想统计考试成绩在 70 到 79 之间（包含 70 和 79）的分数数量。在这种情况下，你希望将成绩值不仅与一个限度进行比较，而是与 70 和 79 两个限度进行比较，以确保它在指定范围内。

Objective-C 语言提供了执行这类复合关系测试所需的机制。复合关系测试只是一个或多个简单关系测试，通过逻辑 AND 或逻辑 OR 运算符连接而成。这些运算符分别由字符对 && 和 ||（两个竖线字符）表示。例如，以下 Objective-C 语句仅在 grade 的值大于或等于 70 且小于或等于 79 时，才会使 grades_70_to_79 的值加 1：

点击此处查看代码图像

```
if ( grade >= 70 && grade <= 79 )
    ++grades_70_to_79;
```

类似地，以下语句会在 index 小于 0 或大于 99 时导致执行 NSLog 语句：

点击此处查看代码图像

```
if ( index < 0 || index > 99 )
    NSLog (@"Error - index out of range") ;
```

复合运算符可用于在 Objective-C 中形成极其复杂的表达式。Objective-C 语言赋予程序员在形成表达式时的最大灵活性，但这种灵活性是程序员经常滥用的一种能力。更简单的表达式几乎总是更易于阅读和调试。

在形成复合关系表达式时，应大量使用括号以帮助表达式的可读性，并避免因为对或表达式中运算符优先级的错误假设而惹上麻烦。（&& 运算符的优先级低于任何算术或关系运算符，但高于 || 运算符。）空格也有助于提高表达式的可读性。在 && 和 || 运算符周围加上额外的空格，可以在视觉上将这些运算符与它们连接的表达式区分开来。

为了在实际程序示例中说明复合关系测试的用法，让我们编写一个程序来测试一年是否为闰年。我们都知道，如果一年能被 4 整除，则它是闰年。然而，你可能没有意识到的是，能被 100 整除的年份不是闰年，除非它也能被 400 整除。

试着思考一下如何为这种条件设置测试。首先，你可以计算年份除以 4、100 和 400 后的余数，并将这些值分别赋给命名适当的变量，例如 rem_4、rem_100 和 rem_400。然后，你可以测试这些余数，以确定是否满足闰年的所需标准。

如果我们重新表述之前对闰年的定义，可以说，如果一年能被 4 整除但不能被 100 整除，或者能被 400 整除，则它是闰年。停下来思考一下这句话，并验证它是否等同于之前陈述的定义。

既然我们已经用这些术语重新表述了定义，将其转换为程序语句就变成了一项相对简单的任务，如下所示：

点击此处查看代码图像

```
if ( rem_4 == 0 && rem_100 != 0 || rem_400 == 0 )
    NSLog (@"It's a leap year.");
```

以下子表达式周围的括号不是必需的：

```
rem_4 == 0 && rem_100 != 0
```

这是因为表达式无论如何都会以这种方式求值：记住 && 的优先级高于 ||。

事实上，在这个特定示例中，以下测试同样有效：

点击此处查看代码图像

```
if ( rem_4 == 0 && ( rem_100 != 0 || rem_400 == 0 ) )
```

如果在测试前添加一些语句来声明变量并使用户能够从终端输入年份，你就会得到一个确定年份是否为闰年的程序，如程序 6.5 所示。

### 程序 6.5

点击此处查看代码图像

```
// This program determines if a year is a leap year

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    @autoreleasepool {
        int year, rem_4, rem_100, rem_400;

        NSLog (@"Enter the year to be tested: ");
        scanf ("%i", &year);

        rem_4 = year % 4;
        rem_100 = year % 100;
        rem_400 = year % 400;

        if ( (rem_4 == 0 && rem_100 != 0) || rem_400 == 0 )
            NSLog (@"It's a leap year.");
        else
            NSLog (@"Nope, it's not a leap year.");
    }

    return 0;
}
```

### 程序 6.5 输出

