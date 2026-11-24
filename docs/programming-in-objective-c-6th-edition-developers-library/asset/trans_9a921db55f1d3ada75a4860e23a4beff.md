
5. 程序 5.5 只允许用户输入五个不同的数字。修改该程序，使用户可以输入要计算的三角数的数量。

6. 在程序 5.2 到 5.5 中，将所有 `for` 语句的使用替换为等效的 `while` 语句。运行每个程序以验证两个版本是否相同。

7. 如果在程序 5.8 中输入一个负数会发生什么？试试看。

8. 编写一个程序，计算整数各位数字之和。例如，数字 2155 的各位数字之和为 2 + 1 + 5 + 5，即 13。程序应接受用户输入的任意整数。

## 6. 做出决策

任何编程语言的一个基本特性是其做出决策的能力。在执行循环语句以确定何时终止循环时，会进行决策。Objective-C 编程语言还提供了几种其他决策构造，本章将介绍这些构造：

- if 语句
- switch 语句
- 条件运算符

### if 语句

Objective-C 编程语言以一种称为 if 语句的语言构造形式提供了通用的决策功能。该语句的一般格式如下所示：

```
if ( expression )
program statement
```

想象一下，你可以将诸如“如果不下雨，那么我将去游泳”这样的语句翻译成 Objective-C 语言。使用前面的 if 语句格式，这在 Objective-C 中可能“写作”如下：

```
if ( it is not raining )
I will go swimming
```

if 语句用于根据指定条件规定程序语句（或语句，如果用大括号括起来）的执行。如果不下雨，我将去游泳。同样，在程序语句中

```
if ( count > MAXIMUM_SONGS )
[playlist maxExceeded];
```

只有当 count 的值大于 MAXIMUM_SONGS 的值时，maxExceeded 消息才会发送到 playlist；否则，它将被忽略。

一个实际的程序示例将有助于加深理解。假设你想编写一个程序，接受从键盘输入的整数，然后显示该整数的绝对值。计算整数绝对值的简单方法是，如果数字小于零，则对其取反。前一句中的“如果小于零”这句话表明程序必须做出决策。可以通过使用 if 语句来影响此决策，如下面的程序所示。

### 程序 6.1

单击此处查看代码图像

```
// Calculate the absolute value of an integer

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
@autoreleasepool {
    int number;
    NSLog (@"Type in your number: ");
    scanf ("%i", &number);
    if ( number < 0 )
        number = -number;
    NSLog (@"The absolute value is %i", number);
}
return 0;
}
```

### 程序 6.1 输出

单击此处查看代码图像

```
Type in your number:
-100
The absolute value is 100
```

### 程序 6.1 输出（重新运行）

单击此处查看代码图像

```
Type in your number:
2000
The absolute value is 2000
```

该程序运行了两次以验证其功能正常。当然，可能希望多运行几次程序以获得更高的信心，以便你知道它确实工作正确，但至少你知道你已经检查了程序决策的两种可能结果。

在向用户显示一条消息并将输入的整数值存储在 number 中后，程序测试 number 的值以查看它是否小于零。如果是，则执行以下程序语句，该语句对 number 的值取反。如果 number 的值不小于零，则会自动跳过此程序语句。（如果它已经是正数，你不想对其取反。）然后程序显示 number 的绝对值，程序执行结束。

让我们看看另一个使用 if 语句的程序。我们将向 Fraction 类添加一个名为 convertToNum 的方法。该方法将提供以实数表示的分数的值。换句话说，它将分子除以分母，并将结果作为双精度值返回。因此，如果你有分数 1/2，你希望该方法返回值 0.5。

此类方法的声明可能如下所示：

```
-(double) convertToNum;
```

这是你编写其定义的方式：

单击此处查看代码图像

```
-(double) convertToNum
{
    return numerator / denominator;
}
```

嗯，不完全是。按此定义，该方法实际上有两个严重问题。你能发现它们吗？

