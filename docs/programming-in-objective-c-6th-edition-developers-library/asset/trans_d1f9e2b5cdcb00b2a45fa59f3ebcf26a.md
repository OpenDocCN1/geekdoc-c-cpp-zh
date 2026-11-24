

```objectivec
int main(int argc, char *argv[])
{
    @autoreleasepool {
        int numerator = 1;
        int denominator = 3;
        NSLog(@"The fraction is %i/%i", numerator, denominator);
    }
    return 0;
}
```

## 程序 3.1 的输出

```
The fraction is 1/3
```

在程序 3.1 中，分数由其分子和分母表示。在 @autoreleasepool 指令之后，main 中的两行都将变量 numerator 和 denominator 声明为整数，并分别赋初值 1 和 3。这等同于以下行：

```objectivec
int numerator, denominator;
numerator = 1;
denominator = 3;
```

我们通过将 1 存储在变量 numerator 中、将 3 存储在变量 denominator 中来表示分数 1 / 3。如果你需要在程序中存储大量分数，这可能会很麻烦。每次想要引用分数时，都必须引用对应的分子和分母。对这些分数进行操作也同样别扭。

如果能将分数定义为单个实体，并用单个名称（如 myFraction）来统一引用其分子和分母，那就更好了。在 Objective-C 中可以做到这一点，这始于定义一个新类。

程序 3.2 使用名为 Fraction 的新类复制了程序 3.1 的功能。下面是该程序，随后是有关其工作原理的详细说明。

## 程序 3.2

单击此处查看代码图像

```objectivec
// Program to work with fractions - class version
#import <Foundation/Foundation.h>
// ---- @interface section ----
@interface Fraction: NSObject
- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
@end
```

```objectivec
//--- @implementation section ---
@implementation Fraction
{
    int numerator;
    int denominator;
}
- (void) print
{
    NSLog(@"%i/%i", numerator, denominator);
}
- (void) setNumerator: (int) n
{
    numerator = n;
}
- (void) setDenominator: (int) d
{
    denominator = d;
}
@end
```

```objectivec
//--- program section ---
int main(int argc, char *argv[])
{
    @autoreleasepool {
        Fraction *myFraction;

        // Create an instance of a Fraction

        myFraction = [Fraction alloc];
        myFraction = [myFraction init];

        // Set fraction to 1/3

        [myFraction setNumerator: 1];
        [myFraction setDenominator: 3];

        // Display the fraction using the print method

        NSLog(@"The value of myFraction is:");
        [myFraction print];
    }
    return 0;
}
```

## 程序 3.2 的输出

myFraction 的值是：
1/3

从程序 3.2 中的注释可以看出，该程序在逻辑上分为三个部分

- @interface 部分
- @implementation 部分
- 程序部分

@interface 部分描述类及其方法，而 @implementation 部分包含实现接口部分中声明的方法的实际代码。程序部分包含用于执行程序预定用途的程序代码。

> **注意**
>
> 你也可以在接口部分中声明类的实例变量。在实现部分中这样做的功能是从 Xcode 4.2 开始添加的，并被认为是定义类的更好方式。你将在后面的章节中了解为什么。

这些部分中的每一部分都是每个 Objective-C 程序的一部分，即使你可能不需要自己编写每个部分。如你将看到的，每个部分通常放在其自己的文件中。但目前，我们将所有内容放在一个文件中。

## @interface 部分

当你定义一个新类时，必须告诉 Objective-C 编译器该类源自哪里。也就是说，你必须命名其父类。接下来，你需要定义使用此类的对象时可以使用的操作类型（即方法）。并且，如你将在后面的章节中学到的，你还需要在此特殊程序部分（称为 @interface 部分）中列出称为属性的项目。此部分的一般格式如下：

单击此处查看代码图像

```objectivec
@interface NewClassName: ParentClassName
propertyAndMethodDeclarations;
@end
```

按照惯例，类名以大写字母开头，即使这不是必需的。这使得阅读你程序的人可以通过仅查看名称的第一个字符来区分类名和其他类型的变量。让我们稍作偏离，谈谈在 Objective-C 中形成名称的一些问题。

## 选择名称

