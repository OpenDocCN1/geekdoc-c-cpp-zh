

resultFraction = [aFraction add: bFraction];

在方法内部，会分配一个新的 `Fraction` 对象并执行加法运算。存储在 `Fraction` 对象 `result` 中的结果会由方法返回，然后存储在变量 `resultFraction` 中。

你可能已经注意到，我们从未在 `main` 中为 `resultFraction` 分配（或初始化）`Fraction` 对象；这是因为 `add:` 方法为我们分配了该对象，并返回了指向该对象的引用。该引用随后被存储在 `resultFraction` 中。因此，`resultFraction` 最终存储的是我们在 `add:` 方法中分配的 `Fraction` 对象的引用。本段很重要！值得反复阅读，直到完全理解为止。

## 扩展类定义和接口文件

你可能不需要处理分数，但这些示例展示了如何通过添加新方法来不断改进和扩展类。你可以将你的 `Fraction.h` 接口文件交给另一个处理分数的人，那对于此人来说足以编写处理分数的程序了。如果此人需要添加新方法，他可以直接通过扩展类定义来实现，也可以间接地通过定义自己的子类并添加自己的新方法来实现。你将在下一章学习如何做到这一点。

## 练习

- 1. 向 `Fraction` 类添加以下方法，以完善分数的算术运算。在每种情况下，在方法内缩减结果：

```
// Subtract argument from receiver
//-(Fraction *) subtract: (Fraction *) f;
// Multiply receiver by argument
//-(Fraction *) multiply: (Fraction *) f;
// Divide receiver by argument
//-(Fraction *) divide: (Fraction *) f;
```

- 2. 修改你 `Fraction` 类中的 `print` 方法，使其接受一个额外的 `BOOL` 参数，用于指示分数是否应为显示而缩减。如果需要缩减（即参数为 YES），请确保不对分数本身做任何永久更改。

- 3. 你的 `Fraction` 类能处理负分数吗？例如，你能否将 -1/4 和 -1/2 相加并得到正确结果？当你认为自己有答案时，编写一个测试程序来尝试。

- 4. 修改 `Fraction` 类的 `print` 方法，以带分数形式显示大于 1 的分数。例如，分数 5/3 应显示为 1 2/3。

- 5. 从程序 7.2 中删除 `@synthesize` 指令，并修改程序以处理编译器为实例变量赋予的新名称。

- 6. 第 4 章“数据类型和表达式”中的练习 6 定义了一个名为 `Complex` 的新类，用于处理虚数。添加一个名为 `add:` 的新方法，可用于相加两个复数。相加两个复数时，只需分别相加实部和虚部，如下所示：

```
(5.3 + 7i) + (2.7 + 4i) = 8 + 11i
```

让 `add:` 方法将结果作为一个新的 `Complex` 数字存储并返回，基于以下方法声明：

```
-(Complex *) add: (Complex *) complexNum;
```

- 7. 鉴于第 4 章练习 6 中开发的 `Complex` 类以及本章练习 6 中所做的扩展，创建单独的 `Complex.h` 和 `Complex.m` 接口与实现文件。创建一个单独的测试程序文件来测试一切。

## 8. 继承

在本章中，你将学习使面向对象编程如此强大的关键原则之一。通过*继承*的概念，你可以在现有类定义的基础上构建，并将其定制为自己的应用程序。

### 一切皆始于根

你在第 3 章“类、对象和方法”中了解过父类的概念。父类本身也可以有父类。没有父类的类位于层次结构的顶部，称为*根类*。在 Objective-C 中，你可以定义自己的根类，但通常你不希望这样做。相反，你希望利用现有类。到目前为止我们定义的所有类都是名为 `NSObject` 的根类的后代，你在接口文件中像这样指定它：

```
@interface Fraction: NSObject
...
@end
```

`Fraction` 类派生自 `NSObject` 类。由于 `NSObject` 位于层次结构的顶部（即其上没有类），它被称为*根类*，如图 8.1 所示。`Fraction` 类被称为*子类*或*派生类*。

