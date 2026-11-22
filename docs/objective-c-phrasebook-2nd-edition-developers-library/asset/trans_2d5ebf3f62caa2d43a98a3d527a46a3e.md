
取而代之。

NSCalendar 类封装了一个日历，即将绝对时间与包含编号年份、月份等的分段时间段映射的一种方式。你使用此类从 NSDate 创建 NSDateComponents 对象。NSDateComponents 对象封装了相对于特定日历的日期组件。

日期组件对象不存储其相对的日历，因此没有定义的方法来比较两个日期组件对象。这是故意为之。如果你要比较日期，应该使用 NSDate 对象比较绝对时间，并仅在显示时本地化它们。这与 NSCalendarDate 有显著不同，NSCalendarDate 是 NSDate 的子类，因此定义了比较。

如果你有一个日期组件对象，可以使用 NSString 的 stringWithFormat: 构造用于显示的日期。这是个坏主意。如果你生成类似 1/2/2012 的日期，使用中间序日期格式的美国人会将其解释为 1 月 2 日，而使用小端序日期格式的世界其他地区则会将其读作 2 月 1 日。

NSDateFormatter 类为你解决了这个问题。它有一个方便的类方法 +localizedStringFromDate:dateStyle:timeStyle:，返回包含本地化日期和时间的字符串。第二个和第三个参数分别描述日期和时间组件所需的详细程度。这可以从不显示任何内容，到非常简洁的数字描述，再到完整写出月份和日期名称的长描述。

## 计算经过时间

```
NSDate *start = [NSDate date];
sleep(1);
NSTimeInterval elapsed =
0 - [start timeIntervalSinceNow];
```

From: elapsed.m

你可以通过向其中一个发送 -timeIntervalSinceDate: 消息并将另一个作为参数，来找到两个日期对象之间的差异。或者，要查找一个日期是多久以前的，可以向它发送 -timeIntervalSinceNow 消息。如果日期在过去，这将给出一个负数，因此要找出自使用 +date 或 +now 创建日期以来经过了多少时间，应该从零中减去这个值。

这不是计算经过时间的最快方法。gettimeofday() 系统调用将在一个结构中返回系统时间。这避免了创建对象和发送消息的开销，但工作量稍大，因为你需要自己处理结构。该结构在单独的字段中存储秒数和微秒数，因此减法比仅比较两个标量值要费力一些。

## 从字符串解析日期

```
NSDate *isoDate =
[NSDate dateWithString:
@"1982-06-25 16:10:00 +0000"];

NSLocale *gb = [[NSLocale alloc]
initWithLocaleIdentifier:@"en_GB"];
NSDateFormatter *formatter =
[[NSDateFormatter alloc] init];
[formatter setLocale: gb];
[formatter setDateStyle:
NSDateFormatterShortStyle];
[formatter setTimeStyle:
NSDateFormatterNoStyle];

NSDate *britishDate =
[formatter dateFromString:
@"15/06/1982"];
```

From: stringdate.m

NSDate 类有一个构造函数，允许你从 ISO 8601 格式的字符串构造日期。在解析用于交换的文件中的日期时这很有用，但在处理用户提供的数据时则不那么有用。

如果你想从本地化字符串创建日期，需要返回到 NSDateFormatter 类。该类封装了一些日期格式描述，并可以在日期和字符串对象之间执行双向转换。

创建日期格式化器时，可以将区域设置设置为显式区域，或保持为用户当前区域。然后，可以使用该区域的标准时间和日期格式之一，或使用 –setDateFormat: 方法显式指定一个。这接受一个模板字符串作为参数，但在大多数代码中不鼓励使用，因为它不考虑区域。

读取日期的最后一个选项。如果你想从某些自定义格式读取日期，可以使用 NSScanner 从字符串中读取组件，然后构造一个 NSDateComponents 对象并将其传递给 NSCalendar 来创建日期。NSScanner 在第 5 章中介绍。

## 接收定时器事件

```
- (void)periodic: (NSTimer*)theTimer
{
    NSLog(@"Timer fired");
}

- (void)start
{
    SEL sel = @selector(periodic:);
    [NSTimer scheduledTimerWithTimeInterval: 1
                                     target: sel
                                   selector: sel
                                   userInfo: nil
                                    repeats: YES];
    [[NSRunLoop currentRunLoop] run];
}
```

From: timer.m

NSTimer 类封装了一个在特定时间生成事件的事件源。这在原理上类似于 alarm() 系统调用，尽管你可以一次安排多个定时器。

你几乎总是使用本节开头示例中的方法来构造定时器。该方法会在同一操作中创建并安排一个新定时器。

当时间间隔过去时，定时器将触发。然后它会向一个对象发送消息。定义此消息的最简单方法是在创建定时器时传递一个选择器、一个目标和一个字典。选择器必须是针对接受一个参数（NSTimer 实例）的方法。你可以通过向定时器发送 –userInfo 消息来检索字典。

还有另一个构造函数，接受 NSInvocation 作为参数。这更难使用，但更强大，因为它允许使用任何带有任何参数的消息。

以这种方式创建定时器对象时，它将被自动释放，但会被运行循环对象保留。只有在使用 NSRunLoop 时才能使用定时器。运行循环对象等待来自内核的事件——例如，定时器或文件描述符上数据可用——然后响应这些事件发送消息。

如果你使用 AppKit 或 UIKit，将自动使用运行循环。NSApplication 和 UIApplication 类都在内部创建一个运行循环实例。这些类向运行循环注册以接收来自显示服务器的用户界面事件通知，然后将其传递给窗口等等。

如果你编写命令行应用程序或服务器，仍然可以使用 NSRunLoop。它是 Foundation 框架的一部分，但你必须手动创建它并告诉它运行。这非常简单，并在前面示例的 -start 方法的最后一行中完成。

## 使用属性列表

属性列表是一种存储结构化数据的方式。你可以在属性列表中存储两个标准 Foundation 集合类（数组和字典），以及大多数数据类型，如字符串、数字、日期等。

属性列表旨在抽象。它们不绑定到特定语言或特定表示。目前有三种定义的属性列表序列化。最古老的是 OpenStep 属性列表格式。这是一种非常紧凑、人类可读的格式。

不幸的是，OS X 无法写入旧式属性列表。它可以读取它们，但规范没有定义存储日期或其他一些东西的方法，因此写入它们不起作用。GNUstep 扩展了 OpenStep 属性列表格式，以允许存储较新格式支持的所有内容。
随着 OS X，Apple 引入了 XML 和二进制属性列表格式。XML 格式非常冗长，但优势在于可以被其他 XML 兼容工具解析，并可以嵌入到其他 XML 文档中。

二进制表示解析非常快且非常紧凑，但由于它是二进制的，因此不可读。

其他语言的一些库可以处理属性列表。WindowMaker 中的 WINGS 库可以读写它们，NetBSD 包含的库也可以。Apple 的 Core Foundation 框架及其开源 CFLite 库也可以从 C 代码中使用它们。

## 在属性列表中存储集合

```
6 NSArray *array = [NSArray arrayWithObjects:
7 @"array", @"containing", @"string",
8 @"objects", nil];
9 [array writeToFile: @"example.plist" atomically:
10 NO];
11 NSMutableArray *cycle = [array mutableCopy];
12 [cycle addObject: cycle];
13 [cycle writeToFile: @"failure.plist" atomically:
14 NO];
```

From: writelist.m

数组和字典类实现了 -writeToFile:atomically: 方法。这些让
