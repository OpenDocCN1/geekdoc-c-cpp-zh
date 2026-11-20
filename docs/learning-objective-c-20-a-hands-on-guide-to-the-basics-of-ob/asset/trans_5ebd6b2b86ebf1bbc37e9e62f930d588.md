
如果 whichGreeting 是 0，则发出正常问候；如果是 1，则发出 VIP 问候。对于任何其他值，记录一个错误。

- 修改 HelloObjectiveC.m 以分配第二个 Greeting 对象，并将其作为 vipGreeting 传递给 Greeter 对象。然后，添加一条语句，要求 Greeter 发出 vipGreeting 以及原始问候。

- 构建并运行您的程序以验证其运行正确。

本页故意留空

## 第二部分

## 语言基础

本书第二部分详细介绍了 Objective-C 2.0 语言。前三章（第 5 章，“消息传递”，第 6 章，“类和对象”，和第 7 章，“类对象”）涵盖了您需要了解的 Objective-C 核心内容。其余章节涵盖了您需要学习的其他主题，以便全面了解该语言。完成本部分后，您应该已经踏上成为熟练 Objective-C 程序员的道路。

本书这一部分包含以下章节：

- 第 5 章，“消息传递”
- 第 6 章，“类和对象”
- 第 7 章，“类对象”
- 第 8 章，“框架”
- 第 9 章，“常用 Foundation 类”
- 第 10 章，“Objective-C 中的控制结构”
- 第 11 章，“分类、扩展和安全性”
- 第 12 章，“属性”
- 第 13 章，“协议”

本页故意留空

## 消息传递

在 Objective-C 中，当您希望对象执行某个操作时，您向对象发送一条消息，作为响应，对象执行其方法之一。这与调用函数不完全相同。函数通常是静态绑定的——函数执行的代码在程序编译时确定。使用消息传递时，响应消息而执行的实际代码在执行时确定。在本章中，您将了解 Objective-C 消息传递的工作原理。本章涵盖方法、消息表达式和消息传递系统的机制。

### 方法

Objective-C 方法的结构与 C 函数非常相似（事实上，编译器最终会将方法转换为 C 函数）。主要有三点不同：

- 方法是代表定义它们的类的特定实例执行的。方法以隐藏变量 `self` 的形式接收对象实例的指针。（“隐藏”意味着您可以在方法中使用变量 `self`，即使它未在方法的参数列表或其他任何地方声明。）

- 方法可以直接访问对象的实例变量，而无需声明它们。

- 命名方法及其参数的语法与函数不同。

### 简单方法

假设您正在编写一个绘图程序，您的一个类是 `shape` 类，如此头文件所示：

```
@interface Shape : Graphic
{
    NSColor *outlineColor;
    NSColor *fillColor;
    ... // Other instance variables
}
... // Method declarations
@end
```

**注意**
NSColor 是在 AppKit 框架中定义的一个类。对于本书中的示例，您需要知道的关于 NSColor 的唯一事情是，它是一个表示用于屏幕或打印机绘图的颜色的类。

Shape 应该提供一个方法来返回对象的填充颜色。这样的方法如下所示：

```
1 - (NSColor*) fillColor
2 {
3   return fillColor; // fillColor is an instance variable
4 }
```

查看前面的示例：

- 第 1 行：开头的连字符 (-) 表示这是一个实例方法。当此方法在消息表达式中使用时，接收者是 **Shape** 类的实例。以加号 (+) 开头的方法是类方法，用于接收者为类名的情况。类方法在第 7 章，“类对象”中介绍。

- 第 3 行：方法的返回类型始终用括号括起来。这里，fillColor 的返回类型是 NSColor*，指向第 1 行中的 NSColor 对象的指针。

- 第 2 行和第 4 行：方法体由一个或多个用花括号 ({ ... }) 括起来的语句组成。

### 带参数的方法

