

现在点击保存。Xcode 已向你的项目添加了两个文件：Fraction.h 和 Fraction.m。图 7.3 显示了这一点。请注意，Xcode 在你的接口文件中插入了 @private 指令，并在实现文件中插入了两个“存根”方法。我们暂时忽略这些。

![](img/5fde706c2403471710635b881cbb8ab4_143_0.png)

图 7.3 Xcode 为新类创建文件。

在文件 Fraction.h 中，你现在将为 Fraction 类输入接口部分，如程序 7.1 所示：

## 程序 7.1 接口文件 Fraction.h

```
//
// Fraction.h
// FractionTest
//
// Created by Steve Kochan on 9/29/10.
// Copyright (c) ClassroomM, Inc. All rights reserved.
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

接口文件告诉编译器（以及其他程序员，你稍后将了解）Fraction 类长什么样。它包含两个名为 numerator 和 denominator 的实例变量，两者都是整数。它还具有六个实例方法：print、setNumerator:、setDenominator:、numerator、denominator 和 convertToNum。前三个方法不返回值；接下来两个返回 int，最后一个返回 double。setNumerator: 和 setDenominator: 方法各接受一个整数参数。

Fraction 类的实现细节应输入到文件 Fraction.m 中。

## 程序 7.1 实现文件：Fraction.m

```
// Fraction.m
// FractionTest
//
// Created by Steve Kochan on 9/29/10.
// Copyright (c) ClassroomM, Inc. All rights reserved.
//
#import "Fraction.h"

@implementation Fraction
-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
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
```

请注意，接口文件通过以下语句导入到实现文件中：

```
#import "Fraction.h"
```

这样做是因为我们将接口和实现部分分成了两个独立的文件。编译器将独立编译每个文件。当编译器处理包含实现部分的文件（即文件 `Fraction.m`）时，它需要知道类接口部分中的信息（例如其实例变量的名称和类型）。通过导入 .h 文件，编译器了解你为 `Fraction` 类声明的类和方法，并可以确保两个文件之间的一致性。

另一个需要注意的是，导入的文件用一组双引号括起来，而不是 < 和 > 字符，就像 `<Foundation/Foundation.h>` 的情况一样。双引号用于本地文件（你创建的文件），而不是系统文件，它们告诉编译器在哪里查找指定的文件。使用双引号时，编译器通常首先在项目目录中查找指定的文件，然后在其他位置列表中查找。如果需要，你可以为编译器指定不同的搜索位置。

再次注意，测试程序 `FractionTest.m`（在本章开头所示）包含接口文件 `Fraction.h`，而 *不* 包含实现文件 `Fraction.m`。当你需要在另一个文件中使用类时，接口部分提供了编译器需要知道的关于类的所有信息。实现部分包含方法的实际代码，Xcode 在构建应用程序时会负责将该代码与你编写的任何其他代码一起包含。

> **注意**
> 
> 事实上，代码可能实际上存储在其他地方，例如 Framework 库中，Xcode 在构建应用程序时会自动从库中提取它。

现在你的程序已分成三个独立的文件。对于小型程序示例来说，这可能看起来是很多工作，但当你开始处理较大的程序并与其他程序员共享类声明时，其有用性将变得明显。

你现在可以和以前一样编译和运行程序：从 Product 菜单中选择 Run，或者单击工具栏中的 Run 按钮。

如果你从命令行编译程序，请将两个 `.m` 文件名提供给 Objective-C 编译器。使用 gcc 时，命令行如下所示：

```
gcc -framework Foundation Fraction.m FractionTest.m -o FractionTest
```

这将构建一个名为 FractionTest 的可执行文件。运行程序后的输出如下：

## 程序 7.1 FractionTest 输出

```
The value of myFraction is:
1/3
```

## 合成的访问器方法

从 Objective-C 2.0 开始，你可以让编译器自动为你生成 setter 和 getter 方法（统称为 _访问器方法_）。截至目前，我们还没有向你展示如何这样做，因为你学习如何亲自编写这些方法很重要。然而，这是语言提供的一个便利功能，所以是时候学习如何利用这一特性了。

第一步是在接口部分使用 @property 指令来标识你的属性。这些属性通常是你的实例变量。在我们的 Fraction 类中，两个实例变量 numerator 和 denominator 属于此类。以下是添加了新 @property 指令的新接口部分。

```
@interface Fraction : NSObject
{
    int numerator;
    int denominator;
}

@property int numerator, denominator;

-(void) print;
-(double) convertToNum;
@end
```

请注意，我们不再包含 getter 和 setter 方法的定义：numerator、denominator、setNumerator: 和 setDenominator:。我们将让 Objective-C 编译器自动为我们生成或合成这些方法。如何做到这一点？只需在实现部分使用 @synthesize 指令，如所示。

```
#import "Fraction.h"

@implementation Fraction

@synthesize numerator, denominator;

- (void) print
{
    NSLog(@"%i/%i", numerator, denominator);
}

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}

@end
```

以下行告诉 Objective-C 编译器为列出的两个实例变量（numerator 和 denominator）中的每一个生成一对 getter 和 setter 方法：

```
@synthesize numerator, denominator;
```

通常，如果你有一个名为 x 的实例变量，在实现部分包含以下行会导致编译器自动合成一个名为 x 的 getter 方法和一个名为 setX 的 setter 方法：

```
@synthesize x;
```

虽然这在这里可能看起来不是什么大事，但让编译器为你做这件事是值得的，因为生成的访问器方法将高效运行，并能在多线程、多机器、多核环境下安全运行。

现在回到程序 7.1，按指示对接口和实现部分进行更改，以便为你合成访问器方法。验证在不对 FractionTest.m 进行任何更改的情况下，程序仍然输出相同的结果。

## 使用点运算符访问属性

Objective-C 语言允许你使用更方便的语法访问属性。要获取 myFraction 中存储的 numerator 的值，你可以这样写：

```
[myFraction numerator]
```

这会向 myFraction 对象发送 numerator 消息，从而返回所需的值。从 Objective-C 2.0 开始，你现在也可以使用点运算符编写以下等效表达式：

```
myFraction.numerator
```

