
你从 malloc 区域获得的内存；如果你 malloc 了一块内存，在使用完毕后必须记得释放它。

你可以使用 Foundation 函数 NSAllocateCollectable 分配由垃圾收集器管理的字节块：

```
void *__strong NSAllocateCollectable (
NSUInteger size,
NSUInteger options
);
```

size 是你请求的字节数。options 有两个允许的值：

- 如果 options 等于零，收集器管理 NSAllocateCollectable 返回的内存块，但收集器不会扫描该内存。这意味着收集器不会查找内存块内的对象。该块本身由收集器管理，但块的内容对收集器不可见。

- 如果 options 等于定义的常量 NSScannedOption，返回的内存块由收集器管理，并且收集器还会扫描块的内容以查找对象。

收集器将类型为非对象 C 类型指针的变量视为弱引用。为了防止 NSAllocateCollectable 返回的内存块被立即回收（因为没有对它的强引用），你必须将内存块的指针存储在使用 __strong 关键字声明的变量中：

```
char *__strong mybytes =
(void *__strong) NSAllocateCollectable( numBytesRequested, 0 );
```

__strong 关键字与 __weak 相反；收集器将声明为 __strong 的变量视为强引用。

> 注意
> 无需为持有 Objective-C 对象指针的变量使用 __strong。收集器会隐式地将对象引用视为强引用。

## Core Foundation 对象与垃圾回收

Core Foundation 对象可以从自动区（垃圾回收）或 malloc 区（非垃圾回收）分配。你通过用于创建对象的 CFxxxCreate 例程的 allocator 参数值来指定对象使用哪个区。如果你指定 NULL、kCFAllocatorDefault 或 kCFAllocatorSystemDefault，对象来自自动区。如果你指定 kCFAllocatorMallocZone 或 kCFAllocatorMalloc，对象来自 malloc 区。

从 malloc 区分配的 Core Foundation 对象的行为与引用计数下的行为相同。它们从创建例程返回时引用计数为一。当引用计数降至零时，它们会立即被释放。

> 注意
> 与 Objective-C 的 retain 和 release 方法不同，Core Foundation 函数 CFRetain 和 CFRelease 在垃圾回收环境中仍能正常工作。

从自动区分配的 Core Foundation 对象的行为有细微差别。尽管它由收集器管理，但对象仍以引用计数一被创建。引用计数大于零的对象表现得像根对象。收集器不会回收它。当对象的引用计数降至零时，它不会立即被释放；它仅变得有资格被回收。如果没有对该对象的强引用，它将在收集器下次运行时被回收。

如果你希望收集器从一开始就管理 Core Foundation 对象，可以使用函数 CFMakeCollectable：

```
__strong CFMutableArrayRef myArray = CFMakeCollectable( CFArrayCreateMutable( kCFAllocatorDefault, ... ));
```

CFMakeCollectable 类似于 CFRelease，但在递减引用计数之前会检查对象是否在自动区分配，并且它还会返回对原始对象的引用。__strong 关键字是必需的，因为像 CFMutableArrayRef 这样的 Core Foundation 类型是普通 C 指针的 typedef。除非你使用 __strong 进行说明，否则收集器将持有 Core Foundation 类型的变量视为弱引用。

## 路上的一些坎坷

将垃圾回收器添加到像 C 和 Objective-C 这样具有暴露指针的语言中是一项非常困难的任务。Apple 已经做得很出色，但仍有一些粗糙之处和边缘情况可能会给你带来麻烦。

## AppKit 中的不透明指针问题

AppKit 中的几个方法将一个类型为 void* 的不透明指针作为其参数之一。典型示例是用于开始显示 sheet 的方法。这些方法有用于“didEnd”选择器的参数，该选择器在 sheet 被关闭时调用，还有用于上下文对象的参数，该对象类型为 void*，并作为参数传递给 didEnd 选择器。上下文对象通常是一个 NSDictionary，用于将信息从创建 sheet 的对象传递到处理用户输入的方法。

> **注意**
> Sheet 是从窗口框架顶部下拉的小型临时面板。它们用于文件选择等任务。

以下代码显示了一个简单示例：

