

7     // Finished with anArray
8     [anArray release];
9
10    anArray = nil;
11
12
13    ...
14    }

现在让我们仔细看看这段代码：

- 第 3 行：anArray 通过 alloc 创建（保留计数为一）。创建对象的方法是名称以“alloc”或“new”开头，或包含“copy”一词的方法。
- 第 5 行：anArray 被用于某些操作（保留计数仍为一）。
- 第 8 行：方法使用完 anArray。它向 anArray 发送一条 release 消息。anArray 的保留计数从一变为零，导致 anArray 被释放。
- 第 9 行：请记住，对象变量保存指向对象的指针。当 anArray 指向的对象被释放时，该对象的字节会返回到堆中。变量 anArray 中保存的指针不再有效；堆可以自由使用这些字节来存储另一个对象。此行将 anArray 设置为 nil，以防止意外使用无效指针并可能损坏另一个对象。

这里可以看到一些规则的雏形。可以把它看作是一个契约：如果你使用 alloc 创建了一个对象，你有责任用一个对应的 release 来匹配该 alloc。类似下面的代码一定会造成内存泄漏：

```
-(void) badlyCodedMethod
{
    NSMutableArray *anArray = [[NSMutableArray alloc] init];
    // Do stuff with anArray
    ...
    // Return without releasing anArray
    return;
}
```

变量 anArray 是一个自动变量。当方法退出时，该变量将永久消失。该变量曾指向的对象仍保留计数为一，但没有任何东西持有指向它的指针。该对象永远无法被释放；它会一直存在，什么也不做，却占用着本可用于其他用途的内存，直到程序退出。

## 接收对象

到目前为止，引用计数可能看起来只是“记得释放你所分配的内容”的一个花哨名称。当你开始在方法之间传递对象时，它的真正用途才会显现出来。

从另一个方法接收到的对象被假定在接收方法的剩余时间内保持有效。在以下示例中，NSDate 的 date 方法返回一个表示当前时间和日期的对象：

```
- (void) doSomethingWithTheCurrentDate
{
    NSDate *currentDate = [NSDate date];

    // currentDate is used, but not stored in an instance variable
    ...
}
```

方法 doSomethingWithTheCurrentDate 可以在返回之前使用 currentDate，而无需担心 currentDate 会被释放。

> **注意** 此条件仅在单线程程序中成立。在多线程程序中，另一个线程可能在接收方法返回之前释放接收到的对象。如果希望在多线程环境中返回对象的方法满足此条件，则需要特别小心。（参见本章后面的多线程部分。）

如果你想将接收到的对象存储在实例变量中，并在接收方法返回后继续使用它，则必须采取主动措施以确保该对象保持有效且不会被释放。为了说明这一点，请想象，如同在第 6 章中所做的那样，你正在为一个摇滚乐模拟游戏创建一些类。RockStar 对象需要一个 Guitar 对象：

```
@class Guitar;

@interface RockStar : NSObject
{
    Guitar* guitar;
    ...
}

-(Guitar*) guitar;
-(void) setGuitar:(Guitar*) newGuitar;

...

@end
```

当游戏控制器对象设置游戏时，它会分配一个 RockStar 实例和一个 Guitar 实例，并通过调用 RockStar 的 setGuitar: 方法将 Guitar 实例传递给 RockStar。以明显的方式编写 setGuitar: 方法会存在一个问题：

```
- (void) setGuitar:(Guitar *) newGuitar
{
    guitar = newGuitar; // WRONG
}
```

游戏控制器使用 alloc 创建了 Guitar。如果稍后控制器用 release 来平衡其 alloc，会发生什么情况？Guitar 对象的保留计数归零并被释放。RockStar 将持有一个指向无效对象的指针。为了防止这种情况发生，RockStar 应该向 guitar 发送一条 retain 消息：

[guitar retain];

retain 消息是 release 的相反操作。它会增加接收者的保留计数。当 RockStar 向 guitar 发送 retain 消息时，该消息将 guitar 中持有的对象的保留计数提升到二。这样即使最初分配该对象的代码向其发送了一条 release 消息，也能防止该对象被释放。清单 14.1 展示了 setGuitar: 方法的最终形式。

## 清单 14.1 setGuitar:

```
1 - (void) setGuitar:(Guitar*) newGuitar
2 {
3     if ( newGuitar != guitar )
4     {
5         [guitar release];
6
7         guitar = newGuitar;
8         [guitar retain];
9     }
10 }
```

