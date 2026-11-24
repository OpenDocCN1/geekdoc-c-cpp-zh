

5. 程序 5.5 只允许用户输入五个不同的数字。修改该程序，使用户可以输入要计算的三角数的个数。

6. 重写程序 5.2 到 5.5，将所有 for 语句的使用替换为等效的 while 语句。运行每个程序以验证两个版本是否相同。

7. 如果在程序 5.8 中输入一个负数会发生什么？试试看。

8. 编写一个程序，计算整数各位数字之和。例如，数字 2155 的各位数字之和为 2 + 1 + 5 + 5，即 13。程序应接受用户输入的任意整数。

本页故意留空

## 做出决策

任何编程语言的一个基本特性是其做出决策的能力。在执行循环语句以确定何时终止循环时，会进行决策。Objective-C 编程语言还提供了几种其他决策构造，本章将介绍这些构造：

- The if 语句
- The switch 语句
- 条件运算符

### The if 语句

Objective-C 编程语言以一种称为 `if` 语句的语言构造形式提供了通用的决策能力。该语句的一般格式如下所示：

```
if ( expression )
    program statement
```

想象一下，你可以将诸如“如果不下雨，那么我将去游泳”这样的语句翻译成 Objective-C 语言。使用前面的 `if` 语句格式，这在 Objective-C 中可能会“写成”如下形式：

```
if ( it is not raining )
    I will go swimming
```

The `if` 语句用于根据指定条件规定程序语句（或若用大括号括起来的多条语句）的执行。如果不下雨，我将去游泳。同样，在程序语句中

```
if ( count > MAXIMUM_SONGS )
    [playlist maxExceeded];
```

The `maxExceeded` 消息 _仅_ 在 `count` 的值大于 `MAXIMUM_SONGS` 的值时才发送给 `playlist`；否则，它将被忽略。

### 程序 6.1

```
// Calculate the absolute value of an integer

#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    int number;

    NSLog (@"Type in your number: ");
    scanf ("%i", &number);

    if ( number < 0 )
        number = -number;

    NSLog (@"The absolute value is %i", number);

    [pool drain];
    return 0;
}
```

### 程序 6.1 输出

```
Type in your number:
-100
The absolute value is 100
```

### 程序 6.1 输出（重新运行）

```
Type in your number:
2000
The absolute value is 2000
```

该程序运行了两次以验证其运行正常。当然，可能需要多运行几次程序以获得更高的信心，从而确保它确实工作正确，但至少你知道已经检查了程序决策的两种可能结果。

在向用户显示消息并将输入的整数值存储在 number 中后，程序测试 number 的值以查看它是否小于零。如果是，则执行以下程序语句，该语句对 number 的值取反。如果 number 的值不小于零，则自动跳过此程序语句。（如果它已经是正数，你不希望对其取反。）然后程序显示 number 的绝对值，程序执行结束。

让我们看看另一个使用 if 语句的程序。我们将为 Fraction 类添加一个名为 convertToNum 的方法。该方法将提供以实数表示的分数的值。换句话说，它将分子除以分母，并将结果作为双精度值返回。因此，如果你有分数 1/2，你希望该方法返回值 0.5。

此类方法的声明可能如下所示：

```
-(double) convertToNum;
```

编写其定义的方法如下：

```
-(double) convertToNum
{
    return numerator / denominator;
}
```

嗯，不完全是。按目前定义，这个方法实际上有两个严重问题。你能发现它们吗？第一个问题与算术转换有关。回想一下，numerator 和 denominator 都是整数实例变量。那么，当你除以两个整数时会发生什么？没错，这是整数除法！如果你想转换分数 1/2，之前的代码会给你零！这很容易通过使用类型转换运算符在除法进行之前将一个或两个操作数转换为浮点值来纠正：

```
(double) numerator / denominator
```

回想一下，该运算符的优先级相对较高，在除法发生之前，numerator 的值首先被转换为 double。此外，你不需要转换 denominator，因为算术转换规则会为你处理这一点。

此方法的第二个问题是，你应该检查除以零的情况（你应该始终检查这一点！）。调用此方法的人可能无意中忘记设置分数的分母，或者可能将分数的分母设置为零，你不希望程序异常终止。

convertToNum 方法的修改版本如下所示：

```
-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}
```

我们决定，如果分数的分母为零，则返回特殊值 NAN（代表 Not a Number）。该符号在名为 math.h 的系统头文件中定义，该头文件会自动导入到你的程序中。

让我们在程序 6.2 中使用这个新方法。

### 程序 6.2

```
#import <Foundation/Foundation.h>

@interface Fraction: NSObject
{
    int numerator;
    int denominator;
}

-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
-(int) numerator;
-(int) denominator;
-(double) convertToNum;
@end

@implementation Fraction
-(void) print
{
    NSLog (@"%i / %i", numerator, denominator);
}

-(void) setNumerator: (int) n
{
    numerator = n;
}

-(void) setDenominator: (int) d
{
    denominator = d;
}

-(int) numerator
{
    return numerator;
}

-(int) denominator
{
    return denominator;
}

-(double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}
@end

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];
    [aFraction setNumerator: 1]; // last fraction is 1/4
    [aFraction setDenominator: 4];
    [aFraction print];
    NSLog (@" = ");
    NSLog (@"%g", [aFraction convertToNum]);
    [bFraction print]; // never assigned a value
    NSLog (@" = ");
    NSLog (@"%g", [bFraction convertToNum]);
    [aFraction release];
    [bFraction release];
    [pool drain];
    return 0;
}
```

| 程序 6.2 输出 |
| --- |
| 1 / 4 |
| = |
| 0.25 |
| 0 / 0 |
| = |
| nan |

将 aFraction 设置为 1/4 后，程序使用 convertToNum 方法将分数转换为小数值。然后将该值显示为 0.25。

在第二种情况下，bFraction 的值没有显式设置，因此其分子和分母被初始化为零，这是实例变量的默认值。这解释了 print 方法的结果。它还导致 convertToNum 方法内部的 if 语句返回值 NAN，你会注意到 NSLog 实际上将其显示为 nan。

### The if-else 构造

如果有人问你某个特定数字是偶数还是奇数，你很可能会通过检查该数字的最后一位来判断。如果该数字是 0、2、4、6 或 8，你会很容易地说明该数字是偶数。否则，你会声称该数字是奇数。

计算机确定某个特定数字是偶数还是奇数的更简单方法，不是通过检查该数字的最后一位是否为 0、2、4、6 或 8，而是简单地确定该数字是否能被 2 整除。如果是，则该数字是偶数；否则，它是奇数。

