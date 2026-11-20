

请注意，前面的代码遵循一种不同的模式：initWithShirtSize: 获取衬衫颜色的默认值，然后调用 TeeShirt 的另一个初始化器 initWithShirtSize:color: 来完成对象初始化的实际工作。

## 指定初始化器

每个类都必须有一个作为指定初始化器的初始化器。指定初始化器是能够完全初始化类实例的初始化器。指定初始化器通常是参数最多或在设置对象时工作量最大的初始化器。对于不需要带参数的初始化器的类，指定初始化器是 init。

在前面的 TeeShirt 示例中，initWithShirtSize:color: 是 TeeShirt 类的指定初始化器。使用 initWithShirtSize:color: 会生成一个完全初始化的 TeeShirt 实例。

在为类设计初始化器时，必须遵循两条规则：

- 1. 类的所有其他初始化器最终都必须调用该类（而非超类）的指定初始化器。TeeShirt 的 initWithShirtSize: 调用 initWithShirtSize:color:，即 TeeShirt 的指定初始化器。
- 2. 类的指定初始化器必须调用其超类的指定初始化器。指定初始化器是唯一调用超类指定初始化器的初始化器。

TeeShirt 遵循这些规则：

- 1. initWithShirtSize: 调用 initWithShirtSize:color:，即 TeeShirt 的指定初始化器。
- 2. initWithShirtSize:color: 调用超类的指定初始化器（NSObject 的）init。

> 注意
> 你应该（如 Cocoa 框架所做的那样）在类的文档中注明哪个初始化器是指定初始化器。但是，尽管需要遵循前面的规则，Objective-C 语法中并没有指定初始化器的正式概念。

目前，TeeShirt 类有一个需要关注的问题：TeeShirt 的指定初始化器与其超类 NSObject 不同（initWithShirtSize:color: 与 init）。如果你编写以下代码，会发生什么：

```
TeeShirt *aTeeShirt = [[TeeShirt alloc] init];
```

TeeShirt 未重写 init，因此前面代码行中调用的将是 NSObject 的 init 实现。NSObject 对 TeeShirt 一无所知。新创建的 TeeShirt 实例的 shirtSize 和 shirtColor 将被错误地留空，未进行初始化。为确保在这种情况下 TeeShirt 实例得到正确初始化，你必须重写 init，并在重写方法中调用 TeeShirt 的指定初始化器：

```
- (id) init
{
    NSUInteger *defaultShirtSize = 36;
    NSColor *defaultShirtColor = [NSColor whiteColor];
    return [self
        initWithShirtSize: defaultShirtSize color: defaultShirtColor];
}
```

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_166_0.png)

图 6.2 TeeShirt 类的初始化器。阴影框为指定初始化器。

如果你的类的指定初始化器与其超类的不同（名称不同），你必须重写类祖先类中声明的任何 init... 方法，并在重写方法中调用你的类的指定初始化器。实际上，这听起来比实际更麻烦。Objective-C 类层次结构通常不太深，在大多数情况下，只有少数几个初始化器需要关注。

## 初始化失败

如果无法成功初始化对象，会发生什么？也许对象正常运行所需的某些资源不可用。如果发生这种情况，你应该优雅地清理失败：

- 1. 执行 dealloc 未处理的任何清理工作。例如，如果你创建了一个临时对象或连接，通常会在 init 方法稍后释放，则需要在返回前将其释放。
- 2. 释放 self。因为 self 是通过 alloc 创建且保留计数为一的，你必须用 release 与 alloc 保持平衡。
- 3. 返回 nil。这向调用代码表明初始化失败且未创建对象。

> **注意**
> 
> 在初始化方法中执行 [self release] 会导致对象的保留计数降至零，从而导致对象的 dealloc 方法被调用（参见下一节 销毁对象）。如果你的类设计要求处理初始化失败，你还必须确保在失败点调用类的 dealloc 方法是安全的。

例如，假设你有一个对象，它有两个数组对象实例变量 anArray1 和 anArray2。（NSArray 和 NSMutableArray 在第 9 章中介绍；本示例无需了解它们的任何细节。）此外，假设两个数组都必须正确初始化，对象才能正常工作。array1 被分配为空数组，array2 使用 NSArray 初始化方法 initWithContentsOfFile: 从文件内容初始化。但是，如果指定路径下没有文件，initWithContentsOfFile: 将失败并返回 nil。如果发生这种情况，你的对象无法正确初始化，因此你的 init 应该清理并返回 nil。

