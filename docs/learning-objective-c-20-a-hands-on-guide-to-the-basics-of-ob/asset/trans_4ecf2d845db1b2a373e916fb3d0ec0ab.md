

> 拼写要小心。如果你输入错误，不小心将 dealloc 方法命名为 dealloc 或其他拼写错误，那么会被调用的是超类的 dealloc。你的 dealloc 实现中应该释放的任何对象都会泄漏。编译器不会对此发出警告。它认为 dealloc 只是你为子类声明的另一个方法。

编写 dealloc 方法时，[super dealloc] 消息应当是方法的最后一行。[super dealloc] 返回后，对象已被销毁；任何对 self 的引用都无效。

例如，考虑向 NamedAccumulator 类的 dealloc 方法添加一条最终日志语句（请参阅清单 6.4）。

如果你这样编写 dealloc 方法：

```
- (void) dealloc
{
    // WRONG
    // super dealloc];
    NSLog(@"The final total of %@ is %d", [self name], [self total ]);
    [name release];
}
```

执行 dealloc 方法时程序会崩溃：

```
*** -[NamedAccumulator name]:
 message sent to deallocated instance 0x10010d6b0
```

编写此方法的正确方式如下：

```
- (void) dealloc
{
    // Correct
    NSLog(@"The final total of %@ is %d", [self name], [self total ]);
    [name release];

    [super dealloc];
}
```

在前面的代码中，还要注意 [self name] 消息在 [name release] 消息之前。释放实例变量可能会导致它被 dealloc。

## 复制对象

复制对象比乍一看要困难得多，这要归咎于一种可称为“欺骗性广告”的东西。NSObject 实现了一个名为 copy 的方法。看到这一点，你可能会想直接使用继承的 copy 方法来复制你的某个对象：

```
SomeClass *anObject = [[SomeClass alloc] init];
SomeClass *anObjectCopy = [anObject copy];
```

这可以在没有警告的情况下编译，但除非 SomeClass 已妥善编写，否则会导致立即崩溃。

NSObject 的 copy 实现会以 nil 参数调用一个名为 copyWithZone: 的方法。问题是 NSObject 并未实现 copyWithZone:。NSObject 无法实现 copyWithZone:，因为它无从得知某个特定子类应实现哪种类型的复制，或者该子类是否应当允许复制。

> copyWithZone: 允许你在获取副本字节时指定使用哪个 malloc 区。copy 与 copyWithZone: 的关系与 alloc 与 allocWithZone: 的关系相同。Apple 现在不鼓励使用除默认区（即使用 nil 参数调用 copyWithZone: 时使用的区）之外的任何区。

允许复制的类会采纳 NSCopying 协议。协议在第 13 章“协议”中介绍，但目前只需知道，这意味着该类必须实现 copyWithZone:。在尝试复制 Cocoa 框架对象时，请确保该对象的类确实采纳了 NSCopying（这一点在该类的文档中有说明）。有许多框架类无法被复制。

如果你想复制自己定义的类的对象，必须自己实现 copyWithZone:。在继续之前，你需要就你的类应提供哪种类型的复制做出一些决定。接下来的两个部分将探讨在为你的类设计 copyWithZone: 时应考虑的一些事项。

## 浅复制与深复制

如果你要复制的对象中的某些实例变量持有指针（指向其他对象或 malloc 分配的内存），你必须决定是否使用原始对象中持有的相同指针来填充新创建副本中的对应实例变量。如果你将原始指针提供给新副本，则是在进行浅复制。另一种做法是依次复制任何子对象，并将子对象的副本提供给你的新对象。这种复制类型称为深复制。

你应该选择哪种？这个问题无法抽象地回答。在设计类时，你必须根据程序的要求自行决定。以下是相关问题：

- 浅复制会使副本和原始对象相互关联。如果你通过修改共享子对象的状态来更改其中一个对象，那么更改会同时体现在原始对象和副本中。
- 深复制会创建两个完全独立的对象（前提是任何被复制的子对象本身也实现了深复制），但深复制的开销（无论是执行时间还是内存）远大于浅复制。
- 复制不必非要全是深复制或全是浅复制。你可以实现对某些实例变量进行深复制、对其他实例变量进行浅复制。
- 如果类的所有实例变量都是原始 C 类型，那么深复制和浅复制之间没有区别。

