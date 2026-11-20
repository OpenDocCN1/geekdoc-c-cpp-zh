

## NSZombie

追踪过度释放问题的一种方法是使用 Foundation 的 `NSZombie` 功能。启用 `NSZombie` 后，被释放的对象不会被返回到堆中。相反，它们会被转换为 `NSZombie` 对象。`NSZombie` 对象会记录发送给它们的任何消息。你还可以在 `[NSZombie release]` 和 `[NSZombie autorelease]` 上设置调试器断点。这样你就可以看到多余的释放来自哪里。

要启用 `NSZombie`，请将环境变量 `NSZombieEnabled` 设置为 `YES`。最简单的方法是使用 Xcode。在项目窗口的左侧窗格中，双击可执行文件的名称（提示：它位于 `Executables` 下）。当可执行文件的窗口出现时，选择 `Arguments` 窗格。使用 `Variables to be set in the environment` 部分下的加号 (+) 按钮添加新的环境变量。将新变量的名称设置为 `NSZombieEnabled`，并将其值设置为 `YES`，如图 14.3 所示。

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_318_0.png)

图 14.3 在 Xcode 中启用 NSZombie

> **注意**
> 在发布程序或将其投入生产之前，不要忘记删除 NSZombieEnabled 变量。

## Retain Cycles

引用计数还有一个潜在问题。如果你创建了两个或多个相互保留的对象，就会发生这种情况。假设摇滚乐游戏有一个 Band 对象。RockStar 有一个名为 band 的实例变量，它保留 RockStar 的 Band，如清单 14.3 所示。

Listing 14.3 RockStar.h

```
@interface RockStar : NSObject
{
 Band *band;
 ...
}
@property (nonatomic, retain) Band* band;
 ...
@end
```

RockStar 在其 dealloc 方法中释放 band 持有的对象，如清单 14.4 所示。

Listing 14.4 RockStar.m

```
@implementation RockStar
@synthesize band;
...
- (void) dealloc
{
 [band release];
 ...
 [super dealloc];
}
@end
```

同样，Band 对象有一个名为 leadSinger 的 RockStar 变量，如清单 14.5 所示。

Listing 14.5 Band.h

```
@class RockStar;

@interface Band : NSObject
{
    RockStar *leadSinger;
    ...
}

@property (nonatomic, retain) RockStar *leadSinger;

...

@end
```

Band 也遵循规则。它在其 dealloc 方法中释放 leadSinger 持有的对象，如清单 14.6 所示。

Listing 14.6 Band.m

```
@implementation Band
@synthesize leadSinger;
...

- (void) dealloc
{
    [leadSinger release];
    ...
    [super dealloc];
}
@end
```

RockStar 和 Band 都遵循内存管理规则，但仍存在问题。一旦 RockStar 对象和 Band 对象相互连接，两者都无法被释放。即使没有其他对象拥有它们中的任何一个，情况也是如此。RockStar 的保留计数无法降至零，因为 Band 拥有它。Band 永远不会释放 RockStar，因为 RockStar 对 Band 的所有权阻止了 Band 的 dealloc 被调用。当游戏控制器尝试释放这两个对象时，两个对象的内存都会泄漏。

这种不幸的状态被称为 *保留循环*。这是保留循环的最简单示例。你可以创建更复杂的保留循环：对象 A 保留对象 B，对象 B 保留对象 C，对象 C 保留……对象 C 保留对象 A。

解决此问题的唯一方法是修改代码，使导致保留循环的对象中至少有一个不再保留另一个。例如，将 `RockStar` 接口部分中的属性语句更改为以下内容：

```
@property (nonatomic, assign) Band * band;
```

由于 `band` 对象不再被保留，你还必须从 `RockStar` 的 `dealloc` 方法中删除 `[band release]` 语句。这些更改打破了循环；对象现在可以被释放了。

持有对另一个对象的引用但不保留它的对象，被认为是对该对象做了 *弱引用*。正常情况（即对象保留其一个实例变量中持有的对象）称为 *强引用*。使用弱引用编写对象需要小心。当 `Band` 对象被释放时，它会放弃对其 `leadSinger` 实例变量中持有的 `RockStar` 对象的所有权。如果 `RockStar` 对象在 `Band` 对象被释放后仍有可能继续存在（例如，其他对象也拥有 `RockStar`），则应修改 `Band` 的 `dealloc` 方法，将 `RockStar` 的 `band` 变量设置为 `nil`，如下所示：

```
- (void) dealloc
{
    [leadSinger setBand: nil];
    [leadSinger release];
    ...
    [super dealloc];
}
```

将 `RockStar` 的 `band` 变量设置为 `nil` 可防止 `RockStar` 无意中使用指向已释放对象的指针。

Objective-C 没有自动检测保留循环的方法。防止保留循环的唯一方法是仔细编码。利用你对类结构的了解，避免创建保留循环。在大多数情况下，一对对象中的一个可以被视为主要对象或父对象，另一个可以被视为次要对象或子对象。主要对象（前面示例中的 `Band`）可以保留次要对象（前面示例中的 `RockStar`），但次要对象不应保留主要对象。当主要对象被释放时，它应该释放次要对象，并将次要对象指回主要对象的弱引用设置为 `nil`。

许多 Cocoa 类都接受代理对象，惯例是对象不保留其代理。

## The Final Goodbye: When Programs Terminate

程序终止时，程序使用的所有系统资源都会被操作系统回收。你使用或分配的任何内存所依托的虚拟内存页面都会返回到操作系统的空闲列表中。忘记释放内存块的不良影响不会持续到程序执行之后。因此，程序终止时仍然存活的任何对象的 `dealloc` 方法可能永远不会被调用。一切都在消失——没有必要逐个展开对象图并释放每个对象。但这里有一个陷阱：如果你习惯在 `dealloc` 方法中执行其他类型的清理工作，这些清理代码可能永远不会被调用。

例如，假设你有代码，应该在程序终止时将某些状态信息写入磁盘文件。如果你将该代码放入某个对象的 `dealloc` 方法中，你可能会不愉快地发现。该代码永远不会被执行。

Mac OS X 上的 AppKit 和 iPhone 上的 UIKit 提供了一种处理这种情况的机制。它们都提供一个对象（分别是 `NSApplication` 和 `UIApplication`）来表示应用程序。在这两种情况下，应用程序对象允许你注册一个自定义对象（由你定义和创建）作为应用程序对象的代理。当应用程序即将终止时，应用程序对象向代理发送 `applicationWillTerminate:` 消息。你的代理对象通过提供包含任何必要清理代码的 `applicationWillTerminate:` 实现来执行清理工作。

如果你正在编写非 GUI Foundation 程序，只需将任何清理代码放在 main 例程的 `return` 语句之前即可。

有些程序员不为贯穿程序整个执行时间段的对象提供 `dealloc` 方法。这些对象例如 GUI 应用程序中的检查器面板。省略 `dealloc` 方法是一种不良做法。如果你养成习惯，每当对象持有其他对象时都提供 `dealloc` 方法，那么在需要时就不太可能忘记它。而且，如果你在另一个程序的不同上下文中重复使用你的某个“永久”对象的代码，而该对象在该程序中不会持续整个执行生命周期，那么适当的 `dealloc` 已经到位。

## 总结

- 对象的保留计数跟踪使用该对象的其他对象的数量。保留计数通常表示为对象拥有的所有者数量。
- 对象创建时保留计数为一。