在第 2 章“使用 Objective-C 编程”中，你使用了几个变量来存储整数（int）值。例如，你在程序 2.4 中使用了变量 sum 来存储两个整数 50 和 25 相加的结果。

Objective-C 语言允许你在变量中存储不仅仅是整数的数据类型，只要在程序中使用变量之前对其进行适当声明即可。变量可用于存储浮点数、字符，甚至对象（或者更准确地说，是对对象的引用）。

形成名称的规则非常简单：必须以字母或下划线 (_) 开头，后面可以跟任意组合的字母（大写或小写）、下划线或数字 0 到 9。以下是有效名称列表：

- sum
- pieceFlag
- i
- myLocation
- numberOfMoves
- sysFlag
- ChessBoard

但是，以下名称出于所述原因无效：

- sum$value—不是有效字符。
- piece flag—不允许嵌入空格。
- 3Spencer—名称不能以数字开头。
- int—这是保留字。

int 不能用作变量名，因为它对 Objective-C 编译器具有特殊含义。这种用法称为保留名称或保留字。一般来说，任何对 Objective-C 编译器具有特殊意义的名称都不能用作变量名。

请始终记住，在 Objective-C 中，大写字母和小写字母是不同的。因此，变量名 sum、Sum 和 SUM 各指代不同的变量。如所述，命名类时，应以大写字母开头。但是，实例变量、对象和方法名通常以小写字母开头。为了帮助可读性，大写字母用于名称内部以指示新单词的开始，如以下示例所示：

- AddressBook—这可能是类名。
- currentEntry—这可能是对象。
- addNewEntry—这可能是方法名。

在决定名称时，请记住一条建议：不要偷懒。选择反映变量或对象预定用途的名称。原因显而易见。就像注释语句一样，有意义的名称可以显著提高程序的可读性，并在调试和文档阶段带来回报。事实上，文档任务可能会容易得多，因为程序会更具自我解释性。

这里，再次展示程序 3.2 中的 @interface 部分：单击此处查看代码图像

```objectivec
//---- @interface section ----

@interface Fraction: NSObject

- (void) print;
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;

@end
```

新类的名称是 Fraction，其父类是 NSObject。（我们将在第 8 章“继承”中更详细地讨论父类。）NSObject 类在文件 NSObject.h 中定义，每当你导入 Foundation.h 时，该文件会自动包含在你的程序中。

## 类方法和实例方法

你必须定义方法来处理你的分数。你需要能够将分数的值设置为特定值。因为你无法直接访问分数的内部表示（换句话说，无法直接访问其实例变量），所以必须编写方法来设置分子和分母。你还将编写一个名为 print 的方法，用于显示分数的值。以下是接口文件中 print 方法的声明：

```objectivec
- (void) print;
```

开头的减号 (-) 告诉 Objective-C 编译器该方法是实例方法。唯一的其他选项是加号 (+)，它表示类方法。类方法是对类本身执行某些操作的方法，例如创建类的新实例。

实例方法对类的特定实例执行某些操作，例如设置其值、检索其值、显示其值等等。参照汽车示例，在制造汽车后，你可能需要给它加油。给汽车加油的操作是针对特定汽车执行的，因此类似于实例方法。

## 返回值

当你声明新方法时，必须告诉 Objective-C 编译器该方法是否返回值，如果返回，返回什么类型的值。你可以通过在开头的减号或加号后用括号括起来的返回类型来实现这一点。因此，此声明指定名为 currentAge 的实例方法返回整数值：

```objectivec
- (int) currentAge;
```

同样，此行声明返回双精度值的方法。（你将在第 4 章“数据类型和表达式”中了解更多有关此数据类型的信息。）

单击此处查看代码图像

```objectivec
- (double) retrieveDoubleValue;
```

值通过 Objective-C return 语句从方法中返回，类似于我们在以前的程序示例中从 main 返回值的方式。

如果方法不返回值，则使用类型 void 来指示，如下所示：

```objectivec
- (void) print;
```

这声明了一个名为 print 的实例方法，该方法不返回值。在这种情况下，你不需要在方法末尾执行 return 语句。或者，你可以执行不带任何指定值的 return，如下所示：

```objectivec
return;
```

## 方法参数

程序 3.2 的 @interface 部分中声明了另外两个方法：

单击此处查看代码图像

