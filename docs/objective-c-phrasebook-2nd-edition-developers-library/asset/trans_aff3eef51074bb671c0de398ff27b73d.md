

捕获所有异常，无论它们是如何抛出的。这还会捕获诸如 `@throw @"string"` 之类的内容；这些在 OS X 上不受官方支持，但仍然有效。

## 断言期望

```
@interface IgnoreAsserts : NSAssertionHandler
@end
@implementation IgnoreAsserts
- (void)handleFailureInFunction:(NSString*)functionName
    file:(NSString*)fileName
    lineNumber:(NSUInteger)line
    description:(NSString *)format, ...
{
    NSLog(@"Ignoring assert on line %d of %d() in %s",
            line, functionName, fileName);
}
@end

int main(void)
{
    [NSAutoreleasePool new];
    [[NSThread currentThread] threadDictionary]
        setObject: [[IgnoreAsserts new] autorelease]
            forKey: NSAssertionHandlerKey];
    NSCAssert(1 == 2, @"This might not be true");
    return 0;
}
```

来自：assert.m

在 C 代码中，标准库提供了一个 `assert()` 宏，当谓词参数求值为 false 时，它会记录一条消息并调用 `abort()`。Objective-C 版本稍微更有用一些。

Foundation 提供了两个宏，NSAssert() 和 NSCAssert()。如果你使用 C99（你应该使用），那么这些是可变参数宏，否则你需要使用变体，例如 NSAssert1()，它们接受固定数量的参数。NSAssert() 引用 self，因此只能在 Objective-C 方法体中使用；NSCAssert() 可以在 C 函数中使用。

与 C 变体不同，这些宏在断言为 false 时不会中止。相反，它们向每线程断言处理程序对象发送一条消息。该对象默认是 NSAssertionHandler 的实例，当你触发断言时会抛出 NSInternalInconsistencyException。你可以捕获此异常并恢复，但大多数情况下它会到达栈顶并导致程序中止。

如果你想要其他行为，可以创建 NSAssertionHandler 的自定义子类，并重写一个或两个断言处理方法。此示例忽略 C 函数中的断言，仅在遇到它们时记录一条消息。

```
$ ./a.out
a.out[4001:903] Ignoring assert on line 21 of
main in $
```

输出来自：assert.m

想要重写此行为相当罕见，但你可能有充分的理由这样做。最明显的原因之一是错误报告。当遇到断言时，意味着你的程序出了严重问题。你可能希望收集导致此问题的条件的一些信息并将其上传到错误跟踪系统，而不仅仅是崩溃。你可以通过定义 NS_BLOCK_ASSERTS 宏来禁用断言。这通常仅在性能关键代码中才值得这样做。通常，浪费一点 CPU 时间比继续在未定义状态下运行要好。

## 记录调试消息

```
- (void)log
{
    NSLog(@"%s:%d:%s (%d) Log message", __FILE__,
          __LINE__, __PRETTY_FUNCTION__, self);
}
```

我们在大量代码中已经使用了 NSLog() 函数。当你在终端中运行应用程序时，传递给 NSLog() 的消息会发送到标准错误流。在 OS X 上，图形应用程序中的 NSLog() 会将消息发送到系统控制台。在 Microsoft Windows 上，使用 GNUstep 时，它们会发送到系统事件监视器。NSLog() 函数写入一个格式字符串，前面带有日期、时间、进程名和进程 ID。当你在格式字符串中放入 %@ 格式说明符时，它使用与调试器完全相同的方法来获取对象的字符串表示。

注意：GNUstep Additions 框架提供了一组日志宏，即 NSDebugLog() 家族。这些宏包装了 NSLog()，但仅在用户默认值中设置特定值时才会记录日志。这些宏使得按方面或按框架轻松开启和关闭调试日志变得非常容易。

你还可以在构建格式字符串时使用编译器定义的特殊宏。__FILE__ 宏是一个包含当前源文件名的 C 字符串。__LINE__ 宏是一个包含当前行号的整数。最后，__PRETTY_FUNCTION__ 宏展开为一个包含当前输出方法或函数名的 C 字符串。

```
./a.out
2010-03-11 15:57:43.200 a.out[40861:903] nslog.m:9:- [Log log] ( <Log: 0x100112b70> ) Log message:
```

输出来自：nslog.m

本页故意留空

## Objective-C 运行时

正如我在本书开头所说，Objective-C 实现由两部分组成：编译器和运行时库。编译器获取源代码并将动态部分转换为对运行时库的调用。

运行时库是用 C 编写的，这意味着它是用 Objective-C 的一个子集编写的。运行时库的所有接口，包括由编译器生成的代码调用的接口，都对 Objective-C 代码可访问。

Objective-C 中所有动态内容都由运行时库实现。最明显的例子是消息发送。当你发送一条消息时，运行时负责决定由什么来处理它。这不是运行时库的唯一职责。它还处理语言的所有内省功能。它跟踪所有类和协议元数据，并将其暴露给程序员。

当你使用键值编码时，你（间接地）使用 Objective-C 运行时函数来查找接收器上的方法和实例变量。

## 按名称发送消息

```
id obj = [NSObject new];
SEL sel =
NSSelectorFromString(@"release");
IMP release = [obj methodForSelector: sel];
release(obj, sel);
```

来自：methodByName.m

Objective-C 方法是通过间接层调用的 C 函数。具体实现方式在不同运行时之间略有不同。在 NeXT 和 Apple 运行时中，简单的消息发送是使用 objc_msgSend() 函数实现的。

不幸的是，这不是你需要的唯一函数。该函数声明为返回 id，并适用于任何具有相同调用约定的方法。例如，在 Darwin/x86 上，对象指针在 eax 寄存器中返回。如果你返回浮点值，它在浮点寄存器中返回。如果你返回结构体，调用者中会为其分配空间，并将指针作为隐藏参数传递。

你必须记住调用 `objc_msgSend_stret()` 或 `objc_msgSend_fpret()` 之一。这相当混乱，因为这意味着你必须了解目标平台上的调用约定。

在 GNU 运行时中，这要简单得多。没有 `objc_msgSend()` 函数。相反，你可以调用 `objc_msg_lookup()`，然后在将其强制转换为正确类型后调用返回的函数指针。

在运行时之间可移植地做到这一点的最简单方法是使用 `NSObject` 上的 `-methodForSelector:` 方法。它返回一个指向你用于实现该方法的函数的指针，然后你可以调用它。它接受两个隐藏参数：接收器和选择器。

这几乎足以按名称调用方法。缺少的部分是将字符串转换为选择器的机制。`NSSelectorFromString()` 函数正好做到这一点。它接受一个 `NSString` 作为参数并返回一个选择器。然后你可以将其传递给 `-methodForSelector:`，并作为返回函数的第二个参数。

## 按名称查找类

```
Class nsview = NSClassFromString(@"NSView");
if (Nil == nsview)
{
    NSLog(@"Not linked against AppKit");
}
else
{
    id view = [nsview new];
    NSLog(@"View: %@", view);
}
```

来自：weakClass.m

运行时的职责之一是存储所有已加载类的表。你可以枚举此表，逐个查看每个类，或者可以使用它按名称查找类。

后者对于实现弱类引用特别有用。这些由 Modern Apple 运行时直接支持，但支持尚未通过语言暴露，因此不太有用。弱类引用的理念是你可以可选地使用一个类。

例如，你可能会在框架中编写一些使用 Foundation 类的代码，如果链接了 AppKit，则可以使用 AppKit 类。这样，该框架将在任何有 Foundation 实现的地方工作，但如果可用，则会利用 AppKit 功能。你还可以使用此机制来避免依赖