```
@implementation SheetController
- (IBAction)showTheSheet:(id)sender
{
    NSDictionary *contextInfo = ... // Info to pass to callback
    [NSApp beginSheet:sheetWindow
       modalForWindow: window
       modalDelegate: sheetControllerDelegate
       didEndSelector:
       @selector(sheetDidEnd:returnCode:contextInfo:)
       contextInfo:(void *) contextInfo];
}
@end

@implementation SheetControllerDelegate
- (void)sheetDidEnd:(NSWindow *)sheet
    returnCode:(int)returnCode
    contextInfo:(void *)contextObject
{
    // Do something with contextObject
    ...
}
@end
```

当用户选择与 sheet 对应的菜单项时，会调用 showTheSheet: 方法。showTheSheet: 调用 NSApplication 方法 beginSheet:modalForWindow:modalDelegate:didEndSelector:contextInfo:，该方法显示 sheet 并返回。

当用户关闭 sheet 时，会使用原始上下文对象的指针作为 contextInfo 参数的值来调用 openPanelDidEnd:returnCode:contextInfo:。图 15.5 显示了此序列的时序。

问题是 AppKit 将上下文对象存储为 void*。收集器将 void* 视为弱引用。如果收集器线程在 showTheSheet: 返回和 openPanelDidEnd:returnCode:contextInfo: 被调用之间运行，上下文对象可能会被标记为垃圾并被回收。这会导致 openPanelDidEnd:returnCode:contextInfo: 以无效对象作为参数，并且很可能引起崩溃。

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_335_0.png)

### 图 15.5 显示和关闭 sheet

> > **注意**
> > 崩溃不一定每次都会发生。从用户的角度来看，前面代码的行为是随机的。它可能会崩溃，也可能不会崩溃，这取决于收集器线程恰好何时运行。

解决方案略显令人惊讶。引用计数对于 Objective-C 对象仍然有效。`retain` 和 `release` 在垃圾回收下不执行任何操作，但 Core Foundation 函数 `CFRetain` 和 `CFRelease` 既适用于 Objective-C 对象，也适用于 Core Foundation 对象。例如：

```
CFRetain(contextObject);
```

将 contextObject 的引用计数设置为一，并防止收集器在你使用完 contextObject 之前回收它。然后你需要通过调用 CFRelease 来平衡对 CFRetain 的调用，如下所示：

```
@implementation SheetController

-(IBAction)showTheSheet:(id)action
{
    NSDictionary* contextObject = ... // Info to pass to callback
    CFRetain(contextObject);

    [NSApp beginSheet:sheetWindow
        modalForWindow: window
        modalDelegate: sheetControllerDelegate
        didEndSelector:
@selector(sheetDidEnd:returnCode:contextInfo:));
contextInfo:(void *) contextObject];
}
@end

@implementation SheetControllerDelegate
- (void)sheetDidEnd:(NSWindow *)sheet
returnCode:(int)returnCode
{
    // Do something with the objects in contextObject
    ...
    // Finished with contextObject
    CFRelease(contextObject );
}
@end
```

## 内部指针

像 NSData、NSMutableData 和 NSBitmapImageRep（一个持有位图图像的 AppKit 对象）这样的对象具有返回内部指针的方法。这些是访问对象所持有数据的普通 C 指针。以下代码返回指向 NSMutableData 对象所包装字节的指针：

```
NSMutableData *mutableData = ...
char *bytes = [mutableData mutableBytes];
```

使用内部指针可能导致垃圾回收与编译器执行的优化交互不良的情况。考虑以下代码：

```
NSMutableData *mutableData = ...
char *mutableBytes = [mutableData mutableBytes];
NSUInteger length = [mutableData length];
while ( length )
{
    // Do something with mutableBytes.
    length--;
}
...
```

如果你使用诸如 gcc 之类的优化编译器编译前面的代码，然后执行它，它最终会崩溃或损坏你的数据。乍一看，这令人困惑。mutableBytes 是从 mutableData 获得的有效指针。mutableData 保存在栈变量中，因此它应该是根对象且不会被回收。然而，优化编译器会执行以下操作：它注意到在该行之后不再引用 mutableData：
