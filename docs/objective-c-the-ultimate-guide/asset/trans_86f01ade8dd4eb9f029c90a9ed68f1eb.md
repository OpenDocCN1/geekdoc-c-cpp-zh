

## 为什么要进行对象函数式编程？

与面向对象编程相比，对象通常是不可变的，至少从外部来看；方法通常进行计算但不会引起可见的后果。与函数式编程相比，函数较少作用于被动数据结构，而更频繁地作为属于对象或对象类型的方法，能够访问其私有数据和行为。

为实现关键结果（例如在屏幕上显示数据），会采用适当的机制；这些机制可能采取多种形式。

编程并非以“任意”的方式实现所需行为。软件的创建和改进应当高效，且结果应当高质量。面向对象编程和函数式编程以各自独特的方式协助实现这一目标。

一方面，这种方法培养了积极的特性，例如局部可理解性和模块可组合性。另一方面，其典型的命令式侧重阻碍了这些积极特性。此外，可变对象在并行环境中不易安全使用，纯粹的面向对象编程对于小型应用有时也过于繁琐。相比之下，函数式方法以其轻量级特性及其对副作用的限制和隔离而著称。

函数式方法在组织软件系统、抽象数据和消除不必要的依赖方面提供的工具较少。相比之下，面向对象方法通过其关联对象和属性提供了有效的解决方案。

因此，一种策略的优势是另一种策略的劣势。结合两种策略可以发挥各自的优势并弥补各自的不足。我们可以同时获得两者的潜在好处，而没有它们的缺点。这一承诺得以实现的程度也取决于所使用的语言。

## Objective-C 函数式编程

这是所谓的 Objective-C：

```
@interface NSArray (Map)
DefineMethod(map, id (^)(id), NSArray*) ;
DefineMethod(reduce, id (^)(id), NSArray*) ;
@end
```

```
@interface NSString (Funcs)
DefineProperty(uppercaseString, NSString*) ;
DefineMethod(plus, NSString*, NSString*) ;
@end
```

```
int main()
{
Print(@[@"foo", @"bar", @"baz"].map(NSString.uppercaseString));
// -> ( FOO, BAR, BAZ )
Print(@"Hello"_plus(@" I Miss you"));
// -> Hello I Miss you
Print(@[@"foo", @"bar", @"baz"].reduce(NSString.
// -> foobarbaz
InstanceProperty massUppercaser = NSArray.map(NSString.uppercaseString) ;
Print(massUppercaser(@[@"abc",@"def"])) ;
// -> ( ABC, DEF )
InstanceProperty exclaimate = NSString.plus(@"!") ;
Print(@[@"quick", @" to batmobile"].map(NSString.uppercaseString).map(exclaimate).reduce(NSString.
// -> QUICK! TO THE BATMOBILE!
}
```

它确实可以编译和运行。方法 NSArray.map、NSArray.reduce 和 NSString.plus 是作为标准 Objective-C 方法实现的：

```
@implementation NSString (Plus)
- (NSString*) plus: (NSString*) string
{
return [self stringByAppendingString:string] ;
}
@end
```

基本概念是构建不同的无参数方法（例如 -[NSString plus] 而不是 -[NSString plus:]），这些方法返回一个块，该块接受一个参数，该参数用作真实方法的参数。如果我们需要重新阅读那句话也没关系，但这并不困难。

为每个方法构建块包装器实现会很繁琐。借助 resolveInstanceMethod，Objective-C 运行时允许我们按需添加方法。这几乎出奇地简单。

重点就在这里。这个 hack 很可能充满了问题，因此不要将其用于任何重要事情。

在过程中我们的一些随机想法：

### 关于函数式编程

exclaimate = NSString.stringPlus(@"!!"); 是函数式编程中 NSString.plus 函数的偏函数应用。它生成一个少一个参数的新函数。（这是指柯里化还是偏函数应用？我们不确定；我的印象是，对于两个或更少参数的函数，两者是一样的。）

我们在函数式编程方面是新手。这些块属性很可能被称为幺半群。

### 关于 ObjC 运行时

在 Objective-C 中，要在运行时添加类方法，有必要向元类添加实例方法。类方法是类的元类的实例方法。

