

[super dealloc];
}
@end

你可以通过创建一个 Ship 并释放它来查看 dealloc 方法的实际运行情况，如下所示：

```
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Ship *ship = [[Ship alloc] init];
        [ship autorelease];
        NSLog(@"Ship should still exist in autoreleasepool");
    }
    NSLog(@"Ship should be deallocated by now");
    return 0;
}
```

这也演示了自动释放对象的工作原理。dealloc 方法直到 @autoreleasepool 块结束时才会被调用，因此前面的代码应输出以下内容：

```
Ship should still exist in autoreleasepool
Deallocating a Ship
Ship should be deallocated by now
```

请注意，main() 中的第一条 NSLog() 消息会在 dealloc 方法中的消息之前显示，尽管它是在 autorelease 调用之后被调用的。

## ARC 中的对象释放

但是，如果你使用自动引用计数，所有实例变量都会自动释放，[super dealloc] 也会为你调用（你绝不应该显式调用它）。因此，你唯一需要担心的是非对象变量，例如使用 C 的 malloc() 创建的缓冲区。

与 init 类似，如果你的对象在释放前不需要任何特殊处理，就不必实现 dealloc 方法。在自动引用计数环境中，这通常是常态。

## 私有方法

对于从 C# 转向 Objective-C 的开发者来说，一个巨大的障碍是表面上缺乏私有方法。与 C# 不同，Objective-C 类中的所有方法都对第三方开放；但是，可以模拟私有方法的行为。

请记住，客户端只导入类的接口（即头文件）——它们永远不应该看到底层实现。因此，通过在实现文件中添加新方法而不将其包含在接口中，我们可以有效地对其他对象隐藏方法。诚然，这更多是基于约定而非“真正的”私有方法，但其本质功能相同：尝试调用接口中未声明的方法会导致编译器错误。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_65_0.png)

## 图 25：尝试调用“私有”方法

例如，假设你需要向 Ship 类添加一个名为 prepareToShoot 的私有方法。你只需在 Ship.h 中省略它，同时将其添加到 Ship.m 中即可：

```
// Ship.h
@interface Ship : NSObject
@property (weak) Person *captain;
- (void)shoot;
@end
```

这声明了一个名为 shoot 的公共方法，它将使用私有 prepareToShoot 方法。相应的实现可能如下所示：

```
// Ship.m
#import "Ship.h"
@implementation Ship {
    BOOL _gunIsReady;
}
@synthesize captain = _captain;
- (void)shoot {
    if (_gunIsReady) {
        [self prepareToShoot];
        _gunIsReady = YES;
    }
    NSLog(@"Firing!");
}
- (void)prepareToShoot {
    // Execute some private functionality.
    NSLog(@"Preparing the main weapon...");
}
@end
```

从 Xcode 4.3 开始，你可以在实现中的任何位置定义私有方法。如果在编译器看到私有方法之前就使用它（如前面的示例所示），编译器会检查实现块的其余部分以查找方法定义。在 Xcode 4.3 之前，你必须要么在文件中其他位置使用私有方法 _之前_ 定义它，要么使用类扩展进行前置声明。

类扩展是 **类别** 的一种特殊情况，将在即将到来的章节中介绍。正如无法将方法标记为私有一样，也无法将方法标记为受保护；但是，正如我们将在下一章中看到的，类别提供了一种强大的受保护方法替代方案。

## 选择器

选择器是 Objective-C 表示方法的方式。它们让你动态地“选择”对象的一个方法，该方法可用于在运行时引用方法、将方法传递给另一个函数，以及判断对象是否具有特定方法。就实际用途而言，你可以将选择器视为方法的替代名称。

![](img/4d54a0ce1dc13f2878faf89244b43ccd_66_0.png)

图 26：开发者对方法的表示与 Objective-C 对方法的表示

在内部，Objective-C 使用一个唯一数字来标识程序中使用的每个方法名称。例如，名为 sayHello 的方法可能转换为 4984331082。这个标识符称为 **选择器**，它比方法的完整字符串表示更高效，是编译器引用方法的方式。重要的是要理解，选择器仅表示方法名称——而非特定的方法实现。换句话说，由 Person 类定义的 sayHello 方法与由 Ship 类定义的 sayHello 方法具有相同的选择器。

使用选择器的三个主要工具是：

- @selector() – 返回与源代码方法名称关联的选择器。
- NSSelectorFromString() – 返回与方法名称字符串表示关联的选择器。此函数使在运行时定义方法名称成为可能，但其效率低于 @selector()。
- NSStringFromSelector() – 从选择器返回方法名称的字符串表示。

如你所见，在 Objective-C 中有三种表示方法名称的方式：源代码、字符串或选择器。以下图形展示了这些转换函数：

## @selector()

![](img/4d54a0ce1dc13f2878faf89244b43ccd_67_0.png)

## NSSelectorFromString()

![](img/4d54a0ce1dc13f2878faf89244b43ccd_67_1.png)

## NSStringFromSelector()

![](img/4d54a0ce1dc13f2878faf89244b43ccd_67_2.png)

图 27：在源代码、字符串和选择器之间转换

选择器存储在一种名为 SEL 的特殊数据类型中。以下代码片段演示了前一图中所示三个转换函数的基本用法：

```
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        SEL selector = @selector(sayHello);
        NSLog(@"%@", NSStringFromSelector(selector));
        if (selector == NSSelectorFromString(@"sayHello")) {
            NSLog(@"The selectors are equal!");
        }
    }
    return 0;
}
```

首先，我们使用 `@selector()` 指令来找出名为 `sayHello` 的方法的选择器，这是方法名称的源代码表示。请注意，你可以将 _任何_ 方法名称传递给 `@selector()`——它不必在程序的其他地方存在。接下来，我们使用 `NSStringFromSelector()` 函数将选择器转换回字符串，以便在输出面板中显示。最后，条件语句表明选择器与方法名称具有一对一的对应关系，无论你是通过硬编码的方法名称还是字符串来查找它们。

## 方法名称和选择器

前一个示例使用了一个不接受参数的简单方法，但能够传递 _确实_ 接受参数的方法很重要。请回顾，方法名称由主方法名称与所有参数名称连接而成。例如，具有 _签名_ 的方法

```
- (void)sayHelloToPerson:(Person *)aPerson
    withGreeting:(NSString *)aGreeting;
```

将具有方法 _名称_：

```
sayHelloToPerson:withGreeting:
```

这就是你要传递给 `@selector()` 或 `NSSelectorFromString()` 以返回该方法标识符的内容。选择器仅适用于方法 _名称_（而非 _签名_），因此选择器与签名之间 _不_ 具有一对一的对应关系。结果，上一个示例中的方法 _名称_ 也将匹配具有不同数据类型的签名，包括以下内容：

```
- (void)sayHelloToPerson:(NSString *)aName
    withGreeting:(BOOL)useGreeting;
```

Objective-C 命名约定的详尽性避免了大多数令人困惑的情况；但是，单参数方法的选择器仍然可能很棘手，因为在方法名称末尾追加冒号实际上会将其变成 _完全不同的_ 方法。例如，在以下示例中，第一个方法名称不接受参数，而第二个方法接受参数：

```
sayHello
sayHello:
```

同样，命名约定在很大程度上消除了混淆，但你仍需确保知道何时需要在方法名称末尾添加冒号。这是一个