第一个问题与算术转换有关。回想一下，`numerator` 和 `denominator` 都是整数实例变量。那么当你除以两个整数时会发生什么？没错，它是作为整数除法执行的！如果你想转换分数 1/2，前面的代码会给你零！这可以通过在除法发生之前使用类型转换运算符将一个或两个操作数转换为浮点值来轻松纠正：

单击此处查看代码图像

```
(double) numerator / denominator
```

回想一下，该运算符的优先级相对较高，`numerator` 的值会在除法发生之前先转换为 `double`。此外，你不需要转换 `denominator`，因为算术转换规则会为你处理这一点。

该方法的第二个问题是，你应该检查除以零的情况。（你应该始终检查这一点！）调用此方法的人可能无意中忘记设置分数的分母，或者可能将分数的分母设置为零，你不希望程序异常终止。

`convertToNum` 方法的修改版本如下所示：

单击此处查看代码图像

```
-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}
```

我们决定，如果分数的 `denominator` 为零，则返回特殊值 `NAN`（代表 Not A Number）。该符号在名为 `math.h` 的系统头文件中定义，该头文件会自动导入到你的程序中。

让我们在程序 6.2 中使用这个新方法。

### 程序 6.2

单击此处查看代码图像

```
#import <Foundation/Foundation.h>

@interface Fraction: NSObject

-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
- (int) numerator;
- (int) denominator;
- (double) convertToNum;
@end

@implementation Fraction
{
    int numerator;
    int denominator;
}

- (void) print
{
    NSLog (@" %i/%i ", numerator, denominator);
}

- (void) setNumerator: (int) n
{
    numerator = n;
}

- (void) setDenominator: (int) d
{
    denominator = d;
}

- (int) numerator
{
    return numerator;
}

- (int) denominator
{
    return denominator;
}

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}
@end

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];
        Fraction *bFraction = [[Fraction alloc] init];

        [aFraction setNumerator: 1]; // 1st fraction is 1/4
        [aFraction setDenominator: 4];

        [aFraction print];
        NSLog (@" = ");
        NSLog (@"%g", [aFraction convertToNum]);

        [bFraction print]; // never assigned a value
        NSLog (@" = ");
        NSLog (@"%g", [bFraction convertToNum]);
    }
    return 0;
}
```

### 程序 6.2 输出

```
1/4
=
0.25
0/0
=
nan
```

将 aFraction 设置为 1/4 后，程序使用 convertToNum 方法将分数转换为十进制值。然后该值显示为 0.25。

在第二种情况下，bFraction 的值没有显式设置，因此其分子和分母初始化为零，这是实例变量的默认值。这解释了 print 方法的结果。它还导致 convertToNum 方法内部的 if 语句返回值 NAN，你会注意到 NSLog 实际上将其显示为 nan。

### if-else 构造

如果有人问你某个特定数字是偶数还是奇数，你很可能会通过检查该数字的最后一位来做出判断。如果该数字是 0、2、4、6 或 8，你会很容易地说明该数字是偶数。否则，你会声称该数字是奇数。

计算机确定某个特定数字是偶数还是奇数的更简单方法不是通过检查该数字的最后一位来看它是否是 0、2、4、6 或 8，而是简单地确定该数字是否能被 2 整除。如果是，则该数字是偶数；否则，它是奇数。

你已经看到模运算符 % 是如何用于计算一个整数除以另一个整数的余数的。这使得它成为确定整数是否能被 2 整除的完美运算符。如果除以 2 后的余数为 0，则它是偶数；否则，它是奇数。

现在让我们编写一个程序，确定用户输入的整数值是偶数还是奇数，然后在终端显示适当的消息；请参见程序 6.3。

### 程序 6.3

单击此处查看代码图像

```
// Program to determine if a number is even or odd
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        int number_to_test, remainder;
        NSLog (@"Enter your number to be tested: ");
