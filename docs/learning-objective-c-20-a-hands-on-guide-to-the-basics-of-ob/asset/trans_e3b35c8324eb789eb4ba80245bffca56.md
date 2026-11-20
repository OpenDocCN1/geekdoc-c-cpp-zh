

Cocoa 类 NSOperationQueue 为 GCD 提供了高级接口。其思路很简单：你创建一个 NSOperationQueue，并以块的形式添加工作单元供队列执行。在 NSOperationQueue 下方，GCD 负责在单独的线程上安排执行该块：

```
NSOperationQueue *queue = [[NSOperationQueue alloc] init];
```

```
[queue addOperationWithBlock: ^{(void) doSomething; }];
```

```
// doSomething will now execute on a separate thread
```

- 传递给 GCD 的块（无论是通过 NSOperationQueue 还是通过底层 C 接口）必须采用以下形式：
- void (^block)(void)

它不能接受参数或返回值。

- GCD 机制负责复制提交给它的块，并在不再需要时释放它们。

> 注意
> 并发编程是一个复杂的话题。有关 NSOperationQueue 和 GCD 的完整讨论，请参阅 Apple 的并发编程指南。2

## 集合类

Foundation 集合类现在具有可以将块应用于集合中每个对象的方法。NSArray 具有以下方法：

- - (void)enumerateObjectsUsingBlock:
- (void (^)(id obj, NSUInteger idx, BOOL *stop))block

该方法为数组中的每个对象调用一次 block；传递给 block 的参数为：

- obj，指向当前对象的指针。
- idx，当前对象的索引（idx 相当于普通 for 循环中的循环索引）。
- stop，指向 BOOL 的指针。如果 block 将 stop 设置为 YES，
- -enumerateObjectsUsingBlock: 在 block 返回时终止。它相当于普通 C 循环中的 break 语句。

清单 16.5 使用 -enumerateObjectsUsingBlock: 记录数组中每个对象的描述。

## Listing 16.5 DescribeArrayContents.m

```
#import <Foundation/Foundation.h>
int main (int argc, const char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    NSArray *array =
    [NSArray arrayWithObjects: @"dagger", @"candlestick",
    @"wrench", @"rope", nil];
    void (^loggingBlock)(id obj, NSUInteger idx, BOOL *stop) =
    ^(id obj, NSUInteger idx, BOOL *stop) {
        NSLog(@"Object number %d is a %@",
        idx, [obj description]);
    };
    [array enumerateObjectsUsingBlock: loggingBlock];
    [pool drain];
    return 0;
}
```

如果你构建并运行此程序，应该会看到以下结果：

```
DescribeArrayContents [50642:a0b] Object number 0 is a dagger
DescribeArrayContents [50642:a0b] Object number 1 is a candlestick
DescribeArrayContents [50642:a0b] Object number 2 is a wrench
DescribeArrayContents [50642:a0b] Object number 3 is a rope
```

## 结束回调

本书中我没有多谈 AppKit，但我假设你熟悉在 Mac OS X 上保存文件。你在应用中选择 **文件 > 保存**，如果这是首次保存该文件，将出现一个保存表单，以便你命名文件并选择保存位置。你做出选择并点击保存，或者如果你改变了主意，可以点击取消。点击其中一个按钮后，表单会滑上并消失。

当你调用启动表单的方法时，Cocoa 会给你机会注册一些代码，以便在用户关闭表单时执行。（这就是你放置实际将文件保存到磁盘的代码的地方。）

在 Mac OS X Snow Leopard (v10.6) 之前，保存表单是使用这个相当棘手的方法启动的：

```
- (void)beginSheetForDirectory:(NSString *)path
file:(NSString *)name
modalForWindow:(NSWindow *)docWindow
modalDelegate:(id)modalDelegate
didEndSelector:(SEL)didEndSelector
contextInfo:(void *)contextInfo
```

当用户关闭表单时，表单会将由选择器 `didEndSelector` 表示的消息发送给注册为 `modalDelegate` 的对象。通常，`modalDelegate` 是启动面板的对象。`didEndSelector` 采用以下形式：

```
- (void)savePanelDidEnd:(NSSavePanel *)sheet
returnCode:(int)returnCode
contextInfo:(void *)contextInfo;
```

- - sheet 是指向 NSSavePanel 对象本身的指针。
- - returnCode 是一个整数，指定用户点击了哪个按钮。
- - contextInfo 是指向调用 beginSheetForDirectory: ... 时传递的信息的盲指针。这就是你将信息从调用表单的对象传递给负责处理用户输入的代码的方式。

对于 Mac OS X Snow Leopard 及更高版本，上述方法已被弃用，并替换为以下方法：

```
- (void)beginSheetModalForWindow:(NSWindow *)window
completionHandler:(void (^)(NSInteger result))handler
```

