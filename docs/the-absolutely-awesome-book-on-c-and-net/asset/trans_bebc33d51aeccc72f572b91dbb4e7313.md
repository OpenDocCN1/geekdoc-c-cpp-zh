
让我们想象一下，两个线程调用它，试图向相反的方向转移一定金额。它们可能会导致死锁，即每个线程都持有一个银行账户上的锁，并等待另一个银行账户上的锁被释放，从而陷入这种状态：

![](img/b98a38c540857907ae1e7d5272514e49_373_0.png)

图 3：在不同上下文中锁定同一对象导致的死锁

在自身内部锁对象上创建锁的 withdraw 方法可以避免这个问题。在这种情况下，四次方法调用中的每一次都会锁定不同的对象，线程也就不必等待现有锁被释放。

这就是为什么每个锁对象只应用于其自身明确定义的场景的原因之一。

如果两个方法都访问同一资源，它仍然可以位于两个不同的方法中。重要的是，锁对象不应对不受我们控制的外部代码可见，否则这些代码可能误用它并引发问题。

# Q72. 如何在 .NET 框架中管理多个线程？

尽管你可以通过等待任务以及使用 Task.WhenAll 和 Task.WhenAny 等工具方法在线程之间实现一些基本的同步，但这无法实现任何复杂的交互。当需要这些复杂交互时，.NET 框架中的不同同步原语将是正确选择。

其中最简单的是 lock 语句，它可确保多个线程不会同时进入一个代码块：

```csharp
private readonly object lockObject = new object();
public bool WithdrawLock(decimal amount)
{
    lock (lockObject)
    {
        if (amount > Balance) // check available amounts
        {
            return false;
        }

        Balance -= amount; // withdraw money
        return true;
    }
}
```

当线程进入上面示例中的 lock 块时，它会获取对 lockObject 的锁。当另一个线程到达 lock 语句时，它将被阻塞，直到该锁被释放。这将防止 Balance 值在检查可用余额和实际取款之间发生变化。

lock 语句只是使用 Monitor 类的简写形式：

```csharp
private readonly object lockObject = new object();

public bool Withdraw(decimal amount)
{
    var lockAcquired = false;
    try
    {
        Monitor.Enter(lockObject, ref lockAcquired);

        if (amount > Balance)
        {
            return false;
        }

        Balance -= amount;
        return true;
    }
    finally
    {
        if (lockAcquired)
        {
            Monitor.Exit(lockObject);
        }
    }
}
```

在调用 Monitor.Enter 方法时，如果发生错误，lockAcquired 的值将保持为 false。如果方法在等待期间没有抛出异常（例如由于 Thread.Interrupt 调用），那么当方法完成时，锁将始终被成功获取。

当然，没有理由使用更长的语法来实现相同的功能。这样做只会增加代码实现不当的风险，并可能引入错误。不过，Monitor 类提供了 lock 语句无法提供的额外功能。

例如，可以为获取锁指定超时时间：

```csharp
private readonly object lockObject = new object();

public bool Withdraw(decimal amount)
{
    if (Monitor.TryEnter(lockObject, timeout))
    {
        try
        {
            if (amount > Balance)
            {
                return false;
            }

            Balance -= amount;
            return true;
        }
        finally
        {
            Monitor.Exit(lockObject);
        }
    }
    else
    {
        // lock wasn't acquired
        return false;
    }
}
```

如果在给定时间内无法获取锁，方法调用将返回 false，并且执行将继续。这种方法可用于限制最大等待时间，并在发生死锁时避免无限等待。

Mutex 类是 Monitor 类的更重量级版本，它依赖于底层操作系统。这使它不仅能够跨线程边界同步对资源的访问，甚至能够跨进程边界进行同步。对于单个进程内的同步，推荐使用 Monitor 而不是 Mutex。

当你需要将资源的并发使用方数量限制为可配置的最大数量，而不是像 Monitor 类那样仅限制为一个时，可以使用 SemaphoreSlim 和 Semaphore 类。

