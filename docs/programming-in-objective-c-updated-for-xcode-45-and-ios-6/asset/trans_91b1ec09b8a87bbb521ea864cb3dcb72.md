

## 用于处理分数的 Objective-C 类

现在是时候在 Objective-C 中定义一个实际的类，并学习如何处理该类的实例了。

再次强调，你将先学习过程。因此，实际的程序示例可能看起来不太实用。我们稍后会深入更实用的内容。

假设你需要编写一个处理分数的程序。也许你需要处理加法、减法、乘法等等。如果你不了解类，你可能会从一个看起来像这样的简单程序开始：

### 程序 3.1

```
// Simple program to work with fractions
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int   numerator = 1;
    int   denominator = 3;

    NSLog (@"The fraction is %i/%i", numerator, denominator);

    [pool drain];
    return 0;
}
```

### 程序 3.1 输出

分数是 1/3

在程序 3.1 中，分数是用其分子和分母来表示的。

创建自动释放池后，main 中的两行都将变量 numerator 和 denominator 声明为整数，并分别将它们的初始值设置为 1 和 3。这等同于以下几行：

```
int numerator, denominator;
```

```
numerator = 1;
```

```
denominator = 3;
```

我们通过将 1 存储在变量 numerator 中、将 3 存储在变量 denominator 中来表示分数 1/3。如果你需要在程序中存储大量分数，这可能会很麻烦。每次你想引用该分数时，都必须引用相应的分子和分母。对这些分数进行操作也同样尴尬。

如果你能将分数定义为一个条目，并用一个单一的名称（例如 myFraction）来统一引用其分子和分母，那会更好。在 Objective-C 中你可以做到这一点，它从定义一个新类开始。

程序 3.2 使用一个名为 Fraction 的新类复制了程序 3.1 的功能。下面是该程序，随后是关于其工作原理的详细解释。

### 程序 3.2

```
// Program to work with fractions – class version
#import <Foundation/Foundation.h>
//----- @interface section -----
@interface Fraction: NSObject
{
    int numerator;
    int denominator;
}
-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
@end
//----- @implementation section -----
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
@end

// ---- program section ----

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *myFraction;

    // Create an instance of a Fraction
    myFraction = [Fraction alloc];
    myFraction = [myFraction init];

    // Set fraction to 1/3
    [myFraction setNumerator: 1];
    [myFraction setDenominator: 3];

    // Display the fraction using the print method
    NSLog (@"The value of myFraction is:");
    [myFraction print];
    [myFraction release];

    [pool drain];
    return 0;
}
```

### 程序 3.2 输出

myFraction 的值为：
1/3

正如你从程序 3.2 的注释中所见，该程序在逻辑上分为三个部分：

- @interface 部分
- @implementation 部分
- 程序部分

这些部分中的每一个都是每个 Objective-C 程序的一部分，尽管你可能不需要自己编写每个部分。正如你将看到的，每个部分通常放在其自己的文件中。但目前，我们将所有内容保持在一个文件中。

### @interface 部分

当你定义一个新类时，需要做几件事。首先，你必须告诉 Objective-C 编译器该类来自哪里。也就是说，你必须命名其父类。其次，你必须指定要存储在此类的对象中是什么类型的数据。也就是说，你必须描述类的成员将包含的数据。这些成员称为*实例变量*。最后，你需要定义在使用此类的对象时可以使用的操作类型，即*方法*。所有这些都在程序中称为*接口部分*的特殊部分中完成。该部分的一般格式如下：

```
@interface NewClassName: ParentClassName
{
    memberDeclarations;
}

methodDeclarations;
@end
```

按照惯例，类名以大写字母开头，尽管这不是强制性的。这使得阅读你程序的人可以通过仅查看名称的第一个字符来区分类名和其他类型的变量。让我们稍作偏离，谈谈在 Objective-C 中形成名称。

### 选择名称

在第 2 章“用 Objective-C 编程”中，你使用了几个变量来存储整数值。例如，你在程序 2.4 中使用了变量 sum 来存储两个整数 50 和 25 相加的结果。

Objective-C 语言允许你在变量中存储不仅仅是整数的数据类型，只要在程序中使用变量之前对其进行正确声明即可。变量可以用于存储浮点数、字符，甚至对象（或者更准确地说，对象的引用）。

形成名称的规则非常简单：它们必须以字母或下划线 (_) 开头，后面可以跟任何组合的字母（大写或小写）、下划线或数字 0–9。以下是有效名称列表：

- sum
- pieceFlag
- myLocation
- numberOfMoves
- _eyeFlag
- ChessBoard

另一方面，以下名称出于所述原因无效：

- sum$value —$ 不是有效字符。
- piece flag—不允许嵌入空格。
- 3spencer—名称不能以数字开头。
- int—这是一个保留字。

int 不能用作变量名，因为它对 Objective-C 编译器具有特殊含义。这种用法称为*保留名称*或*保留字*。一般来说，任何对 Objective-C 编译器具有特殊意义的名称都不能用作变量名。附录 B“Objective-C 2.0 语言摘要”提供了此类保留名称的完整列表。

请始终记住，在 Objective-C 中，大写和小写字母是不同的。因此，变量名 `sum`、`Sum` 和 `SUM` 各自指代不同的变量。如前所述，命名类时，应以大写字母开头。另一方面，实例变量、对象和方法名称通常以小写字母开头。为了帮助可读性，名称内部使用大写字母来表示新单词的开始，如以下示例所示：

- AddressBook—这可能是一个类名。
- currentEntry—这可能是一个对象。
- current_entry—一些程序员使用下划线作为单词分隔符。
- addNewEntry—这可能是一个方法名。

在决定名称时，请记住一条建议：不要偷懒。选择能反映变量或对象预期用途的名称。原因显而易见。就像注释语句一样，有意义的名称可以大大提高程序的可读性，并在调试和文档阶段带来回报。事实上，文档任务可能会容易得多，因为程序会更具自解释性。

以下是程序 3.2 中的 @interface 部分，再次列出如下。

```
//--- @interface section ---
@interface Fraction: NSObject
{
    int numerator;