你只需传入一个块，在表单关闭时执行。该块可以捕获所需的任何上下文，因此不需要盲 `contextInfo` 指针。

> **注意**
> file 和 directoryPath 参数已作为不涉及块的单独清理的一部分被移除。

3. 在某个主要操作系统版本中状态更改为弃用的方法，在该版本中仍然可用，但可能会在未来的主要操作系统版本中被移除。例如，在 Mac OS X 10.6 中标记为弃用的方法可能在 Mac OS X 10.7 中不可用。

## 样式问题

将块字面量的语句放在单行上会使调试变得困难；例如：

```
^(void){doStuff; doMoreStuff; evenMore; keepGoing; lastStatement;}
```

你可以在 `doStuff;` 上设置调试器断点，但无法逐步执行或在块中的任何其他语句上设置断点。如果你在 `doStuff;` 上停止并尝试单步执行，调试器会跳转到块字面量之后的行——这使得无法调试字面量中的后续行。如果你的块字面量并非微不足道且可能需要调试，你应该将块主体中的语句分行放置，如下所示：

```
^(void) {
    doStuff;
    doMoreStuff;
    evenMore;
    keepGoing;
    lastStatement;
}
```

如前所述，你可以将块字面量直接放在函数或方法调用中：

```
someFunction( otherArgs, ^(void) { doStuff;
                  doMoreStuff;
                  evenMore;
                  keepGoing;
                  lastStatement; } );
```

你也可以将块分配给块指针变量，并使用块指针作为参数。你选择哪种取决于个人偏好：有些人讨厌创建额外变量（编译器可能会将其优化掉），而另一些人则发现将块字面量放在函数调用中会使代码难以阅读。

## 一些哲学上的保留意见

块非常通用，显然是 Apple 对 Objective-C 和 Mac OS X 未来规划的重要组成部分。然而，块带来了一些值得思考片刻的问题：

- “块”一词已经被使用。它在几乎所有 C 语言书籍中都与“复合语句”互换使用。这在某些情况下可能会造成混淆

- 块是面向函数的，而不是非常面向对象的。如果你强烈执着于面向对象纯粹性的理想，这可能是一个问题。

- 块完全破坏了封装性。块对未通过参数列表或访问器方法访问的变量的访问，带来了与使用全局变量许多相同的问题。

使用 __block 变量和复制块可能会导致对象纠缠：你可以创建独立的对象（可能属于不同的类），通过堆上不可见于其他任何东西的变量进行通信。

- 与 C++ 中的运算符重载一样，块可以以导致“设计你自己的语言综合征”的方式使用，代码非常简洁，但其他人（或几个月后的你自己）很难阅读和理解。这对独立开发者可能不是问题，但如果你是编程团队的一员，这可能是一个问题。

## 总结

本章探讨了几种将功能打包以便在以后或在不同线程上执行的方法。函数指针允许你传递函数，但如果你需要传递一些随函数一起的上下文，则需要提供一个额外变量与函数指针一起使用。NSInvocation 对象将 Objective-C 消息表达式的目标、选择器和参数封装在单个对象中，该对象随后可以存储或传递以供以后执行。它们易于使用但难以构建。

块是 Apple 添加到 C、Objective-C 2.0 和 C++ 的扩展，它将一系列语句及其周围上下文中的变量封装在单个实体中。Grand Central Dispatch 是 Apple 用于管理并发的系统，它使用块作为提交要在其他线程上执行的任务的媒介。从 Mac OS X Snow Leopard (v10.6) 开始，Apple 在整个 Cocoa 框架中部署块，以替换使用 NSInvocation 对象或需要单独的目标、选择器和上下文参数的旧回调方法。

## 练习

- 1. 这更像是一个谜题，但它将测试你对函数指针（及其延伸的块指针）声明的理解。考虑以下声明：
- int (*(^myFunctionPointer)(int (*)(int))) (int);
- 用文字说明 myFunctionPointer 是什么？

- 2. 重写第 4 章“你的第一个 Objective-C 程序”中的 HelloObjectiveC 程序，以使用 NSInvocation：
- 不要将问候文本作为 NSString 传递给 Greeter，而是创建一个 Greeting 类，封装问候语和发出问候的方法。（该方法应将问候字符串作为参数并记录它。）将发出问候封装为 NSInvocation 并将其传递给 Greeter。然后 Greeter 应该通过向调用对象发送 -invoke 消息来发出问候。

- 3. 编写一个使用一些简单块的程序，并亲自验证：
  - * 块看到的普通自动值的值在执行经过块字面量时固定，并且如果稍后在代码中更改了变量的值，则保持不变。
  - * 块不能修改其作用域中普通自动变量的值。
  - * 块可以读取和设置使用 __block 类型修饰符声明的变量。

