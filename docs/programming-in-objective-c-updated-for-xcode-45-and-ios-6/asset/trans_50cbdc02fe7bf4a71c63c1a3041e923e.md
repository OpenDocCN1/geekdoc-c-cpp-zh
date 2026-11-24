

值 3. 每次创建新对象时，它都会获得自己独特的一组实例变量。图 3.2 描绘了这一点。

根据哪个对象接收消息，会引用正确的实例变量。因此，这里每当 `setNumerator:` 在方法内部使用名称 `numerator` 时，都会引用 `frac1` 的分子：

```
[frac setNumerator: 2];
```

这是因为 `frac` 是消息的接收者。

![](img/baa6a987bf81f56f303131b940ee64a8_54_0.png)

图 3.2 唯一的实例变量

## 访问实例变量和数据封装

你已经看到，处理分数的方法如何直接通过名称访问两个实例变量 numerator 和 denominator。事实上，实例方法始终可以直接访问其实例变量。但是，类方法不能，因为它只处理类本身，而不是类的任何实例（想一想）。但是，如果你想从其他地方访问实例变量——例如，从你的 `main` 例程内部——该怎么办？你不能直接这样做，因为它们是隐藏的。它们对你隐藏这一事实是一项称为数据封装的关键概念。它使编写类定义的人能够扩展和修改类定义，而不必担心程序员（即类的用户）是否在摆弄类的内部细节。数据封装在程序员和类开发者之间提供了一个很好的绝缘层。

你可以通过编写特殊方法来检索实例变量的值，以干净的方式访问它们。例如，你将创建两个名为 `numerator` 和 `denominator` 的新方法，以访问消息接收者 `Fraction` 的相应实例变量。结果是相应的整数值，你将其返回。以下是两个新方法的声明：

```
-(int) numerator;
-(int) denominator;
```

以下是定义：

```
-(int) numerator
{
    return numerator;
}
-(int) denominator
{
    return denominator;
}
```

请注意，方法名称与它们访问的实例变量名称相同。这样做没有问题；事实上，这是常见做法。程序 3.4 测试你的两个新方法。

## 程序 3.4

```
// Program to access instance variables - cont'd

#import <Foundation/Foundation.h>
//--- @interface section ---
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
@end

//---- @implementation section ----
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
@end

//--- program section ----
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *myFraction = [[Fraction alloc] init];

    // Set fraction to 1/3
    [myFraction setNumerator: 1];
    [myFraction setDenominator: 3];

    // Display the fraction using our two new methods
    NSLog (@"The value of myFraction is: %i/%i",
           [myFraction numerator], [myFraction denominator]);
    [myFraction release];
    [pool drain];

    return 0;
}
```

## 程序 3.4 输出

myFraction 的值是 1/3

此 NSLog 语句显示向 myFraction 发送两条消息的结果：第一条用于检索其分子的值，第二条用于检索其分母的值：

```
NSLog (@"The value of myFraction is: %i/%i",
       [myFraction numerator], [myFraction denominator]);
```

顺便说一句，设置实例变量值的方法通常统称为设置器，而用于检索实例变量值的方法称为获取器。对于 Fraction 类，setNumerator: 和 setDenominator: 是设置器，而 numerator 和 denominator 是获取器。

## 注意

很快你将学习 Objective-C 2.0 的一个方便特性，它允许自动创建获取器和设置器方法。

我们还应该指出，还有一个名为 new 的方法，它结合了 alloc 和 init 的操作。因此，可以使用此行来分配并初始化一个新的 Fraction：

```
Fraction *myFraction = [Fraction new];
```

通常最好使用两步分配和初始化方法，以便在概念上理解正在发生两个不同的事件：你首先创建一个新对象，然后对其进行初始化。

## 总结

现在你知道如何定义自己的类、创建该类的对象或实例，以及向这些对象发送消息。我们将在后续章节中回到 Fraction 类。你将学习如何向方法传递多个参数、如何将类定义分成单独的文件，以及如何使用继承和动态绑定等关键概念。但是，现在是时候了解更多关于 Objective-C 中的数据类型和编写表达式的内容了。首先，尝试以下练习来测试你对本章重要要点的理解。

## 练习

- 1. 以下哪些是无效的名称？为什么？
  - Int playNextSong 6_05
  - __calloc Xx alphaBetaARoutine
  - clearScreen __1312 z
  - ReInitialize – A$

- 2. 基于本章中汽车的示例，想想你每天使用的一个对象。为该对象确定一个类，并编写你对该对象执行的五个操作。

- 3. 鉴于练习 2 中的列表，使用以下语法将列表重写为此格式：
  `[instance method];`

- 4. 假设你除了汽车还拥有一艘船和一辆摩托车。列出你将对每个对象执行的操作。这些操作之间有任何重叠吗？

- 5. 基于问题 4，假设你有一个名为 vehicle 的类和一个名为 myVehicle 的对象，它可以是 Car、Motorcycle 或 Boat。假设你编写了以下内容：
  ```
  [myVehicle prep];
  [myVehicle getGas];
  [myVehicle service];
  ```
  你能看到将一个操作应用于可能来自多个类之一的对象有什么好处吗？

- 6. 在 C 等过程式语言中，你思考操作，然后编写代码在各种对象上执行该操作。参考汽车示例，你可以在 C 中编写一个过程来清洗车辆，然后在该过程中编写代码来处理清洗汽车、清洗船只、清洗摩托车等等。如果你采用这种方法，然后想要添加一种新的车辆类型（参见上一个练习），你能看到使用这种过程式方法相对于面向对象方法的优点或缺点吗？

- 7. 定义一个名为 XYPoint 的类，用于保存笛卡尔坐标 (x, y)，其中 x 和 y 为整数。定义方法来分别设置点的 x 和 y 坐标并检索它们的值。编写一个 Objective-C 程序来实现你的新类并对其进行测试。

## 数据类型和表达式

### 数据类型和常量

你已经接触过 Objective-C 的基本数据类型 int。如你所记得，声明为 int 类型的变量只能用于包含整数值——即不包含小数位的值。

Objective-C 编程语言提供了三个其他基本数据类型：float、double 和 char。声明为 float 类型的变量可用于存储浮点数（包含小数位的值）。double 类型与 float 类型相同，只是精度大约高出一倍。最后，char 数据类型可用于存储单个字符，例如字母 a、数字字符 6 或分号（稍后将详细介绍）。

在 Objective-C 中，任何数字、单个字符或字符串都称为常量。例如，数字 58 表示一个常量整数值。字符串 @"Programming in Objective-C is fun!\n" 是字符串对象的一个示例。完全由常量值组成的表达式称为常量表达式。因此，这个表达式是常量表达式，因为表达式的每个项都是常量值：

```
128 + 7 - 17
```

但是，如果 `i` 被声明为整数变量，则这个表达式不表示常量表达式：

```
128 + 7 - 1
```

### int 类型

在 Objective-C 中，整数常量由一个或多个数字组成。序列前面的负号表示该值为负。值 158、-10 和 0 都是整数常量的有效示例。不允许在之间嵌入空格

