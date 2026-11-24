
else
    return NAN;
}
@end

使用 @property 指令后，您不再需要在实现部分中声明相应的实例变量。如果您愿意可以声明，但已不再必要；编译器会为您处理。

下面这行代码指示 Objective-C 编译器为两个属性 numerator 和 denominator 各生成一对 getter 和 setter 方法：

![](img/5c938370611bc26a999128688b854a97_144_0.png)

```
@synthesize numerator, denominator;
```

一般来说，如果您有一个名为 x 的属性，在实现部分中包含以下行会导致编译器自动合成名为 x 的 getter 方法和名为 setX: 的 setter 方法：

```
@synthesize x;
```

虽然这在这里可能看起来不是什么大事，但让编译器为您完成这项工作是值得的，因为生成的访问器方法将高效运行，并能在多线程、多机器、多核环境中安全运行。

> **注意**
> 
> 您不需要使用 @synthesize 指令。使用 @property 指令即可。编译器会自动为您生成 setter 和 getter。但是，请注意，如果省略 @synthesize，编译器将生成相应的实例变量，其名称以下划线 (_) 字符作为首字符。

现在请回到程序 7.1，按指示对接口和实现部分进行更改，以便为您合成访问器方法。验证不对 main.m 进行任何更改的情况下，程序仍能输出相同的结果。

## 使用点运算符访问属性

Objective-C 语言允许您使用更方便的语法访问属性。要获取存储在 myFraction 中的 numerator 的值，您可以这样写：

```
[myFraction numerator]
```

这会向 myFraction 对象发送 numerator 消息，从而返回所需的值。您也可以使用点运算符编写以下等效表达式：

```
myFraction.numerator
```

其一般格式如下：

```
instance.property
```

您也可以使用类似的语法来赋值：

```
instance.property = value
```

这等同于编写以下表达式：

```
[instance setProperty: value]
```

在程序 7.1 中，您使用以下两行代码将分数的 numerator 和 denominator 设置为 1/3：

```
[myFraction setNumerator: 1];
[myFraction setDenominator: 3];
```

编写这两行的等效方式如下：

```
myFraction.numerator = 1;
myFraction.denominator = 3;
```

在本文的其余部分，我们将使用这些新特性来合成方法和访问属性。

### 程序 7.2 主测试程序：main.m 展示点运算符的用法

点击此处查看代码图片

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *myFraction = [[Fraction alloc] init];

        // set fraction to 1/3 using the dot operator

        myFraction.numerator = 1;
        myFraction.denominator = 3;

        // display the fraction's numerator and denominator

        NSLog (@"The numerator is %i, and the denominator is %i",
               myFraction.numerator, myFraction.denominator);
    }

    return 0;
}
```

### 程序 7.2 FractionTest 输出

点击此处查看代码图片

```
The numerator is 1, and the denominator is 3
```

值得注意的是，您可以将点运算符与手动编写的方法一起使用，而不仅限于合成的方法。此外，如果您有一个名为 `numerator` 的 getter 方法，即使 numerator 未定义为属性，您仍可以在程序中编写 myFraction.numerator 这样的表达式。

**注意**

根据前面的讨论，请意识到，虽然编写 myFraction.print 这样的语句在语法上是正确的，但这不被视为良好的编程风格。点运算符本意是用于属性；通常用于设置/获取实例变量的值。执行其他工作的方法通常不使用点运算符来调用；传统的带括号的消息表达式是首选语法。

**注意**

如果您合成访问器方法，请不要将属性名称以 new、alloc、copy 或 init 等单词开头。这与编译器对将要合成的相应方法所做的假设有关，详情请参见第 17 章“内存管理和自动引用计数”。

**注意**

如果在程序 7.2 的 Fraction.m 中省略 @synthesize 指令，编译器将自动将底层实例变量分别命名为 _numerator 和 _denominator。在这种情况下，必须修改程序 7.2 的实现部分才能正确运行。

## 方法的多个参数

让我们继续使用 Fraction 类并进行一些扩展。您已定义了六个方法。最好能有一个方法通过单条消息同时设置 numerator 和 denominator。定义带有多个参数的方法非常简单，只需列出每个后续参数并加上冒号即可。这将成为方法名称的一部分。例如，名为 addEntryWithName:andEmail: 的方法接受两个参数，大概是姓名和电子邮件地址。addEntryWithName:andEmail:andPhone: 方法接受三个参数：姓名、电子邮件地址和电话号码。

一个同时设置 numerator 和 denominator 的方法可以命名为 setNumerator:andDenominator:，您可以这样使用它：

点击此处查看代码图片

```
[myFraction setNumerator: 1 andDenominator: 3];
```

这还不错。而且这实际上是方法名称的首选。但我们可以想出一个更易读的方法名称。例如，setTo:over: 怎么样？乍一看可能不太吸引人，但将这条消息与之前的消息进行比较，即将 myFraction 设置为 1/3：

```
[myFraction setTo: 1 over: 3];
```

我认为这读起来稍好一些，但选择权在您。（有些人可能实际上更喜欢第一个名称，因为它明确引用了类中包含的实例变量名称。）同样，选择好的方法名称对于程序可读性很重要。编写实际的消息表达式可以帮助您选择一个好的名称。

让我们使用这个新方法。首先，如程序 7.2 所示，将 `setTo:over:` 的声明添加到接口文件中。

### 程序 7.2 接口文件：Fraction.h

点击此处查看代码图片

```
#import <Foundation/Foundation.h>

// Define the Fraction class
@interface Fraction : NSObject

@property int numerator, denominator;

- (void) print;
- (void) setTo: (int) n over: (int) d;
- (double) convertToNum;

@end
```

接下来，将新方法的定义添加到实现文件中。

### 程序 7.2 实现文件：Fraction.m

点击此处查看代码图片

```
#import "Fraction.h"

@implementation Fraction

@synthesize numerator, denominator;

- (void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

- (double) convertToNum
{
    if (denominator != 0)
        return (double) numerator / denominator;
    else
        return NAN;
}

- (void) setTo: (int) n over: (int) d
{
    numerator = n;
    denominator = d;
}

@end
```

新的 setTo:over: 方法只是将其两个整数参数 n 和 d 赋值给分数的相应实例变量 numerator 和 denominator。

这是一个用于试用新方法的测试程序。

### 程序 7.2 测试文件：main.m

点击此处查看代码图片

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *aFraction = [[Fraction alloc] init];

        [aFraction setTo: 100 over: 200];
        [aFraction print];

        [aFraction setTo: 1 over: 3];
        [aFraction print];
    }

    return 0;
}
```

### 程序 7.2 输出

```
100/200
1/3
```

## 没有参数名称的方法

在创建方法名称时，参数名称实际上是可选的。例如，您可以这样声明方法：

```
-(int) set: (int) n: (int) d;
```

请注意，与之前的示例不同，这里没有为方法的第二个参数命名。该方法名为 set::，两个冒号表示该方法接受两个参数，尽管它们并非都有名称。

要调用 set:: 方法，请使用冒号作为参数分隔符，如下所示：

```
[aFraction set:1 :3];
```

编写新方法时省略参数名称不是良好的编程风格，因为这会使程序更难以理解，并使方法实际参数的目的不够直观。
