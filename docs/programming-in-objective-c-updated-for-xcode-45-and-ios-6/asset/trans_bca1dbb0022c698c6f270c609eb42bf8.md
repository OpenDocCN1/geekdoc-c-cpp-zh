

## 条件运算符

如果 x 的值不小于零，则紧随 : 之后的表达式会被求值并赋给 a。因此，如果 x 大于或等于零，则 x * x，或 x，的值会被赋给 s。

作为条件运算符的另一个示例，以下语句将 a 和 b 的最大值赋给变量 max_value。

```
max_value = ( a > b ) ? a : b;
```

如果 : 后面的表达式（“else”部分）由另一个条件运算符组成，则可以实现 else if 子句的效果。例如，程序 6.6 中实现的 sign 函数可以使用两个条件运算符写在一行程序中，如下所示：

```
sign = ( number < 0 ) ? -1 : ( ( number == 0 ) ? 0 : 1 );
```

如果 number 小于零，则 sign 被赋值为 -1；如果 number 等于零，则 sign 被赋值为 0；否则，它被赋值为 1。前一个表达式中“else”部分周围的括号实际上是不必要的。这是因为条件运算符从右到左结合，这意味着在单个表达式中多次使用此运算符，例如在

```
e1 ? e2 : e3 ? e4 : e5
```

从右到左分组，因此求值如下：

```
e1 ? e2 : ( e3 ? e4 : e5 )
```

条件表达式不必用于赋值语句的右侧——它们可以用于任何可以使用表达式的情况。这意味着你可以在不先将其赋给变量的情况下，使用 NSLog 语句显示变量 number 的符号，如下所示：

```
NSLog ( @"sign = %i", ( number < 0 ) ? -1 :
      ( number == 0 ) ? 0 : 1 );
```

在 Objective-C 中编写预处理器宏时，条件运算符非常方便。你可以在第 12 章“预处理器”中详细了解这一点。

## 练习

- 1. 编写一个程序，提示用户输入两个整数值。测试这两个数字以确定第一个是否能被第二个整除，然后在终端显示适当的消息。

- 2. 程序 6.8 即使输入了无效运算符或尝试除以零，也会显示累加器中的值。修复该问题。

- 3. 修改 Fraction 类的 print 方法，使整数按其本身显示（因此分数 5/1 应仅显示为 5）。同时修改该方法，使分子为 0 的分数仅显示为零。

## 130 第 6 章：做出决策

- 4. 编写一个充当简单打印计算器的程序。程序应允许用户输入以下形式的表达式：number operator 程序应识别以下运算符：+ - * / S E  S 运算符告诉程序将累加器设置为输入的数字，E 运算符告诉程序执行结束。算术运算在累加器的内容上执行，键入的数字作为第二个操作数。以下是示例运行，展示程序应如何工作：

```
Begin Calculations
10 S           Set Accumulator to 10
= 10.000000    Contents of Accumulator
2 /            Divide by 2
= 5.000000     Contents of Accumulator
55 -
= -50.00000    Subtract 55
100.25 S       Set Accumulator to 100.25
= 100.250000
4 *            Multiply by 4
= 401.000000
0 E            End of program
= 401.000000
End of Calculations.
```

确保程序检测除以 0 并检查未知运算符。使用程序 6.8 中开发的 Calculator 类进行计算。

- 5. 我们开发了程序 5.9 来反转从终端输入的整数的数字。但是，如果输入负数，该程序无法正常工作。找出这种情况下会发生什么，然后修改程序以正确处理负数。也就是说，例如，如果输入数字 -8645，程序的输出应为 5468-。

- 6. 编写一个程序，从终端读取一个整数，提取并以英文显示该整数的每个数字。因此，如果用户输入 932，程序应显示以下内容：nine three two

（请记住，如果用户仅输入 0，则显示 zero）。注意：这个练习很难！

## 练习 131

