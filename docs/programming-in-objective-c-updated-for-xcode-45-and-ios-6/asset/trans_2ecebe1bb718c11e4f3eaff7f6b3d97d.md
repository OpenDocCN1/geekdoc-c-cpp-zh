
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
        return 1.0;
}
@end

请注意，接口文件通过以下语句导入到实现文件中：

#import "Fraction.h"

这样做是为了让编译器了解你为 Fraction 类声明的类和方法，并确保两个文件之间保持一致。同时请记住，你通常不需要在实现部分重新声明类的实例变量（虽然可以这样做），因此编译器需要从 Fraction.h 包含的接口部分获取这些信息。

还需要注意的是，导入的文件用一组双引号括起来，而不是 < 和 > 字符，这与 <Foundation/Foundation.h> 的情况不同。双引号用于本地文件（你创建的文件），而不是系统文件，它们告诉编译器在哪里查找指定的文件。使用双引号时，编译器通常首先在当前目录中查找指定的文件，然后在其他位置列表中查找。如果需要，你可以指定编译器实际搜索的位置。

以下是我们示例的测试程序，已输入到文件 FractionTest.m 中。

### 程序 7.1 主测试程序：FractionTest.m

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

请再次注意，测试程序 FractionTest.m 包含的是接口文件 Fraction.h，而不是实现文件 Fraction.m。现在你已将程序分成三个独立的文件。对于小型程序示例来说，这可能看起来是很多工作，但当你开始处理更大的程序并与其他程序员共享类声明时，其有用性将变得明显。

现在你可以和之前一样编译并运行程序：从“构建”菜单中选择“构建并运行”，或在主 Xcode 窗口中点击“构建并运行”图标。

如果你从命令行编译程序，请将两个 ".m" 文件名都提供给 Objective-C 编译器。使用 gcc 时，命令行如下所示：

gcc -framework Foundation Fraction.m FractionTest.m -o FractionTest

这将构建一个名为 FractionTest 的可执行文件。运行程序后的输出如下：

### 程序 7.1 FractionTest 输出

The value of myFraction is:
1/3

## 合成的访问器方法

从 Objective-C 2.0 开始，你可以让编译器自动为你生成 setter 和 getter 方法（统称为访问器方法）。截至目前，我们还没有向你展示如何这样做，因为让你亲自学习编写这些方法很重要。不过，这是语言提供的一个便利功能，因此是时候学习如何利用这一特性了。

第一步是在接口部分使用 @property 指令来标识你的属性。这些属性通常是你的实例变量。在我们的 Fraction 类中，两个实例变量 numerator 和 denominator 属于此类。以下是添加了新 @property 指令后的新接口部分。

@interface Fraction : NSObject
{
    int numerator;
    int denominator;
}
@property int numerator, denominator;
-(void) print;
-(void) setTo: (int) n over: (int) d;
-(double) convertToNum;
@end

请注意，我们不再包含 getter 和 setter 方法的定义：numerator、denominator、setNumerator: 和 setDenominator:。我们将让 Objective-C 编译器自动为我们生成或合成这些方法。如何实现？只需在实现部分使用 @synthesize 指令，如下所示：

#import "Fraction.h"
@implementation Fraction
@synthesize numerator, denominator;
-(void) print
{
    NSLog (@"%i/%i", numerator, denominator);
}

-(double) convertToNum
{
    if (denominator == 0)
        return (double) numerator / denominator;
    else
        return 1.0;
}

@end

以下行指示 Objective-C 编译器为列出的两个实例变量（numerator 和 denominator）中的每一个生成一对 getter 和 setter 方法：

@synthesize numerator, denominator;

一般来说，如果你有一个名为 x 的实例变量，在实现部分包含以下行会导致编译器自动合成一个名为 x 的 getter 方法和一个名为 setX 的 setter 方法。

@synthesize x;

虽然这里这可能看起来不是什么大事，但让编译器为你做这件事是值得的，因为生成的访问器方法将高效运行，并能在多线程、多机器、多核环境下安全运行。

现在回到程序 7.1，按指示对接口和实现部分进行更改，以便为你合成访问器方法。验证在不对 FractionTest.m 进行任何更改的情况下，程序仍然产生相同的输出。

## 使用点运算符访问属性

Objective-C 语言允许你使用更方便的语法来访问属性。要获取存储在 myFraction 中的 numerator 的值，你可以这样写：

[myFraction numerator]

这会向 myFraction 对象发送 numerator 消息，从而返回所需的值。从 Objective-C 2.0 开始，你还可以使用点运算符编写以下等效表达式：

myFraction.numerator

这里的通用格式是：

instance.property

你也可以使用类似的语法来赋值：

instance.property = value

这等同于编写以下表达式：[instance setProperty:value]

在程序 7.1 中，你使用以下两行代码将分数的分子和分母设置为 1/3：

[myFraction setNumerator: 1];
[myFraction setDenominator: 3];

编写相同两行的等效方式如下：

myFraction.numerator = 1;
myFraction.denominator = 3;

在本文的其余部分，我们将使用这些新特性来合成方法和访问属性。

## 方法的多个参数

让我们继续使用 Fraction 类并进行一些扩展。你已经定义了六个方法。最好能有一个方法通过单条消息同时设置分子和分母。你定义接受多个参数的方法，只需列出每个后续参数并加上冒号。这将成为方法名称的一部分。例如，名为 addEntryWithName:andEmail: 的方法接受两个参数，据推测是姓名和电子邮件地址。方法 addEntryWithName:andEmail:andPhone: 接受三个参数：姓名、电子邮件地址和电话号码。

一个用于同时设置分子和分母的方法可以命名为 setNumerator:andDenominator:，你可以这样使用它：

[myFraction setNumerator: 1 andDenominator: 3];

这还不错。而且这实际上是方法名称的第一选择。但我们可以想出一个更易读的方法名称。例如，setTo:over 怎么样？乍一看可能不太吸引人，但将这条消息与之前的消息进行比较，即将 myFraction 设置为 1/3：

[myFraction setTo: 1 over: 3];

我认为这读起来稍好一些，但选择权在你（有些人可能实际上更喜欢第一个名称，因为它明确引用了类中包含的实例变量名称）。同样，选择好的方法名对于程序可读性很重要。写出实际的消息表达式可以帮助你选择一个好的名称。

让我们把这个新方法用起来。首先，将 setTo:over: 的声明添加到接口文件中，如程序 7.2 所示。
