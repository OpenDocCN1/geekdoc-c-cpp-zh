

```csharp
Task t4 = Task.Factory.StartNew(() =>
{
    // This task will be blocked until one of the previous three calls Release
    semaphore.Wait();
    // Access a resource
    semaphore.Release();
});
```

```csharp
Task.WaitAll(t1, t2, t3, t4);
```

## CountdownEvent 类

您可以将 CountdownEvent 类视为信号量的逆向与手动重置事件的结合。当线程创建 CountdownEvent 对象时，它会指定一个初始值（非负整数）。一个或多个线程可以调用 CountdownEvent 对象的 Wait 方法，如果其值非零，则线程会被阻塞。（线程最初会自旋，随后被挂起。）Wait 方法不会递减 CountdownEvent 对象的值；相反，其他线程可以调用 Signal 方法来降低该值。当 CountdownEvent 对象的值达到零时，所有被阻塞的线程都会收到信号并可以恢复运行。

线程可以使用 Reset 方法将 CountdownEvent 对象的值重置回构造函数中指定的值，并且线程可以通过调用 AddCount 方法来增加该值。您可以查询 CountdownEvent 对象的值，并通过检查 CurrentCount 属性来确定对 Wait 的调用是否可能会阻塞。以下代码创建了一个 CountdownEvent 对象，该对象必须被信号五次，阻塞等待它的线程才能继续。countDownWaitTask 在此对象上等待，而 countDownSignalTask 任务对其发出五次信号。

```csharp
CountdownEvent countDown = new CountdownEvent(5);
Task countDownWaitTask = Task.Factory.StartNew(() =>
{
    countDown.Wait();
    Console.WriteLine("CountdownEvent has been signaled 5 times");
});
```

```csharp
Task countDownSignalTask = Task.Factory.StartNew(() =>
{
    for (int i = 0; i < 5; i++)
    {
        Console.WriteLine("Signaling CountdownEvent");
        countDown.Signal();
    }
});
```

```csharp
Task.WaitAll(countDownWaitTask, countDownSignalTask);
```

此代码的输出如下：

```
Signaling CountdownEvent
Signaling CountdownEvent
Signaling CountdownEvent
Signaling CountdownEvent
Signaling CountdownEvent
CountdownEvent has been signaled 5 times
```

## ReaderWriterLockSlim 类

ReaderWriterLockSlim 类是一种高级同步原语，支持单个写入器和多个读取器。其理念是，修改（写入）资源需要独占访问权限，但读取资源则不需要；多个读取器可以同时访问同一资源。

想要读取资源的线程会调用 ReaderWriterLockSlim 对象的 EnterReadLock 方法。此操作会在该对象上获取一个读取锁。当线程完成资源使用后，它会调用 ExitReadLock 方法，从而释放读取锁。多个线程可以同时读取同一资源，每个线程都会获取其自己的读取锁。

如果线程想要修改资源，它会调用同一 ReaderWriterLockSlim 对象的 EnterWriteLock 方法来获取写入锁。如果当前有一个或多个线程为此对象持有读取锁，则 EnterWriteLock 方法会阻塞，直到所有读取锁都被释放。随后，线程可以修改资源并调用 ExitWriteLock 方法来释放写入锁。ReaderWriterLockSlim 对象只有一个写入锁。如果另一个线程尝试获取写入锁，它会被阻塞，直到第一个线程释放写入锁。

为确保写入线程不会无限期阻塞，一旦线程请求写入锁，所有后续对 EnterReadLock 的调用都会被阻塞，直到写入锁被获取并释放。

阻塞机制与本节中描述的其他原语所使用的机制类似；如果线程仍然被阻塞，它会先让处理器自旋若干周期，然后再挂起线程。

以下代码创建一个 ReaderWriterLockSlim 对象来保护共享资源，然后创建三个任务。其中两个任务会对该对象获取读取锁，第三个任务会获取写入锁。两个任务 readerTask1 和 readerTask2 可以同时访问共享资源，但 writerTask 任务只有在 readerTask1 和 readerTask2 都释放了它们的读取锁后，才能访问该资源。

```csharp
ReaderWriterLockSlim readerWriterLock = new ReaderWriterLockSlim();

Task readerTask1 = Task.Factory.StartNew(() =>
{
    readerWriterLock.EnterReadLock();
    // Read shared resource
    readerWriterLock.ExitReadLock();
});

Task readerTask2 = Task.Factory.StartNew(() =>
{
    readerWriterLock.EnterReadLock();
    // Read shared resource
    readerWriterLock.ExitReadLock();
});

Task writerTask = Task.Factory.StartNew(() =>
{
    readerWriterLock.EnterWriteLock();
    // Write to shared resource
    readerWriterLock.ExitWriteLock();
});

Task.WaitAll(readerTask1, readerTask2, writerTask);
```