以下代码展示了如何处理这种情况：

```
1 - (id) init
2 {
3   if ( self = [super init] )
4   {
5     anArray1 = [[NSMutableArray alloc] init];
6
7     if ( anArray1 == nil )
8     {
9       [self release];
10     return nil;
11   }
12
13    anArray2 =
14      [[NSArray alloc]
15        initWithContentsOfFile: @"//Users/rclaire/stuff"];
16
17    if ( anArray2 == nil )
18    {
19      [self release];
20              return nil;
21          }
22      }
23      return self;
24  }
25
26  - (void) dealloc
27  {
28      [anArray1 release];
29      [anArray2 release];
30      [super dealloc];
31  }
```

现在让我们逐行分析本示例中的代码：

- 第 3 行：调用超类 init，将返回值赋给 self，并检查其是否不为 nil。
- 第 5 行：分配并初始化 anArray1。
- 第 7 行：anArray1 的分配只有在内存完全耗尽时才会失败。如果发生这种情况，你将面临许多其他问题，程序可能很快就会崩溃。但是，为了规范并践行良好的代码卫生习惯，这行代码会检查 anArray1 是否为 nil。
- 第 9 行：如果 anArray1 为 nil，则对象无法初始化，因此代码会释放 self。如果不释放 self，分配给 self 的字节将泄漏。它们既未被使用，也未返回到堆中。

释放 self 会导致对象的 dealloc 方法被调用。第 28 行和第 29 行不会引起任何问题，因为此时 anArray1 和 anArray2 都为 nil。第 30 行调用超类的 dealloc 实现，该实现会释放超类声明的实例变量中存储的任何对象。

- 第 10 行：返回 nil 表示初始化失败。

如果 anArray1 成功创建，init 方法将继续：

- 第 13 行：分配 anArray2 并从文件 /Users/clark/stuff 的内容对其进行初始化。
- 第 17 行：检查 anArray2 是否成功创建。
- 第 19 行：如果无法创建 anArray2，则释放 self，导致调用 dealloc。第 28 行释放在第 5 行分配的 anArray1。
- 第 20 行：返回 nil 表示初始化失败。
- 第 23 行：如果 anArray1 和 anArray2 都不为 nil，且超类初始化未失败，则此行返回一个完全初始化的对象。

> 注意
> 执行 [self release] 后，self 中持有的对象不再有效。在对 self 调用 release 与返回 nil 之间，不应执行任何引用 self 的代码。如果不遵守此规则，并且违规代码被执行，将导致程序崩溃。

## 销毁对象

当你使用完对象时，如何摆脱它们？正确处理不再需要的对象很重要，以便其字节可以返回堆中供重用。在 Objective-C 中，你不会显式销毁对象。

如果你使用垃圾回收（参见第 15 章“垃圾回收”），你（大部分情况下）不需要担心销毁对象。一个名为垃圾回收器的独立进程会定期唤醒，确定哪些对象不再需要，并为你将其移除。

如果你使用引用计数，当你使用完自己创建或保留的对象时，向其发送一条 release 消息。如果 release 消息使对象的保留计数降至零，release 方法会调用对象的 dealloc 方法。对象的 dealloc 方法应该：

- 1. 向消失对象创建或保留的任何对象发送 release 消息。
- 2. 调用超类的 dealloc 方法。

前一节中 TeeShirt 类的 dealloc 方法如下：

```
- (void) dealloc
{
    [shirtColor release];
    [super dealloc]; // Important!
}
```

在前面的代码中，shirtColor 持有一个对象（一个 NSColor），该对象在创建 TeeShirt 实例时被保留。当 TeeShirt 对象即将消失时，必须用 release 消息来平衡该保留。否则，shirtColor 中持有的对象将成为潜在的内存泄漏。

[super dealloc] 这一行非常重要。它是 NSObject 的 dealloc 实现，负责将对象的字节返回到堆中。如果你的类与 NSObject 之间继承链中的任何类在其自身的 dealloc 中忘记调用 [super dealloc]，则不会调用 NSObject 的实现。用于对象存储的字节将被泄漏。编译器会帮助你，如果你忘记 [super dealloc]，它会发出警告。

