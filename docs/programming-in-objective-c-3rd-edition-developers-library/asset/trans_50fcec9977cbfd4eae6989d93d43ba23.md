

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
    NSLog (@"The value of myFraction is: ");
    [myFraction print];
    [myFraction release];
    [pool drain];
    return 0;
}

## 程序 3.2 输出

The value of myFraction is:
1/3

如您从程序 3.2 的注释中所见，该程序在逻辑上分为三个部分：

- @interface 部分
- @implementation 部分
- 程序部分

@interface 部分描述了类、其数据组件及其方法，而实现部分包含实现这些方法的实际代码。最后，程序部分包含执行程序预定目的的程序代码。

每个部分都是每个 Objective-C 程序的一部分，即使您可能不需要自己编写每个部分。如您将看到的，每个部分通常放在自己的文件中。但目前，我们将所有内容保持在单个文件中。

## @interface 部分

当您定义新类时，需要做几件事。首先，您必须告诉 Objective-C 编译器该类来自哪里。也就是说，您必须命名其父类。其次，您必须指定该类对象中存储什么类型的数据。也就是说，您必须描述类成员将包含的数据。这些成员称为 *实例变量*。最后，您需要定义可用于处理来自此类对象的操作或 *方法* 的类型。所有这些都在程序的一个特殊部分中完成，称为 `@interface` 部分。此部分的一般格式如下：

```
@interface NewClassName: ParentClassName
{
    memberDeclarations;
}

methodDeclarations;
@end
```

按照惯例，类名以大写字母开头，尽管这不是必需的。这使得阅读您程序的人可以通过仅查看名称的第一个字符来区分类名和其他类型的变量。让我们短暂地转而谈谈在 Objective-C 中形成名称的问题。

### 选择名称

在第 2 章“用 Objective-C 编程”中，您使用了几个变量来存储整数值。例如，您在程序 2.4 中使用了变量 `sum` 来存储两个整数 50 和 25 相加的结果。

Objective-C 语言允许您在变量中存储不仅仅是整数的数据类型，只要在程序中使用变量之前对其进行适当声明。变量可用于存储浮点数、字符，甚至对象（或者更准确地说，对对象的引用）。

形成名称的规则非常简单：它们必须以字母或下划线 (_) 开头，后面可以跟任何字母（大写或小写）、下划线或数字 0–9 的组合。以下是有效名称列表：

- sum
- pieceFlag
- i
- myLocation
- numberOfMoves
- sysFlag
- ChessBoard

另一方面，以下名称因所述原因无效：

- sumValue $—$ 不是有效字符。
- piece flag—不允许嵌入空格。
- 3Spencer—名称不能以数字开头。
- int—这是保留字。

int 不能用作变量名，因为它对 Objective-C 编译器具有特殊含义。这种用法称为 *保留名称* 或 *保留字*。一般来说，任何对 Objective-C 编译器具有特殊意义的名称都不能用作变量名。

请始终记住，在 Objective-C 中，大写和小写字母是不同的。因此，变量名 sum、Sum 和 SUM 各指代不同的变量。如前所述，命名类时，应以大写字母开头。另一方面，实例变量、对象和方法名通常以小写字母开头。为帮助可读性，名称内部使用大写字母来指示新单词的开始，如以下示例所示：

- AddressBook—这可能是类名。
- currentEntry—这可能是对象。
- current_entry—一些程序员使用下划线作为单词分隔符。
- addNewEntry—这可能是方法名。

在决定名称时，请牢记一条建议：不要偷懒。选择能反映变量或对象预定用途的名称。原因显而易见。就像注释语句一样，有意义的名称可以大大提高程序的可读性，并在调试和文档阶段带来回报。事实上，文档任务可能会容易得多，因为程序会更加自解释。

以下是程序 3.2 中的接口部分：

```
//--- @interface section ---

@interface Fraction: NSObject
{
    int numerator;
    int denominator;
}

-(void) print;
-(void) setNumerator: (int) n;
-(void) setDenominator: (int) d;
@end
```

新类的名称为 Fraction，其父类为 NSObject。（我们将在第 8 章“继承”中更详细地讨论父类。）NSObject 类定义在文件 NSObject.h 中，每当您导入 Foundation.h 时，它都会自动包含在您的程序中。

## 实例变量

memberDeclarations 部分指定了在 Fraction 中存储什么类型的数据，以及这些数据类型的名称。如您所见，此部分括在其自己的花括号内。对于您的 Fraction 类，这些声明表示 Fraction 对象有两个整数成员，分别称为 numerator 和 denominator：

```
int numerator;
int denominator;
```

此部分中声明的成员称为实例变量。如您将看到的，每次创建新对象时，也会创建一组新的唯一实例变量。因此，如果您有两个 Fractions，一个称为 fracA，另一个称为 fracB，每个都有自己的实例变量集。也就是说，fracA 和 fracB 各自都有自己独立的 numerator 和 denominator。Objective-C 系统会自动为您跟踪这一点，这是使用对象的更好之处之一。

## 类方法和实例方法

您必须定义方法来处理 Fractions。您需要能够将分数的值设置为特定值。因为您无法直接访问分数的内部表示（换句话说，无法直接访问其实例变量），所以必须编写方法来设置 numerator 和 denominator。您还将编写一个名为 print 的方法来显示分数的值。以下是接口文件中 print 方法的声明示例：

```
- (void) print;
```

开头的减号 (-) 告诉 Objective-C 编译器该方法是实例方法。唯一的其他选项是加号 (+)，它表示类方法。类方法是对类本身执行某些操作的方法，例如创建类的新实例。

实例方法对类的特定实例执行某些操作，例如设置其值、检索其值、显示其值等等。参照汽车示例，在制造汽车后，您可能需要给它加油。加油操作是针对特定汽车执行的，因此类似于实例方法。

### 返回值

当您声明新方法时，必须告诉 Objective-C 编译器该方法是否返回值，如果返回，返回什么类型的值。您可以通过在开头的减号或加号后用括号括起来的返回类型来完成此操作。因此，此声明指定名为 currentAge 的实例方法返回整数值：

```
- (int) currentAge;
```

同样，此行声明了一个返回双精度值的方法。（您将在第 4 章“数据类型和表达式”中了解更多关于此数据类型的信息。）

```
- (double) retrieveDoubleValue;
```

值使用 Objective-C return 语句从方法返回，类似于我们在之前的程序示例中从 main 返回值的方式。

如果方法不返回值，请使用类型 void 进行指示，如下所示：

```
- (void) print;
```

这声明了一个名为 print 的实例方法，不返回值。在这种情况下，您不需要在方法末尾执行 return 语句。或者，您可以执行不带任何指定值的 return，如下所示：

```
return;
```

### 方法参数

程序 3.2 的 @interface 部分中声明了另外两个方法：

```
- (void) setNumerator: (int) n;
- (void) setDenominator: (int) d;
```

这两个都是不返回值的实例方法。每个方法都接受一个整数参数，由参数名前面的 (int) 指示。对于 setNumerator，参数名为 n。此名称是任意的，是方法用来引用参数的名称。因此，setNumerator 的声明指定将一个名为 n 的整数参数传递给方法，并且不返回值。setDenominator 也是类似，只是其参数名为 d。

请注意这些方法声明的语法。每个方法名以冒号结尾，这告诉 Objective-C 编译器该方法期望看到一个参数。接下来，指定参数的类型，用一组括号括起来，与为方法本身指定返回类型的方式非常相似。最后，指定用于在方法中标识该参数的符号名称。整个声明以分号结束。图 3.1 描绘了此语法。