## Barrier 类

Barrier 类允许您暂时停止一组线程在应用程序中特定点的执行，并且只有在所有线程都到达该点后才能继续。它对于需要彼此同步执行一系列并发操作的线程非常有用。

当线程创建 Barrier 对象时，它会指定将被同步的线程集合中的线程数量。您可以将此值视为 Barrier 类内部维护的线程计数器。以后可以通过调用 AddParticipant 或 RemoveParticipant 方法来修改此值。当线程到达同步点时，它会调用 Barrier 对象的 SignalAndWait 方法，该方法会递减 Barrier 对象内部的线程计数器。如果此计数器大于零，则线程会被阻塞。只有当计数器达到零时，所有在 Barrier 对象上等待的线程才会被释放，并且只有在那之后它们才能继续运行。

Barrier 类提供 ParticipantCount 属性，用于指定其同步的线程数量，以及 ParticipantsRemaining 属性，用于指示在屏障释放且被阻塞的线程可以继续运行之前，还需要有多少个线程调用 SignalAndWait。

您还可以在 Barrier 构造函数中指定一个委托。该委托可以引用一个方法，当所有线程都到达屏障时该方法会运行。Barrier 对象作为参数传递给此方法。屏障不会释放，线程也不会继续，直到该方法完成。

以下示例创建一个同步三个线程的 Barrier 对象，并提供一个 lambda 表达式，该表达式在 Barrier 被信号时运行。任务 t1、t2 和 t3 都会在此屏障上调用 SignalAndWait。只有当所有三个任务都已对屏障发出信号，并且 Barrier 对象指定的委托已完成后，这些任务才能继续。

```csharp
Barrier barrier = new Barrier(3, (x) =>
{
    Console.WriteLine("All tasks have reached the barrier");
});
```

```csharp
Task t1 = Task.Factory.StartNew(() =>
{
    Console.WriteLine("Task t1 starting");
    barrier.SignalAndWait();
    Console.WriteLine("Task t1 continuing after the barrier");
});
```

```csharp
Task t2 = Task.Factory.StartNew(() =>
{
    Console.WriteLine("Task t2 starting");
    barrier.SignalAndWait();
    Console.WriteLine("Task t2 continuing after the barrier");
});
```

```csharp
Task t3 = Task.Factory.StartNew(() =>
{
    Console.WriteLine("Task t3 starting");
    barrier.SignalAndWait();
    Console.WriteLine("Task t3 continuing after the barrier");
});
```

```csharp
Task.WaitAll(t1, t2, t3);
```

此代码的输出如下（任务启动以及在屏障释放后恢复的顺序可能会有所不同）：

```
Task t1 starting
Task t2 starting
Task t3 starting
All tasks have reached the barrier
Task t3 continuing after the barrier
Task t1 continuing after the barrier
Task t2 continuing after the barrier
```

## 取消与同步原语

ManualResetEventSlim、SemaphoreSlim、CountdownEvent 和 Barrier 类都支持取消，遵循第 27 章中描述的取消模型。这些类中每个类的等待操作都可以接受一个可选的 CancellationToken 参数，该参数从 CancellationTokenSource 对象获取。如果您调用 CancellationTokenSource 对象的 Cancel 方法，则每个引用从此源生成的 CancellationToken 的等待操作都会中止并抛出 OperationCanceledException 异常。

> 注意 如果等待操作由任务执行，则 OperationCanceledException 会被包装在 AggregateException 中，如第 27 章所述。

以下代码展示了如何调用 SemaphoreSlim 对象的 Wait 方法并指定取消令牌。如果等待操作被取消，则 OperationCanceledException catch 处理程序将运行。

```csharp
CancellationTokenSource cancellationTokenSource = new CancellationTokenSource();
CancellationToken cancellationToken = cancellationTokenSource.Token;
...
// Semaphore that protects a pool of 3 resources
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

许多多线程应用程序的常见需求是在集合中存储和检索数据。.NET Framework 提供的标准集合类默认情况下不是线程安全的，尽管您可以使用前一节中描述的同步原语来包装向集合添加、查询和删除元素的代码。然而，此过程可能容易出错且可扩展性不高，因此 .NET Framework 4.0 类库在 System.Collections.Concurrent 命名空间中包含了一小组专为与 TPL 一起使用而设计的线程安全集合类和接口。下表简要总结了这些类型。