- 7. 程序 6.10 有几处低效之处。一种低效源于检查偶数。因为任何大于 2 的偶数显然不可能是质数，因此程序可以简单地跳过所有偶数作为可能的质数和可能的除数。内层 for 循环也很低效，因为 p 的值始终被 2 到 p-1 的所有 d 值除。如果你在 for 循环的条件中添加对 isPrime 值的测试，可以避免这种低效。这样一来，你可以设置 for 循环，只要未找到除数且 d 的值小于 p，循环就继续。修改程序 6.10 以包含这两项更改；然后运行程序以验证其操作。

## 关于类的更多内容

在本章中，你将继续学习如何使用类和编写方法。你还将应用上一章学到的一些概念，例如编译程序、循环、做出决策和处理表达式。首先，我们讨论将程序拆分为多个文件，以便更轻松地处理较大的程序。

### 分离接口和实现文件

是时候习惯将类声明和定义放在单独的文件中了。

如果你使用 Xcode，请启动一个名为 FractionTest 的新项目。将以下程序键入文件 FractionTest.m 中：

### 程序 7.1 主测试程序：FractionTest.m

```objc
#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *myFraction = [[Fraction alloc] init];

    // set fraction to 1/3
    [myFraction setNumerator: 1];
    [myFraction setDenominator: 3];

    // display the fraction
    NSLog (@"The value of myFraction is:");
    [myFraction print];
    [myFraction release];

    [pool drain];
    return 0;
}
```

## 134 第 7 章 关于类的更多内容

请注意，此文件不包含 Fraction 类的定义。但是，它确实导入了一个名为 Fraction.h 的文件。

通常，类声明（即 @interface 部分）放在其自己的文件中，名为 class.h。定义（即 @implementation 部分）通常放在同名文件中，使用 .m 扩展名。因此，让我们将 Fraction 类的声明放在文件 Fraction.h 中，定义放在 Fraction.m 中。

在 Xcode 中执行此操作，从文件菜单中选择新建文件。在左侧窗格中，选择 Cocoa。在右上角窗格中，选择 Objective-C 类。你的窗口应如图 7.1 所示。

单击下一步。将文件名键入为 Fraction.m。保留“同时创建 Fraction.h”复选框处于选中状态。此文件的位置应与包含 FractionTest.m 文件的文件夹相同。你的窗口应如图 7.2 所示。

![](img/baa6a987bf81f56f303131b940ee64a8_144_0.png)

图 7.1 Xcode 新建文件菜单。

现在单击完成。Xcode 已向项目添加了两个文件：Fraction.h 和 Fraction.m。图 7.3 显示了这一点。

在这里我们不使用 Cocoa，因此更改文件 Fraction.h 中读取为

```
#import <Cocoa/Cocoa.h>
```

为

```
#import <Foundation/Foundation.h>
```

![](img/baa6a987bf81f56f303131b940ee64a8_145_0.png)

图 7.2 向项目添加新类。

![](img/baa6a987bf81f56f303131b940ee64a8_145_1.png)

图 7.3 Xcode 为新类创建文件。

在同一文件（Fraction.h）中，你现在将输入 Fraction 类的接口部分，如程序 7.1 所示：

### 程序 7.2 接口文件 Fraction.h

```
// Fraction.h
// FractionTest
//
// Created by Steve Kochan on 7/5/08.
// Copyright 2008 __MyCompanyName__. All rights reserved.
//
#import <Foundation/Foundation.h>
// The Fraction class
@interface Fraction : NSObject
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
```

接口文件告诉编译器（以及其他程序员，你稍后会了解）Fraction 类的样子：它包含名为 numerator 和 denominator 的两个实例变量，两者都是整数。它还有六个实例方法：print、setNumerator:、setDenominator:、numerator、denominator 和 convertToNum。前三个方法不返回值，接下来两个返回 int，最后一个返回 double。setNumerator: 和 setDenominator: 方法各接受一个整数参数。

Fraction 类实现的详细信息在文件 Fraction.m 中。

### 程序 7.1 实现文件：Fraction.m

```
// Fraction.m
// FractionTest
//
// Created by Steve Kochan on 7/5/08.
// Copyright 2008 __MyCompanyName__. All rights reserved.
//
#import "Fraction.h"
```