```csharp
private void Process(SemaphoreSlim semaphore)
{
    semaphore.Wait();
    try
    {
        // do the processing
    }
    finally
    {
        semaphore.Release();
    }
}

var semaphore = new SemaphoreSlim(3, 3);

var tasks = Enumerable.Range(0, 10)
    .Select(index => Task.Run(() => Process(semaphore)))
    .ToArray();

Task.WaitAll(tasks);
```

上面的代码永远不会同时有三个以上的任务执行处理。信号量的 Wait 方法在三次调用后将阻塞（其余七个任务将被阻塞）。只有调用 Release 方法才会使新的槽位可用。

SemaphoreSlim 类的构造函数使用起来有点令人困惑。第二个参数指定同时最多有多少个使用方可以处于活动状态。第一个参数指定在调用构造函数时，这些可用槽位中还有多少个是空闲的。在我们刚才看到的代码示例中，3 是允许的并发使用方数量，并且这三个槽位在开始时都仍然可用。

SemaphoreSlim 比 Semaphore 更轻量，但仅限于单个进程。只要可能，就应该使用 SemaphoreSlim 而不是 Semaphore。

ReaderWriterLockSlim 类可以区分对资源的两种不同类型的访问。它允许无限数量的读取器并行访问资源，并将写入器限制为每次只能进行一次访问。它非常适合保护那些读取时是线程安全的、但修改数据时需要独占访问的资源。例如，它可用于对供多线程使用的字典进行简单保护：

```csharp
public class DictionaryWithReaderWriterLock<TKey, TValue>
{
    private readonly ReaderWriterLockSlim dictionaryLock = new ReaderWriterLockSlim();
    private readonly Dictionary<TKey, TValue> dictionary;

    public DictionaryWithReaderWriterLock()
    {
        dictionary = new Dictionary<TKey, TValue>();
    }

    public TValue this[TKey key]
    {
        get
        {
            dictionaryLock.EnterReadLock();
            try
            {
                return dictionary[key];
            }
            finally
            {
                dictionaryLock.ExitReadLock();
            }
        }
        set
        {
            dictionaryLock.EnterWriteLock();
            try
            {
                dictionary[key] = value;
            }
            finally
            {
                dictionaryLock.ExitWriteLock();
            }
        }
    }

    public void Add(TKey key, TValue value)
    {
        dictionaryLock.EnterWriteLock();
        try
        {
            dictionary.Add(key, value);
        }
        finally
        {
            dictionaryLock.ExitWriteLock();
        }
    }
}
```

对字典的任意数量的并发读取访问都是线程安全的。但在修改字典时，不允许任何其他读取器或写入器。

AutoResetEvent、ManualResetEvent 和 ManualResetEventSlim 会阻塞传入的线程，直到它们收到信号（即调用 Set 方法）。然后等待的线程将继续执行：

```csharp
var handle = new AutoResetEvent(false);

var task = Task.Run(() =>
{
    Console.WriteLine("Task start");
    handle.WaitOne();
    Console.WriteLine("Task end");
});

Thread.Sleep(10);

Console.WriteLine("Before signal");
handle.Set();
Console.WriteLine("After signal");

task.Wait();
```

执行上述代码时，将产生以下输出：

- 任务开始
- 信号前
- 信号后
- 任务结束

调用 Thread.Sleep 方法将给新创建的任务足够的时间在当前线程继续之前开始执行。但当任务到达 WaitOne 方法调用时，其执行将被阻塞，直到主线程调用 Set 方法。

AutoResetEvent 只允许一个线程继续。然后它会再次阻塞，直到下一次调用 Set 方法。ManualResetEvent 和 ManualResetEventSlim 将保持已设置状态（非阻塞），直到调用 Reset 方法。

由于更轻量，ManualResetEventSlim 是两者中推荐的版本。

为任务选择正确的同步类可以大大简化多个线程之间正确交互的实现。它通常还能提高性能，因为线程除非绝对必要否则永远不会等待，从而确保数据一致性。
