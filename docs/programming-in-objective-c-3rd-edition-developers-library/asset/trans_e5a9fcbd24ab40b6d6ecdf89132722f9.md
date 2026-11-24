
## 扩展类定义和接口文件

你现在已经为处理分数开发了一小套方法。事实上，这里是接口文件，完整列出，以便你可以看到你用这个类完成了所有工作：

```
#import <Foundation/Foundation.h>

// Define the Fraction class

@interface Fraction : NSObject
{
    int numerator;
    int denominator;
}

@property int numerator, denominator;

- (void) print;
- (void) setTo: (int) n over: (int) d;
- (double) convertToNum;
- (Fraction *) add: (Fraction *) f;
- (void) reduce;
@end
```

你可能不需要处理分数，但这些例子展示了你如何通过添加新方法来不断完善和扩展类。你可以将这个接口文件交给其他处理分数的人，这对于此人来说足以编写处理分数的程序。如果此人需要添加新方法，他可以直接通过扩展类定义来完成，也可以通过定义自己的子类并添加自己的新方法来间接完成。你将在下一章学习如何做到这一点。

## 练习

- 1. 将以下方法添加到 Fraction 类中，以完善分数的算术运算。在每种情况下，在方法中缩小结果：
  - // Subtract argument from receiver
  - - (Fraction *) subtract: (Fraction *) f;
  - // Multiply receiver by argument
  - - (Fraction *) multiply: (Fraction *) f;
  - // Divide receiver by argument
  - - (Fraction *) divide: (Fraction *) f;

- 2. 修改 Fraction 类中的 print 方法，使其接受一个额外的 BOOL 参数，指示分数是否应为显示而缩小。如果需要缩小（即参数为 YES），请确保不要对分数本身做任何永久更改。

- 3. 修改程序 7.6，使其也将结果和显示为分数，而不仅仅是实数。

- 4. 你的 Fraction 类能处理负分数吗？例如，你能否将 -1/4 和 -1/2 相加并得到正确结果？当你认为自己有答案时，编写一个测试程序来尝试。

- 5. 修改 Fraction 的 print 方法，将大于 1 的分数显示为带分数。例如，分数 5/3 应显示为 1 2/3。

- 6. 第 4 章“数据类型和表达式”中的练习 6 定义了一个名为 Complex 的新类，用于处理复杂虚数。添加一个名为 add: 的新方法，可用于添加两个复数。要添加两个复数，只需将实部和虚部相加，如下所示：
  (5.3 + 7i) + (2.7 + 4i) = 8 + 11i

  让 add: 方法将结果作为新的 Complex 对象存储并返回，基于以下方法声明：
  -(Complex *) add: (Complex *) complexNum;

  确保在测试程序中解决任何潜在的内存泄漏问题。

- 7. 鉴于第 4 章练习 6 中开发的 Complex 类和本章练习 6 中所做的扩展，创建单独的 Complex.h 和 Complex.m 接口和实现文件。创建一个单独的测试程序文件来测试一切。

本页故意留空

## 继承

### 一切始于根类

你在第 3 章“类、对象和方法”中了解了父类的概念。父类本身可以有父类。没有父类的类位于层次结构的顶部，称为根类。在 Objective-C 中，你有能力定义自己的根类，但通常你不想这样做。相反，你会想利用现有的类。到目前为止我们定义的所有类都是名为 NSObject 的根类的后代，你在接口文件中像这样指定它：

```
@interface Fraction: NSObject
..
..
@end
```

Fraction 类派生自 NSObject 类。因为 NSObject 位于层次结构的顶部（即其上没有类），所以它被称为根类，如图 8.1 所示。Fraction 类称为子类。

![](img/5fde706c2403471710635b881cbb8ab4_167_0.png)

图 8.1 根类和子类

从术语角度来看，我们可以谈论类、子类和父类。类似地，我们可以谈论类、子类和超类。你应该熟悉这两种术语。

每当定义一个新类（新根类除外）时，该类会继承某些内容。例如，来自父类的所有实例变量和方法都隐式成为新类定义的一部分。这意味着子类可以直接访问这些方法和实例变量，仿佛它们是在类定义中直接定义的一样。

一个简单的例子（虽然有些牵强）有助于说明这一继承的关键概念。以下是一个名为 ClassA 的对象的声明，它具有一个名为 initVar 的方法：

```
@interface ClassA: NSObject
{
    int x;
}
-(void) initVar;
@end
```

initVar 方法只是将 ClassA 的实例变量的值设置为 100：

```
@implementation ClassA
-(void) initVar
{
    x = 100;
}
@end
```

现在我们还定义一个名为 ClassB 的类：

```
@interface ClassB: ClassA
-(void) printVar;
@end
```

声明的第一行

```
@interface ClassB: ClassA
```

表示 ClassB 是 ClassA 的子类。因此，尽管 ClassA 的父类（或超类）是 NSObject，但 ClassB 的父类是 ClassA。图 8.2 说明了这一点。

如图 8.2 所示，根类没有超类，而位于层次结构底部的 ClassB 没有子类。因此，ClassA 是 NSObject 的子类，ClassB 是 ClassA 的子类，也是 NSObject 的子类（从技术上讲，它是子子类或孙类）。此外，NSObject 是 ClassA 的超类，而 ClassA 是 ClassB 的超类。NSObject 也是 ClassB 的超类，因为它在其层次结构中更靠下的位置存在。

![](img/5fde706c2403471710635b881cbb8ab4_169_0.png)

以下是 ClassB 的完整声明，它定义了一个名为 printVar 的方法：

```
@interface ClassB: ClassA
-(void) printVar;
@end

@implementation ClassB
-(void) printVar
{
    NSLog (@"x = %i", x);
}
@end
```

printVar 方法打印实例变量 x 的值，但你在 ClassB 中没有定义任何实例变量。这是因为 ClassB 是 ClassA 的子类，因此它继承了 ClassA 的所有实例变量（在此例中，只有一个）。图 8.3 描绘了这一点。

| 类 | 实例变量 | 方法 |
|---|---|---|
| NSObject | | |
| ClassA | x | initVar |
| ClassB | x | initVar printVar |

图 8.3 继承实例变量和方法。

（当然，图 8.3 没有显示从 NSObject 类继承的任何方法或实例变量——有好几个。）让我们通过将所有内容整合到一个完整的程序示例中来看看这是如何工作的。为了简洁起见，我们将所有类声明和定义放入一个文件中（参见程序 8.1）。

### 程序 8.1

```
// Simple example to illustrate inheritance

#import <Foundation/Foundation.h>

// ClassA declaration and definition

@interface ClassA: NSObject
{
    int x;
}

-(void) initVar;
@end

@implementation ClassA
-(void) initVar
{
    x = 100;
}
@end

// Class B declaration and definition

@interface ClassB : ClassA
-(void) printVar;
@end

@implementation ClassB
-(void) printVar
{
    NSLog (@"x = %i", x);
}
@end

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    ClassB * b = [[ClassB alloc] init];

    [b initVar];   // will use inherited method
    [b printVar];  // reveal value of x;

    [pool drain];
    return 0;
}
```

### 程序 8.1 输出

```
x = 100
```

