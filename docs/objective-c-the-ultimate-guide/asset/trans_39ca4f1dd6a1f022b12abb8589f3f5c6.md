

## 编译和构建框架

要正确为模拟器和 iPhone 等真实设备构建我们的框架，首先必须拥有适当的架构设置。

打开我们框架的 .xcodeproj 文件，导航到构建设置选项卡，搜索有效架构（Valid Architectures）设置。我们会发现调试和发布选项中已包含 armv7、armv7s 和 arm64 值；如果没有，请添加它们；与真实设备的兼容性需要这些架构。

我们可以在调试和发布模式下为模拟器添加 Any Simulator SDK 选项。将 x86_64 和其他架构添加到此设置中。

## 将应用程序框架上传到 App Store

在为我们的软件创建成功的归档并将其发送到 App Store 之前，请确保以下事项：

- 如果我们想在框架中启用 bitcode，请确保已将 bitcode 设置添加到框架中。进入框架项目设置，为每个目标，在调试和发布模式下将启用 Bitcode（Enable Bitcode）选项更改为 YES。

搜索 bitcode 配置。将 -fembed-bitcode 添加到调试和发布模式，或者将 -fembed-bitcode-marker 添加到调试模式，将 -fembed-bitcode 添加到发布模式。

将位码生成模式（BITCODE GENERATION MODE）添加到用户定义设置（User Defined）部分，然后为调试和发布模式添加 bitcode，或者在调试模式下添加标记，在发布模式下添加 bitcode。

- 打开我们的 App 项目，导航到目标 App 设置，然后进入构建阶段（Build Phases）页面，我们可以在其中添加以下运行脚本（Run Script），以在上传构建之前消除不兼容的架构。

将输入文件路径指定为 our.framework 文件路径，例如

```
$(SRCROOT)/Frameworks/AppColors/AppColors.framework
```

## Objective-C 中的内存管理

内存管理是每种编程语言中必不可少的过程。它是对象在需要时分配内存、在不再需要时释放内存的过程。对象内存管理是一个性能问题；如果应用程序不释放未使用的对象，其内存占用将增加，性能会下降。

Objective-C 内存管理方法可分为两类。

- “手动保留-释放”或 MRR
- “自动引用计数”或 ARC

## “手动保留-释放”或 MRR

在 MRR 中，我们通过独立跟踪项目来显式管理内存。这是通过使用一种称为引用计数的模型来实现的，该模型由 Foundation 类 NSObject 与运行时环境结合提供。

MRR 和 ARC 之间的唯一区别在于，在前者中我们手动处理保留和释放，而在后者中则自动处理。

下图展示了 Objective-C 中内存管理的工作原理示例。

![](img/71198cb7d44aaff73322e67f971b537e_242_0.png)

手动保留-释放。

上图显示了 Class A 对象的内存生命周期。如您所见，保留计数显示在对象下方；当保留计数达到 0 时，该项目被释放，其内存将重新分配给其他对象使用。

NSObject 中的 alloc/init 函数用于构建 Class A 对象。当前保留数为 1。

现在 Class B 保留了 Class A 的对象，Class A 的对象现在具有 2 的保留计数。

然后该项目被 Class C 复制。它现在被构建为 Class A 的新实例，具有相同的实例变量。保留计数为 1，而不是原始对象的保留计数。图中的第二条水平线表示此情况。

Class C 使用 release 方法释放复制的对象，导致保留计数降至 0，项目被销毁。

原始 Class A 对象的保留计数为 2，在销毁前必须释放两次。这是通过使用 Class A 和 Class B 的 release 语句将保留计数分别设置为 1 和 0 来完成的。对象最终被销毁。

## 基本 MRR 规则

- 我们拥有所创建的所有内容：以“alloc”、“new”、“copy”或“mutableCopy”开头的方法用于构建对象。
- 我们可以使用 retain 来获取对象的所有权：接收到的对象通常保证在接收它的方法内保持有效。该方法也可以安全地将对象返回给其调用者。Retain 用于两种场景。
- 我们使用访问器方法或 init 方法来获取我们希望保存为属性值的对象的所有权。
- 为了避免对象因另一个操作而失效。
- 当我们不再需要某物时，必须放弃其所有权：release 消息或 autorelease 消息用于放弃对项目的控制。因此，在 Cocoa 术语中，放弃对项目的所有权被称为“释放”对象。
- 我们不得放弃不拥有的东西的所有权：这是先前提到的政策规范的后果。