大多数实现复制的 Cocoa 框架类都实现了浅复制。

## 可变复制与不可变复制

如在第 9 章中你将看到，某些 Cocoa 框架类会创建不可变实例。不可变对象的实例变量在对象创建后无法更改。例如，NSNumber 和 NSColor 的实例是不可变的。如果你想要一个值不同的 NSNumber 或颜色分量不同的 NSColor，必须创建新对象。这是如何强制实现的？这些类根本不提供任何用于修改其内部状态的方法。

其他框架类（例如 NSString 和集合类（NSArray、NSDictionary 和 NSSet））会创建不可变实例，但拥有可以创建可变实例的子类。对于这类类，NSObject 提供了 mutableCopy 方法。

> 注意 与 copy 类似，NSObject 的 mutableCopy 方法只是以 nil 参数调用 mutableCopyWithZone:。你可能已经猜到，NSObject 并未实现 mutableCopyWithZone:。实现 mutableCopyWithZone: 的工作留给任何提供可变子类的不可变类。实现 mutableCopyWithZone: 的类被认为采纳了 NSMutableCopying 协议。

例如，NSArray 允许复制和可变复制。要获取一个 NSArray 的可变副本（该副本与原始数组内容相同，但允许你向数组添加或删除对象），可以这样编写：

```
NSArray *anArray = ...
NSMutableArray *aMutableCopyOfAnArray = [anArray mutableCopy];
```

当然，你应该查看文档，确保你要复制的对象的类支持可变复制，然后再尝试进行可变复制。

> 注意 Foundation 文档位于：http://developer.apple.com/mac/library/documentation/Cocoa/Reference/Foundation/ObjC_classic/，AppKit 文档位于：http://developer.apple.com/mac/library/documentation/Cocoa/Reference/ApplicationKit/ObjC_classic/。

## 在你自己的类中实现复制

如果你的类的实例应该是不可变的，可以通过向你要复制的对象发送额外的 retain 消息来实现 copyWithZone:：

```
- (id) copyWithZone:(NSZone*) zone
{
    return [self retain]; // self is an instance an immutable class
}
```

由于不可变对象无法被修改，原始对象和副本之间永远不会有任何区别。只要像本示例中那样添加一个 retain，你就可以将原始对象用作副本，这样在你准备释放它之前，对象就不会消失。

在更典型的情况下，即你要复制的对象是可变的，你必须为新对象分配存储空间，然后使用从原始对象派生的值来初始化新对象。

实现 copyWithZone: 的常见建议是调用超类的 copyWithZone: 实现来创建新副本并填充超类中定义的任何实例变量。然后，子类实现的 copyWithZone: 的其余部分会填充子类中定义的任何实例变量并返回副本。

不幸的是，如果你的类是 NSObject 或任何其他未实现 copyWithZone: 的类的直接子类，则无法这样做。在这种情况下，你必须自己分配并初始化副本。以 TeeShirt 类为例，copyWithZone: 方法的初步尝试可能如清单 6.5 所示。

### 清单 6.5 TeeShirt copyWithZone:（版本 1）

```
- (id) copyWithZone:(NSZone*) zone
{
    id copiedTeeShirt =
        [TeeShirt allocWithZone: zone]; // Bug in waiting!
        initWithShirtSize: [self shirtSize] color: [self color]];
    return copiedTeeShirt;
}
```

这可以用于复制 TeeShirt 实例，但如果你将来决定对 TeeShirt 进行子类化，这将是一个潜在的 bug。要了解原因，请定义一个 SloganTeeShirt 类，它通过添加一个要打印在衬衫正面的字符串来扩展 TeeShirt，如以下代码所示：

```
#import "TeeShirt.h"
@interface SloganTeeShirt : TeeShirt
{
    NSString* slogan;
}
```