有时，您需要将信息传递给方法，因此需要接受参数的方法。新来者对 Objective-C 最惊讶的事情之一是方法名称的形成方式。参数类型（用括号括起来）和参数名称出现在方法声明中，前面带有冒号。设置 Shape 填充颜色的方法声明如下所示：

```
- (void) setFillColor:(NSColor*) newFillColor;
```

冒号是方法名称的一部分。前面的方法的名称是

```
setOutlineColor:
not
setOutlineColor
```

如果方法有多个参数会怎样？这时事情可能开始变得奇怪：当方法有多个参数时，参数与方法名称的部分交错出现。同时设置 Shape 的轮廓颜色和填充颜色的方法声明如下所示：

```
- (void) setOutlineColor:(NSColor*) outlineColor
fillColor:(NSColor*) fillColor;
```

前面的方法的名称是：

```
setOutlineColor:fillColor:
```

请注意，每个参数都出现在冒号之后。

方法名称的部分不是参数标签，您不允许重新排列它们。

```
setOutlineColor:fillColor:
```

和

```
setFillColor:outlineColor:
```

是不同的方法。虽然您最初可能会觉得这种命名方法很奇怪，但它使编写描述性强、自文档化的方法名称变得容易。

方法（如同函数一样）可以接受可变数量的参数。接受可变数量参数的方法声明如下所示：

```
- (void) methodWithVariableNumberOfArguments:(id) arg1, ...;
```

逗号和省略号不是名称的一部分。前面的方法的名称是：

```
methodWithVariableNumberOfArguments:
```

### 方法名称约定

这不是 Objective-C 语言规范的正式部分，但在 Objective-C 中几乎是通用的命名约定：方法名称的每个部分都以小写字母开头，该部分名称中的任何后续单词都以大写字母开头，如下所示：

```
// Good form
- (void) setOutlineColor:(NSColor*) outlineColor
fillColor:(NSColor*) fillColor;
```

以下方法名称被视为不良形式，因为它不遵循约定：

```
// Bad form
- (void) setOutlineColor:(NSColor*) outlineColor
FillColor:(NSColor*) fillColor;
```

严格来说，冒号前不需要有任何名称字符。您可以写：

```
// Very bad form
- (void) setColors:(NSColor*)outlineColor
    :(NSColor*) fillColor;
```

那么前面的方法的名称将是 setColors::。

像 setColors:: 这样的名称是合法的，但它们会使您的代码非常难以阅读。

本页故意留空

### 消息传递

要求 Objective-C 对象执行其方法之一与调用函数不同。函数调用通常是静态绑定的：运行时发生的情况在编译时确定。当编译器遇到函数调用时，它会将跳转指令插入到构成函数体的代码中。Objective-C 使用一种称为消息传递的更动态系统。当您希望 Objective-C 对象执行其方法之一时，您向对象发送一条消息。对象通过执行与消息对应的方法来响应。

消息表达式具有以下形式：

```
[receiver message]
```

消息表达式用方括号括起来。接收者是将执行方法的对象。它接收消息。消息是您希望接收者执行的方法的名称，加上该方法接受的任何参数。

```
NSColor *newColor = ...
Shape *aShape = ...
[aShape setFillColor: newColor];
```

在前面的示例中，消息是：

```
setFillColor: newColor
```

这是如何工作的？当您执行消息表达式时，Objective-C 运行时会检查接收者并确定其类。运行时为每个类都有一个表，列出了类定义的方法，并将每个方法的名称与实现该方法的代码指针相关联。运行时从消息中获取方法名称，在接收者的类表中找到相应的指针，然后使用该指针执行方法的代码。此过程在本章后面的“内部机制”部分中进行了更详细的讨论。

> 不断使用诸如“向 aShape 发送 setFillColor: 消息”之类的短语会变得乏味。因此，人们（包括作者在内）经常说话不严谨，说“调用 setFillColor:”甚至“调用 setFillColor:。”