![](img/5c938370611bc26a999128688b854a97_161_0.png)

图 8.1 根类和子类

从术语角度来看，我们可以谈论类、子类和父类。类似地，我们可以谈论类、子类和超类。你应该熟悉这两种术语。

每当定义一个新类（新根类除外）时，该类会继承某些内容。例如，来自父类的（非私有）实例变量和方法会隐式地成为新类定义的一部分。这意味着子类可以访问这些方法和实例变量，就好像它们直接定义在类定义中一样。

请注意，要由子类直接访问的实例变量必须在接口部分中声明，而不是像本书中一直所做的那样在实现部分中声明。在实现部分中声明或合成的实例变量是*私有*实例变量，子类无法直接访问。相反，你希望使用它们显式定义或合成的 getter 和 setter 方法来访问它们的值。

一个简单的例子（尽管有些牵强）有助于说明继承这一关键概念。以下是一个名为 `ClassA` 的对象的声明，它具有一个名为 `initVar` 的方法（请注意，此处我们在接口部分中声明实例变量 x，以使其可被子类访问）：

```
@interface ClassA: NSObject
{
    int x;
}
- (void) initVar;
@end
```

`initVar` 方法只是将 `ClassA` 的实例变量值设置为 100：

```
@implementation ClassA
- (void) initVar
{
    x = 100;
}
@end
```

现在让我们也定义一个名为 `ClassB` 的类：

```
@interface ClassB: ClassA
- (void) printVar;
@end
```

声明的第一行

```
@interface ClassB: ClassA
```

表示 `ClassB` 不是 `NSObject` 的子类，而是 `ClassA` 的子类。因此，尽管 `ClassA` 的父类（或超类）是 `NSObject`，但 `ClassB` 的父类是 `ClassA`。图 8.2 说明了这一点。

![](img/5c938370611bc26a999128688b854a97_162_0.png)

图 8.2 子类和超类

如图 8.2 所示，根类没有超类，而位于层次结构底部的 `ClassB` 没有子类。因此，`ClassA` 是 `NSObject` 的子类，`ClassB` 是 `ClassA` 的子类，同时也是 `NSObject` 的子类。（从技术上讲，它是子子类，即孙类。）此外，`NSObject` 是 `ClassA` 的超类，而 `ClassA` 是 `ClassB` 的超类。`NSObject` 也是 `ClassB` 的超类，因为它在 `ClassB` 的层次结构中位于更上方。

以下是 `ClassB` 的完整声明，它定义了一个名为 `printVar` 的方法：

```
@interface ClassB: ClassA
- (void) printVar;
@end
```

```
@implementation ClassB
- (void) printVar
{
    NSLog(@"x = %i", x);
}
@end
```

`printVar` 方法打印实例变量 x 的值，但你并未在 `ClassB` 中定义任何实例变量。这是因为 `ClassB` 是 `ClassA` 的子类；因此，它继承了 `ClassA` 的公共实例变量。（在此例中，只有一个。）图 8.3 描绘了这一点。

| 类 | 实例变量 | 方法 |
|---|---|---|
| NSObject | | |
| ClassA | x | initVar |
| ClassB | x | initVar printVar |

图 8.3 继承实例变量和方法

（当然，图 8.3 未显示从 `NSObject` 类继承的任何方法或实例变量；有好几个。）

让我们通过将所有内容整合到一个完整的程序示例中来看看这是如何工作的。为简洁起见，我们将所有类声明和定义放入一个文件中（参见程序 8.1）。

### 程序 8.1

```
// Simple example to illustrate inheritance
#import <Foundation/Foundation.h>
// ClassA declaration and definition
@interface ClassA: NSObject
{
    int x;
}
- (void) initVar;
@end
@implementation ClassA
- (void) initVar
{
    x = 100;
}
@end
// Class B declaration and definition

