

## ManualResetEventSlim

ManualResetEventSlim 类提供了一种功能，使一个或多个任务可以等待一个事件。ManualResetEventSlim 对象可以处于两种状态之一：已发信号（true）和未发信号（false）。任务创建 ManualResetEventSlim 对象并指定其初始状态。其他任务可以通过调用 Wait 方法等待 ManualResetEventSlim 对象发出信号。如果 ManualResetEventSlim 对象处于未发信号状态，Wait 方法将阻塞任务。另一个任务可以通过调用 Set 方法将 ManualResetEventSlim 对象的状态更改为已发信号。此操作会释放所有正在等待 ManualResetEventSlim 对象的任务，这些任务随后可以恢复运行。Reset 方法将 ManualResetEventSlim 对象的状态重新更改为未发信号。

## SemaphoreSlim

可以使用 SemaphoreSlim 类来控制对资源池的访问。SemaphoreSlim 对象具有一个初始值（非负整数）和一个可选的最大值。通常，SemaphoreSlim 对象的初始值为资源池中的资源数量。访问资源池中资源的任务首先调用 Wait 方法。该方法尝试递减 SemaphoreSlim 对象的值。如果结果非零，则允许线程继续，并可以从资源池中获取一个资源。完成后，任务应在 SemaphoreSlim 对象上调用 Release 方法。此操作会递增 SemaphoreSlim 对象的值。

如果任务调用 Wait 方法，且递减 SemaphoreSlim 对象的值会导致负值，则任务将等待，直到另一个任务调用 Release。

SemaphoreSlim 类还提供 CurrentCount 属性，您可以使用该属性来确定 Wait 操作是否可能立即成功，或者是否会导致阻塞。

## CountdownEvent

可以将 CountdownEvent 类视为信号量的逆运算与手动重置事件的结合体。当任务创建 CountdownEvent 对象时，它会指定一个初始值（非负整数）。一个或多个任务可以调用 CountdownEvent 对象的 Wait 方法，如果其值非零，则任务会被阻塞。Wait 方法不会递减 CountdownEvent 对象的值；相反，其他任务可以调用 Signal 方法来降低该值。当 CountdownEvent 对象的值达到 0 时，所有被阻塞的任务都会收到信号并可以恢复运行。

任务可以使用 Reset 方法将 CountdownEvent 对象的值重新设置为构造函数中指定的值，并且任务可以通过调用 AddCount 方法来增加该值。您可以通过检查 CurrentCount 属性来确定对 Wait 的调用是否可能会阻塞。

## ReaderWriterLockSlim

ReaderWriterLockSlim 类是一种高级同步原语，支持单个写入器和多个读取器。其理念是修改（写入）资源需要独占访问权限，但读取资源不需要。多个读取器可以同时访问同一资源，但不能与写入器同时访问。

想要读取资源的任务会调用 ReaderWriterLockSlim 对象的 EnterReadLock 方法。此操作会对该对象获取读取锁。当任务完成对资源的使用后，它会调用 ExitReadLock 方法，该方法会释放读取锁。多个任务可以同时读取同一资源，并且每个任务都会获取其自己的读取锁。

当任务修改资源时，它可以调用同一 ReaderWriterLockSlim 对象的 EnterWriteLock 方法来获取写入锁。如果当前有一个或多个任务持有该对象的读取锁，则 EnterWriteLock 方法会阻塞，直到所有读取锁都被释放。任务获得写入锁后，可以修改资源并调用 ExitWriteLock 方法来释放锁。

ReaderWriterLockSlim 对象只有一个写入锁。如果另一个任务尝试获取写入锁，它会被阻塞，直到第一个任务释放该写入锁。为确保写入任务不会无限期阻塞，一旦任务请求写入锁，其他任务随后对 EnterReadLock 的所有调用都会被阻塞，直到写入锁被获取并释放。

## Barrier

使用 Barrier 类，您可以暂时停止应用程序中一组任务在特定点的执行，并且只有在所有任务都到达该点后才能继续。它对于需要同步执行一系列并发操作的任务很有用。