```objectivec
#import <Foundation/Foundation.h>

@interface SampleClass : NSObject
- (void)sampleMethod;
@end

@implementation SampleClass
- (void)sampleMethod {
    NSLog(@"Hello, Everyone \n");
}

- (void)dealloc {
    NSLog(@"Object deallocated");
    [super dealloc];
}

@end

int main() {
    /* my first program in the Objective-C */
    SampleClass *sampleClass = [[SampleClass alloc] init];
    [sampleClass sampleMethod];

    NSLog(@"Retain Count after the initial allocation: %d",
    [sampleClass retainCount]);
    [sampleClass retain];

    NSLog(@"Retain Count after the retain: %d",
    [sampleClass retainCount]);
    [sampleClass release];
    NSLog(@"Retain Count after the release: %d",
    [sampleClass retainCount]);
    [sampleClass release];
    NSLog(@"SampleClass dealloc will call before this");

    // Should set object to nil
    sampleClass = nil;
    return 0;
}
```

## “自动引用计数”或 ARC

自动引用计数（ARC）采用与 MRR 相同的引用计数方法，但它会在构建时为我们插入适当的内存管理方法调用。对于新项目，我们强烈建议采用 ARC。如果我们使用 ARC，通常不需要知道本章中详细介绍的底层实现，但在某些情况下可能会有所帮助。

在 ARC 中，我们不需要引入 release 和 retain 方法，因为编译器会处理这些。Objective-C 的核心方法论未发生变化。在内部，它使开发人员更容易编写代码，而无需担心保留和释放操作，从而减少编写的代码量和内存泄漏的风险。

Mac OS X 还与 MRR 一起使用一种称为垃圾回收的概念，但自 OS X Mountain Lion 中弃用以来，它就不再被支持。此外，垃圾回收从未可用于 iOS 对象。在使用 ARC 时，OS X 上也不使用垃圾回收。

这是一个 ARC 示例。由于在线编译器不支持 ARC，因此此代码无法运行。

```objectivec
#import <Foundation/Foundation.h>

@interface SampleClass : NSObject
- (void)sampleMethod;
@end

@implementation SampleClass
- (void)sampleMethod {
    NSLog(@"Hello, everyone \n");
}
- (void)dealloc {
    NSLog(@"Object deallocated");
}
@end

int main() {
    /* my first program in the Objective-C */
    @autoreleasepool {
    SampleClass *sampleClass = [[SampleClass alloc] init];
    [sampleClass sampleMethod];
    sampleClass = nil;
    }
    return 0;
}
```

## 防止内存相关问题的有效程序

不当内存管理会导致两种主要类型的问题：

- 释放或擦除当前正在使用的数据。
- 这通常会导致程序崩溃，或者在最坏的情况下，用户数据损坏。
- 内存泄漏是由于未能释放非活动数据引起的。
- 当分配的内存未被释放，尽管永远不会再次使用时，就会发生内存泄漏。由于内存泄漏，我们的程序使用的内存量不断增加，这可能导致系统性能不佳或我们的应用程序终止。

## 使用分析工具调试内存问题

我们可以使用 Xcode 中包含的 Clang 静态分析器在编译时查找代码中的缺陷。

如果确实出现内存管理问题，我们可以使用其他工具和方法来识别和诊断问题。

技术笔记 TN2239《iOS 调试魔法》中解释了许多工具和方法，包括使用 NSZombie 来帮助检测过度释放的对象。

可以使用 Instruments 来监控引用计数事件并检测内存泄漏。

## 内存管理的目标

任何内存管理系统的目标都是降低程序的内存占用。通过控制应用程序中生成的对象的生命周期来实现这一点。根据内存管理最佳实践，对象只应在必要的时间内存在，而不能多存在一毫秒。

iOS 和 OS X 应用程序已开发出一种对象所有权模型。内部引用计数机制跟踪有多少个所有者

