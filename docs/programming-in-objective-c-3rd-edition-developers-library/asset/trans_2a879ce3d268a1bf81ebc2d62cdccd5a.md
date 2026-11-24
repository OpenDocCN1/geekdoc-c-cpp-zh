

![](img/5fde706c2403471710635b881cbb8ab4_55_0.png)

## 图 3.1 声明方法

当方法带有参数时，引用方法时也要在方法名后追加冒号。因此，setNumerator: 和 setDenominator: 是标识这两个方法的正确方式，每个方法都接受单个参数。另外，标识不带尾随冒号的 print 方法表示该方法不接受任何参数。在第 7 章“更多关于类”中，你将看到接受多个参数的方法是如何标识的。

## @implementation 部分

如前所述，@implementation 部分包含了在 @interface 部分中声明的方法的实际代码。就术语而言，你在接口部分声明方法，并在 @implementation 部分定义它们（即给出实际代码）。

@implementation 部分的一般格式如下：

```
@implementation NewClassName
methodDefinitions;
@end
```

NewClassName 是 @interface 部分中用于类的同一名称。你可以使用尾随冒号后跟父类名称，就像我们在 @interface 部分中所做的那样：

```
@implementation Fraction: NSObject
```

然而，这是可选的，通常不这样做。

@implementation 部分的 methodDefinitions 部分包含 @interface 部分中指定的每个方法的代码。类似于 @interface 部分，每个方法的定义都从标识方法类型（类方法或实例方法）、其返回类型及其参数和参数类型开始。然而，行尾不是以分号结束，而是方法的代码跟随其后，包含在一组花括号内。

考虑程序 3.2 中的 @implementation 部分：

```
//--- @implementation section -----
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
```

print 方法使用 NSLog 显示实例变量 numerator 和 denominator 的值。但是，这个方法指的是哪个 numerator 和 denominator 呢？它指的是作为消息接收者的对象中包含的实例变量。这是一个重要概念，我们稍后会回到它。

setNumerator: 方法将你调用的整数参数 n 存储在实例变量 numerator 中。同样，setDenominator: 将其参数 d 的值存储在实例变量 denominator 中。

## 程序部分

程序部分包含解决你特定问题的代码，如果需要，可以分布在多个文件中。如前所述，你必须在某处有一个名为 main 的例程。你的程序总是从这里开始执行。以下是程序 3.2 中的程序部分：