setGuitar: 方法必须考虑到 guitar 已经包含一个对象的可能性（也许 RockStar 正在更换吉他，因为原来的吉他在舞台上被砸坏了）。当前保存在 guitar 中的 Guitar 实例在存储时收到了一条 retain 消息；现在在被替换时，它必须收到一条 release 消息。

在前面的代码中：

- 第 5 行：当前保存在 guitar 中的对象被释放。如果 guitar 当前为 nil，此行是空操作。
- 第 6 行：新对象被存储在 guitar 中。
- 第 7 行：新的 Guitar 实例收到一条 retain 消息。retain 消息将其接收者作为返回值返回。第 6 行和第 7 行可以合并，写为：
  `guitar = [newGuitar retain];`
- 第 3 行：如果 guitar 和 newGuitar 都指向同一个对象，并且执行了第 5 行和第 7 行，它们会依次向该对象发送一条 release 消息和一条 retain 消息。release 消息可能导致该对象被释放。随后的 retain 消息将有一个无效的接收者，程序会崩溃。第 3 行中的 if 语句防止这种情况发生。

> > **注意**
> > 前面的代码基本上就是编译器合成属性语句时生成的代码。
> > @property (nonatomic, retain) Guitar* guitar;
> > 这里将其写出来作为示例；在实际程序中，使用 @property 和 @synthesize 更为简洁。参见第 12 章，“属性。”

## 所有权

Objective-C 的引用计数通常在所有权的术语下讨论：

- 如果你创建了一个对象，你就拥有它。
- 你通过向对象发送 retain 消息来获取由其他东西创建的对象的所有权。
- 当你使用完自己拥有的对象时，必须通过向其发送 release 消息来放弃对该对象的所有权。
- 当一个对象不再有所有者（即其保留计数为零）时，该对象会被释放。

> > **注意**
> > Objective-C 的所有权不是独占所有权。一个对象可以有多个所有者。通过向对象发送 retain 消息来获取其所有权，并不会移除其他人对该对象的所有权。

对于返回对象的方法，所有权遵循命名约定：

- 如果你通过调用名称以“alloc”或“new”开头，或包含“copy”一词的方法来创建对象，你就拥有返回的对象。
- 如果你从任何其他方法接收到对象，你不拥有返回的对象。如果你想在接收它的方法的作用域之外使用该对象（通过将其存储在实例变量或全局变量中），你必须获取该对象的所有权。

## 通过复制获取所有权

你也可以通过复制对象而不是保留它来获取其所有权。

> **注意**
> 在尝试复制对象之前，必须确保该对象的类支持复制。可复制的类必须通过实现 copyWithZone: 来采纳 NSCopying 协议，或通过实现 mutableCopyWithZone: 来采纳 NSMutableCopying 协议。

严格来说，当你通过复制来获取所有权时，你获取的是新创建的副本的所有权，而不是原始对象的所有权。

获取所有权时应该使用 copy 还是 retain？这取决于你的程序和对象的设计。如果对象是可变的，那么其他保留该对象的东西可能会修改它。如果当前上下文需要的是对象当前状态的快照，你应该复制它；否则，你应该保留它。与简单地保留相比，复制在执行时间和内存方面代价更高，尤其是当涉及的对象复杂且实现了深拷贝时。

> **注意**
> 某些不可变类将 copy 实现为额外的 retain，并直接返回接收者而不是分配新对象。对于这些类，copy 和 retain 没有区别。

## dealloc

当 release 消息将对象的保留计数降至零时，该对象会被释放。但是，被释放对象在其实例变量中存储的对象会发生什么情况？当 RockStar 对象被释放时，存储在其 guitar 实例变量中的 Guitar 对象会发生什么情况？Guitar 对象在存储时收到了一条 retain 消息（参见清单 14.1）。如果 RockStar 对象只是消失，guitar 对象永远不会收到平衡的 release 消息；它会泄漏。

为了防止泄漏，在实例变量中存储其他对象的对象必须在 dealloc 方法中释放这些对象。例如，RockStar 用自己的实现覆盖了 NSObject 的 dealloc 方法：

```
- (void) dealloc
{
    [guitar release];

    // Release any other objects held in instance variables.
    ...

    [super dealloc];
}