当任务创建 Barrier 对象时，它会指定将被同步的任务集合中的任务数量。您可以将此值视为 Barrier 类内部维护的任务计数器。稍后可以通过调用 AddParticipant 或 RemoveParticipant 方法来修改此值。当任务到达同步点时，它会调用 Barrier 对象的 SignalAndWait 方法，该方法会递减 Barrier 对象内部的线程计数器。如果此计数器大于 0，则任务会被阻塞。只有当计数器达到 0 时，所有正在等待 Barrier 对象的任务才会被释放，并且只有在那之后它们才能继续运行。

Barrier 类提供 ParticipantCount 属性，该属性指定其同步的任务数量，以及 ParticipantsRemaining 属性，该属性指示在屏障释放且被阻塞的任务可以继续运行之前，需要有多少个任务调用 SignalAndWait。

您还可以在 Barrier 构造函数中指定一个委托。该委托可以引用一个方法，当所有任务都到达屏障时，该方法将运行。屏障对象作为参数传递给此方法。在该方法完成之前，屏障不会释放，任务也不会被释放。

## 取消同步

ManualResetEventSlim、SemaphoreSlim、CountdownEvent 和 Barrier 类都支持取消，遵循第 23 章中描述的取消模型。这些类中的每个等待操作都可以接受一个可选的 CancellationToken 参数，该参数从 CancellationTokenSource 对象获取。如果您调用 CancellationTokenSource 对象的 Cancel 方法，则每个引用从此源生成的 CancellationToken 的等待操作都会中止并抛出 OperationCanceledException 异常（可能会包装在 AggregateException 异常中，具体取决于等待操作的上下文）。

以下代码展示了如何调用 SemaphoreSlim 对象的 Wait 方法并指定取消令牌。如果等待操作被取消，则会运行 OperationCanceledException catch 处理程序。

```
CancellationTokenSource = new CancellationTokenSource();
CancellationToken = cancellationTokenSource.Token;
...
// Semaphore that protects a pool of 3 resources.
SemaphoreSlim semaphoreSlim = new SemaphoreSlim(3);
...
// Wait on the semaphore, and catch the OperationCanceledException if
// another thread calls Cancel on cancellationTokenSource
try
{
    semaphoreSlim.Wait(cancellationToken);
}
catch (OperationCanceledException e)
{
    ...
}
```

## 并发集合类

许多多线程应用程序的常见需求是在集合中存储和检索数据。.NET 提供的标准集合类默认不是线程安全的，尽管您可以使用前面描述的同步原语来封装向集合中添加、查询和删除元素的代码。但是，此过程可能容易出错且扩展性不佳，因此 .NET 类库在 System.Collections.Concurrent 命名空间中包含了一小组专为任务设计的线程安全集合类和接口。以下列表简要总结了此命名空间中的关键类型：

- **ConcurrentBag<T>** 这是一个用于保存无序项集合的通用类。它包括用于插入（Add）、移除（TryTake）和检查（TryPeek）集合中项的方法。这些方法是线程安全的。该集合也是可枚举的，因此您可以使用 foreach 语句遍历其内容。

- **ConcurrentDictionary<TKey, TValue>** 此类实现了第 18 章“使用集合”中描述的泛型 Dictionary<TKey, TValue> 集合类的线程安全版本。它提供了 TryAdd、ContainsKey、TryGetValue、TryRemove 和 TryUpdate 方法，您可以使用这些方法在字典中添加、查询、移除和修改项。

- **ConcurrentQueue<T>** 此类提供了第 18 章中描述的泛型 Queue<T> 类的线程安全版本。它包括 Enqueue、TryDequeue 和 TryPeek 方法，您可以使用这些方法在队列中添加、移除和查询项。

- **ConcurrentStack<T>** 这是第 18 章中也描述过的泛型 Stack<T> 类的线程安全实现。它提供了 Push、TryPop 和 TryPeek 等方法，您可以使用这些方法在堆栈上推入、弹出和查询项。

