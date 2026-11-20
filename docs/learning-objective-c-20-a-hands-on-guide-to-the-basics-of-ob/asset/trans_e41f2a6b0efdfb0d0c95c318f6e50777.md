

![](img/1c473c34992e5b9d1843b4f55f4a9a5d_309_0.png)

图 14.1 释放对象

完整的释放序列如图 14.1 所示。

- 1. `release` 在 `NSObject` 中实现。如果 `release` 消息导致保留计数为零，`release` 会调用 `dealloc`。
- 2. 因为 `RockStar` 重写了 `dealloc`，所以执行的是 `RockStar` 对 `dealloc` 的实现。
- 3. `RockStar` 向 `guitar` 发送一条 `release` 消息，以平衡 `guitar` 在被存储时收到的 `retain` 消息。如果没有其他对象拥有 `guitar` 中持有的对象的所有权，该对象也会被释放。`RockStar` 还会向其实例变量中持有的任何其他对象发送 `release` 消息。
- 4. `RockStar` 的 `dealloc` 方法使用 `super` 来调用 `NSObject` 对 `dealloc` 的实现。
- 5. `NSObject` 对 `dealloc` 的实现会调用系统库函数 `free`，该函数负责将 `RockStar` 的字节返回到堆中。

`[super dealloc]` 行非常重要。如果忘记它，`NSObject` 对 `dealloc` 的实现将不会执行，对象的字节会泄漏。同样重要的是，它必须是 `dealloc` 方法中的最后一行。当 `[super dealloc]` 返回时，对象已被释放且不再有效。

> **注意**
> 不应直接调用 `dealloc`。当对象的保留计数变为零时，系统会自动为你调用它。

## 返回对象

有一种情况，引用计数的工作可能不如你期望的那样顺畅。假设 `Guitar` 类有一个类方法，用于返回 `Guitar` 的实例：

```
@interface Guitar : NSObject
{
    // Instance variables
}

+ (Guitar*) guitar;

// Other methods
@end
```

这种方法称为 *便利构造方法*。便利构造方法在 Cocoa 框架中非常常见。你的第一反应可能会像下面这样编写 `guitar` 方法：

```
+ (Guitar*) guitar
{
    Guitar *newGuitar = [[Guitar alloc] init];
    return newGuitar;
}
```

前面的代码创建并返回一个已正确初始化的 `Guitar` 实例，但存在内存管理问题：它使用 `alloc` 创建了一个 `Guitar` 对象，却从未用 `release` 来平衡 `alloc`。就目前而言，`guitar` 方法会泄漏新分配的对象。

> **注意**
>
> 你可能会认为，调用 `guitar` 方法并接受返回对象的代码应该负责释放该对象。但这不符合规则。`guitar` 不以 "alloc" 或 "new" 开头，也不包含 "copy"，因此调用者不拥有返回的对象。如果调用代码通过向对象发送 `retain` 消息来获取返回对象的所有权，那么它最终必须用 `release` 来平衡该 `retain`。但那个 `release` 并不能平衡 `guitar` 方法中的 `alloc`。

快速尝试修复行不通：

```
+ (Guitar*) guitar
{
    Guitar *newGuitar = [[Guitar alloc] init];
    [newGuitar release]; // WRONG!
    return newGuitar;
}
```

前面的代码用 `release` 平衡了 `alloc`，但却造成了更大的问题。`release` 将 newGuitar 的保留计数降至零，导致其立即被释放。返回的是一个指向现已不存在对象的指针。当引用这个悬空指针时，会导致崩溃。

修复此问题需要使用 Objective-C 的 autorelease 机制，该机制将在下一节中介绍。

## Autorelease

便利构造方法或类似方法面临的问题是：它创建了一个对象，但无法跟踪该对象，也无法在适当的时候通过发送 `release` 消息来平衡对象的创建。

Objective-C 通过 autorelease 机制解决了这个问题。Autorelease 是将对象交给一个可信的第三方（即一个称为 autorelease pool 的对象），以便在将来某个时间释放它。Autorelease 这个名称有点不准确；它实际上应该叫做 delayedrelease。

### Autorelease Pools

Autorelease 使用 Foundation 类 NSAutoreleasePool 实现。要使用 autorelease，你需要创建一个 NSAutoreleasePool 的实例：

```
NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
```

前面的代码行分配了 pool，并告知运行时 pool 是当前的 autorelease pool。当你向对象发送 autorelease 消息时，该对象会被放入当前的 autorelease pool：

```
[anObject autorelease]; // Places anObject in the current pool
```

autorelease 方法将接收者作为其返回值。这允许将 autorelease 消息与其他消息嵌套，或用作 return 语句的参数：

```
SomeClass *autoreleasedObject =
[[[SomeClass] alloc] init] autorelease];
```

在前面的代码中，由 [[SomeClass alloc] init] 创建的对象会收到一条 autorelease 消息。autorelease 消息的返回值是原始对象，随后该对象被存储在变量 autoreleasedObject 中。

向对象发送 autorelease 消息只是一种注册形式。它将对象添加到 pool 的对象列表中，但不会向对象发送任何消息。在 pool 的 autorelease 消息执行后，接收者仍然完全有效且可用。

向 autorelease pool 发送 release 消息会释放 pool，并向 pool 中的每个对象发送一条 release 消息：

```
[pool release];
```

## 管理 Autorelease Pools

关于 autorelease 的几个要点：

- 向你拥有的对象发送 `autorelease` 消息，履行了你最终放弃该对象所有权的契约。`autorelease` 就是一种 `release`；只不过它发生在将来。
- 可以向对象发送多条 autorelease 消息。当 autorelease pool 被释放时，这样的对象会收到多条 `release` 消息；每次被 autorelease 对应一条。
- 释放 autorelease pool 不一定意味着 pool 中的所有对象都会被释放。pool 中的每个对象都会收到一条 `release` 消息。如果该 `release` 消息导致对象的保留计数降至零，则该对象会被释放。

运行时维护着一个 autorelease pool 栈。创建 pool 会将其压入栈中；释放 pool 会将其从栈中弹出。收到 autorelease 消息的对象会被放入栈顶的 pool 中。

> **注意**
> 不能对 autorelease pool 执行 retain 操作。你只能创建和释放 autorelease pool。向 autorelease pool 发送 `retain` 消息会引发异常。

在栈中没有 pool 的情况下对对象调用 `autorelease` 是一个错误。运行时会向你报错，因为没有 autorelease pool 会导致内存泄漏，但程序会继续执行。类似下面的消息会写入控制台日志（如果是命令行应用程序，还会写入终端窗口）：

```
__NSAutoreleaseNoPool(): Object 0x100001050 of class Guitar
autoreleased with no pool in place - just leaking
```

如果你正在编写 GUI 程序，AppKit 或 UIKit 会为你创建 autorelease pool。GUI 程序有一个 _事件循环_。事件循环等待某些用户交互（例如鼠标单击或按键），将交互信息封装为事件对象，并将事件对象分发给程序的其他部分。然后循环返回顶部，等待下一次交互。AppKit（或 iPhone 上的 UIKit）在每次事件循环开始时创建一个 autorelease pool（将 pool 压入栈中），并在每次循环结束时释放 pool（将 pool 从栈中弹出，并向 pool 中的所有对象发送 release 消息）。图 14.2 展示了在一次事件循环中创建并随后被 autorelease 的对象的生命周期。如果在事件循环结束前有另一个对象对其执行 retain 操作，该对象的生命周期可以延长。