```
//--- program section ---
int main (int argc, char *argv[])
{
 NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

 Fraction *myFraction;

 // Create an instance of a Fraction and initialize it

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

在 main 内部，你使用以下行定义一个名为 myFraction 的变量：

```
Fraction *myFraction;
```

这一行表示 myFraction 是 Fraction 类型的对象；也就是说，myFraction 用于存储来自你新 Fraction 类的值。变量名前面的星号将在下面更详细地描述。

现在你有了一个存储 Fraction 的对象，你需要创建一个，就像你要求工厂为你制造一辆新车一样。这是通过以下行完成的：

```
myFraction = [Fraction alloc];
```

alloc 是 allocate 的缩写。你想为新分数分配内存存储空间。这个表达式向你新创建的 Fraction 类发送一条消息：

```
[Fraction alloc]
```

你要求 Fraction 类应用 alloc 方法，但你从未定义过 alloc 方法，那么它从哪里来呢？该方法是从父类继承的。第 8 章“继承”详细讨论了这个主题。

当你向类发送 alloc 消息时，你会得到该类的一个新实例。在程序 3.2 中，返回值存储在你的变量 myFraction 中。alloc 方法保证将对象的所有实例变量清零。然而，这并不意味着对象已正确初始化以供使用。你需要在分配对象后对其进行初始化。

这是通过程序 3.2 中的下一条语句完成的，内容如下：

```
myFraction = [myFraction init];
```

同样，你在这里使用了一个你自己没有编写的方法。init 方法初始化类的实例。请注意，你正在向 myFraction 发送 init 消息。也就是说，你想在这里初始化特定的 Fraction 对象，因此你不向类发送消息，而是向类的实例发送消息。在继续之前，请确保你理解这一点。

init 方法也返回一个值——即初始化后的对象。你将返回值存储在你的 Fraction 变量 myFraction 中。

分配类的新实例然后初始化它的两行序列在 Objective-C 中非常常见，以至于这两条消息通常被组合在一起，如下所示：

```
myFraction = [[Fraction alloc] init];
```

这个内部消息表达式首先被求值：

```
[Fraction alloc]
```

如你所知，这个消息表达式的结果是实际分配的 Fraction。与之前将分配结果存储在变量中不同，你直接将 init 方法应用于它。因此，再次，首先你分配一个新的 Fraction，然后初始化它。初始化的结果随后被赋值给 myFraction 变量。

作为最终的简写技术，分配和初始化通常直接合并到声明行中，如下所示：

```
Fraction *myFraction = [[Fraction alloc] init];
```

在本书的其余部分，我们经常使用这种编码风格，因此理解它很重要。你在到目前为止看到的每个程序中都见过自动释放池的分配：

```
NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
```

这里向 NSAutoreleasePool 类发送一条 alloc 消息，请求创建一个新实例。然后向新创建的对象发送 init 消息以对其进行初始化。

回到程序 3.2，你现在准备好设置分数的值了。这些程序行正好做到了这一点：

```
// Set fraction to 1/3
[myFraction setNumerator: 1];
[myFraction setDenominator: 3];
```

第一条消息语句向 myFraction 发送 setNumerator: 消息。提供的参数是值 1。然后控制权被发送到你为 Fraction 类定义的 setNumerator: 方法。Objective-C 系统知道应该使用这个类的方法，因为它知道 myFraction 是 Fraction 类的一个对象。

在 setNumerator: 方法内部，传递的值 1 存储在变量 n 中。该方法中的单行程序代码将该值设置在实例变量 numerator 中。因此，你有效地将 myFraction 的分子设置为 1。

接下来是调用 myFraction 上的 setDenominator: 方法的消息。参数 3 在 setDenominator: 方法内部被赋值给变量 d。然后该值被存储在实例变量 denominator 中，从而完成将值 1/3 赋给 myFraction。现在你准备显示分数的值，你使用程序 3.2 中的以下代码行：

```
// Display the fraction using the print method
```

```
NSLog (@"The value of myFraction is:");
[myFraction print];
```

NSLog 调用仅显示以下文本：

我的分数的值是：

以下消息表达式调用 print 方法：

```
[myFraction print];
```

在 print 方法内部，实例变量 numerator 和 denominator 的值被显示，中间用斜杠字符分隔。

程序中的消息释放或释放了用于 Fraction 对象的内存：

```
[myFraction release];
```

这是良好编程风格的关键部分。每当你创建一个新对象时，你都在为该对象请求分配内存。同样，当你使用完对象后，你有责任释放它使用的内存。虽然当程序终止时内存确实会被释放，但在开始开发更复杂的应用程序后，你最终可能会处理数百个（或数千个）消耗大量内存的对象。等待程序终止以释放内存是浪费内存的，会减慢程序的执行速度，也不是良好的编程风格。所以，现在就养成在可能时立即释放内存的习惯。

Apple 运行时系统提供了一种称为垃圾回收的机制，有助于自动清理内存。但是，最好学习如何自己管理内存使用，而不是依赖这种自动机制。事实上，在不支持垃圾回收的某些平台（如 iPhone 或 iPad）上编程时，你无法依赖垃圾回收。出于这个原因，我们直到本书后面才讨论垃圾回收。

似乎你必须在程序 3.2 中编写更多代码来复制你在程序 3.1 中所做的事情。对于这里的简单示例来说，这是事实；然而，使用对象的最终目标是使你的程序更容易编写、维护和扩展。你以后会意识到这一点。

让我们回到 myFraction 的声明

```
Fraction *myFraction;
```

以及随后设置其值的操作。