同样，resolveClassMethod 大部分情况下可以被忽略。当 resolveClassMethod 失败时，运行时会运行元类的 resolveInstanceMethod。

因为我关心自己的心理健康，我们只包含了对象（id）参数和返回类型的支持。使用 NSInvocation 和 va args，我们开始尝试具有多个参数的方法，但事情变得难以控制。

因为 YOLO，我们正在进行方法交换。[NSObject resolveInstanceMethod]。这很强大；它可比于修改语言的分发机制。

Clang 支持用于属性和无参数方法签名的点表示法，包括类方法。类方法可以替换 [Class method]。但是，它们不支持自动补全。

因为我们关心个人福祉，我们只包含了对象（id）参数和返回类型的支持。使用 NSInvocation 和 va args，我们已经开始尝试参数大于 1 的方法，但事情变得难以控制。

### 关于 Objective-C 和语言设计

我之前说过 Objective-C 相当灵活。总的来说，它不会过多抱怨：动态语言主导一切。一如既往，最不有趣的方面是愚蠢的块语法。

使用一种与其创建目的完全不同的编码风格的编程语言很有趣。但是，如果你检查 20 世纪 90 年代中期的 Objective-C 源文件并将其与现代 UIKit 进行比较，你会发现它们不是同一种语言。在旧式 ObjC 中，id 类型被推断用于参数和返回类型（它仍然有效），方法通常返回 self 而不是 void。¹

在 Objective-C 社区中，高阶消息传递并非新概念。当然，有 KVC 集合操作符，例如 [items valueForKeyPath:@"@sum.price"]；NSInvocation 的存在本身就表明语言维护者长期以来一直对这一领域感兴趣。

在 UIKit 和 stackoverflow 之前，cocoaedev.com 上有这个页面：http://cocoadev.com/HigherOrderMessaging。

我们想知道，如果以函数式编程为重新设计 Cocoa Target-Action 范式，它会是什么样子。最后的考虑是，我们将块方法实现为只读属性。如果方法属性是可读写的呢？在运行时，我们可能会为整个类或特定实例编写 NSString.plus = <something else>。

## 编写 Objective-C 代码

如果我们从未为 iOS 或 Mac OS X 开发过，就必须熟悉 Objective-C，这是主要的编程语言。Objective-C 不是一种难学的编程语言，一旦熟悉它，我们就会认识到它的美。Objective-C 编程语言允许复杂的面向对象编程。它通过添加类和方法定义的语法来扩展传统的 ANSI C 编程语言。此外，它鼓励类和接口的动态扩展，任何类都可以采用。

如果我们熟悉 ANSI C，下面的材料应该能帮助你学习 Objective-C 的基本语法。如果我们用其他面向对象语言编写过代码，我们会发现 Objective-C 支持许多传统的面向对象原则，如封装、继承和多态。

《Objective-C 编程语言》全面解释了 Objective-C 语言。

Objective-C 语言是 C 编程语言的超集。

Objective-C 编程语言定义了建立类和方法、调用对象方法、动态扩展类以及开发特定于问题的编程接口的语法。作为 C 编程语言的超集，Objective-C 提供与 C 相同的语法。我们可以访问所有标准组件，包括基本类型（int、float 等）、结构体、函数、指针以及 if...else 和 for 表达式等控制流结构。此外，我们可以访问标准 C 库函数，例如 stdlib.h 和 stdio.h 中定义的函数。

Objective-C 通过以下语法和特性扩展了 ANSI C：

- 引入新类
- 类方法和实例方法
- 调用方法（称为消息传递）
- 声明属性（以及从中自动合成访问器方法）
- 静态和动态类型
- 块是封闭的代码部分，可以在任何时刻执行
- 作为基本语言扩展的协议和分类

如果我们目前不熟悉这些 Objective-C 特性，请不要担心。随着我们继续阅读这篇文章，你将了解更多关于它们的内容。如果我们是刚接触面向对象概念的过程式程序员，将对象视为带有相关方法的结构可能会有所帮助。这个概念与事实相去不远，尤其是关于运行时实现。

除了提供其他面向对象编程语言中大多数抽象和方法之外，Objective-C 还是一种高度动态的编程语言，这是其最重要的特性。它之所以是动态的，是因为它允许应用程序的行为在

