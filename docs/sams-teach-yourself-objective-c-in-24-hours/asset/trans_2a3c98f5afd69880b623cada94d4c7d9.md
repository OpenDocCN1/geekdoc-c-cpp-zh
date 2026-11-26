

## 设置选择器

只要与创建 NSInvocation 实例时使用的消息签名兼容，就可以设置选择器。你使用 setSelector；其声明如下：

```
- (void)setSelector:(SEL)selector
```

你经常会看到此处使用的选择器与创建消息签名时使用的相同。这当然能确保兼容性，因为它们是相同的，但只要兼容即可：

```
[myInvocation setSelector:@selector(myMethod)];
```

对应的 getter 为：

```
- (SEL)selector
```

## 设置参数

NSInvocation 实例的参数存储在一个缓冲区中。第 0 个元素是目标，第 1 个是选择器。你使用刚才描述的访问器来访问它们，因此从数组的第 2 个元素开始操作。设置参数的声明如下：

```
- (void)setArgument:(void *)buffer atIndex:(NSUInteger)index
```

当将参数设置为对象时，请记住传入其指针，如下面一行代码所示：

```
[myInvocation setArgument:&myObjectForArgument atIndex:2];
```

对应的 getter 为：

```
- (void)getArgument:(void *)buffer atIndex:(NSUInteger)index
```

请记住，你传入的是指针，因此要检索前面代码中设置的相同参数，你需要这样写：

```
[myInvocation getArgument:&anArray atIndex:2];
```

## 获取结果

当你在代码中发送消息时，会接收到返回结果并可以将其赋值给变量，或者在表达式中使用它。当你在将来某个时间调用消息时，需要从调用中检索结果。其 getter 如下：

```
- (void)getReturnValue:(void *)buffer
```

使用此 getter 有两种方式：一种用于对象，另一种用于指针和对象以外的 C 变量。

对于对象，你在要访问结果的代码中像平常一样声明它。然后从 NSInvocation 中获取它，并传入变量的指针，如下面的代码所示：

```
[myInvocation getReturnValue:&myLocallyDeclaredVariable];
```

如果结果不是对象，则分配一个合适大小的缓冲区并传入。你可以通过询问方法签名来获取返回值的大小。而且，因为你在创建 NSInvocation 实例时使用了方法签名，可以向该实例请求签名。示例如下：

```
NSUInteger length = {[myInvocation methodSignature] methodReturnLength};
buffer = (void *)malloc(length);
[myInvocation getReturnValue:buffer];
```

## 调用 NSInvocation

拥有 NSInvocation 实例并设置其目标、选择器和参数后，可以使用以下方式调用它：

- - (void)invoke

你只需编写：

```
[myInvocation invoke];
```

可以使用以下方式简化此过程：

- - (void)invokeWithTarget:(id)anObject

这意味着你可以编写：

```
[myInvocation invokeWithTarget: myInstance];
```

在这种情况下，你需要设置选择器和参数，但无需单独设置目标。

除了这些方法，还可以使用 NSObject 的 NSTimer 子类来调用 NSInvocation 实例。

## 测试实例是否能响应选择器

如前所述，Objective-C 的消息结构在很大程度上在运行时实现。这提供了很大的灵活性，但也意味着你可能会在运行时生成错误，而在其他语言中，这些错误会在编译时被捕获。这不仅仅是错误出现时间不同的问题。在大多数情况下，这意味着最终用户而非开发者会看到该错误。

为避免此类情况，你可以检查类是否能响应某个选择器。其声明如下：

```
- (BOOL)respondsToSelector:(SEL)aSelector
```

你可以编写：

```
BOOL myBool = [self.myCurrencyConverter respondsToSelector:@selector (calculate)];
```

或

```
BOOL myBool = [self.myCurrencyConverter respondsToSelector: mySelector];
```

它在 NSObject 协议中声明，因此可用于所有类的所有实例。

一个配套的类方法允许你测试类：

```
+ (BOOL)instancesRespondToSelector:(SEL)aSelector
```

## 总结

消息是 Objective-C 的核心，也是它与其他一些面向对象编程语言最大的区别之一。在本小时中，你探讨了消息的构建方式以及如何在代码中自行构建消息。你还了解了如何不仅在需要时执行和调用消息，还可以作为预打包的消息，在需要时发送。

## 问答

**Q. 如何在使用 performSelector 和使用 NSInvocation 之间进行选择？**

**A.** performSelector 适用于零个、一个或两个参数的消息。此外，它们必须是 id 类型且必须是对象。

**Q. 什么是运行时？**

**A.** 它是实现 Objective-C 运行时动态特性的数据结构和函数。它不是可选的，但它就在那里，你很少需要担心它。它大部分用 C 和汇编语言编写。它为 Objective-C 提供了基础，但使用的是早期的语言。

## 研讨会

### 测验

- 1. 如何确保你发送的消息有效？
- 2. NSInvocation 将 Objective-C 消息转换为什么？

### 测验答案

- 1. 将其封装在选择器中，并使用 respondsToSelector 针对接收者进行测试。
- 2. NSInvocation 将 Objective-C 消息转换为一个对象。

### 活动

探索 developer.apple.com 上的示例代码，了解如何使用选择器。良好的选择如下：

- 使用 iOS 上的任何 Xcode storyboard 模板，并搜索实现栏按钮项的代码。（通常位于 viewDidLoad 中。）你将看到选择器如何附加到这些按钮上。
- 查看 MenuMadness 示例代码，了解选择器如何附加到 OS X 上的菜单命令。

## 第 13 小时

### 在基础之上构建

## 本小时你将学到

- 探索扩展 Objective-C 的框架
- 理解 Foundation 的策略和范式
- 使用可变类
- 使用类簇
- 处理通知

## 探索 Foundation 框架

本书介绍的是 Objective-C 语言；Cocoa 和 Cocoa Touch 框架超出了本书的范围。但是，Foundation 框架是相关的。最早的 Objective-C 指南是 Brad J. Cox（他与 Tom Love 共同开发了该语言）于 1986 年出版的 *面向对象编程：一种演化方法*。它描述了 NeXT 扩展之前以及后来在 Apple 的扩展之前（这些扩展最终形成了 OS X 和 iOS）的 Objective-C。本书中列出的对象和方法大部分至今仍是语言的一部分。它们在 1986 年被组织成集合；今天它们被组织成 *框架*，一种略有不同的结构，但仍然是组织对象的工具。

这些类和方法是语言本身的一部分：今天，它们是 Foundation 框架（有时简称为 Foundation）的一部分。它们包括根类 `NSObject`。例如，在第 12 小时“使用选择器路由消息”中详细讨论的 `performSelector` 方法，在 Cox 的书中是 `NSObject` 的方法。今天，它已从 `NSObject` 本身移至 `NSObject` 协议，但这是一个相对较小的变化。

主要的 Cocoa 和 Cocoa Touch 框架是 AppKit（OS X）和 UIKit（iOS）。它们与 Foundation 框架的区别在于，Foundation 与用户界面无关。因此，窗口、视图和控件在 Foundation 中都找不到。还有许多其他 Cocoa 框架，例如 Core Data、通讯录、WebKit（仅在 OS X 上公开）、iAd（仅限 iOS）和偏好设置面板（仅限 OS X）。这些也超出了本书的范围。

