

```
sum += x;
}
LogBarrierInformation($"main task finished loop [{loop}], sum: {sum}",
    barrier);
}
Console.WriteLine("finished all iterations");
Console.ReadLine();
}
```

> 注意 锯齿数组在第 7 章“数组”中介绍。Zip 扩展方法在第 12 章“语言集成查询”中介绍。

运行应用程序时，您可以看到如下输出。在输出中，您可以看到每次调用 `AddParticipant` 都会增加参与者计数以及剩余参与者计数。一旦某个参与者调用 `SignalAndWait`，剩余参与者计数就会递减。当剩余参与者计数达到 0 时，所有参与者的等待结束，下一阶段开始：

```
Task : initial participants in barrier: 1 current and 1 remaining participants,
phase 0.
Main : starting task job 0
Main - starting task job 1
Task : main starting task job 1
Task 1: remaining participants in signaling and wait. 3 current and
1 remaining participants, phase 0.
Task 4: CalculationInTask started. 3 current and 2 remaining participants, phase 0.
Task 5: CalculationInTask started. 3 current and 2 remaining participants, phase 0.
Task 4 in loop 0: partition from 0 to 1000000
Task 5 in loop 0: partition from 1000000 to 2000000
Counting: sending signal from loop 4 to loop 0. 38727 times a, 38617 times z
Task 4: sending signal and wait for all. 3 current and
2 remaining participants, phase 0.
Calculation completed from task 5 in loop 0. 38486 times a, 38781 times z
Task 5: sending signal and wait for all. 3 current and
1 remaining participants, phase 0.
Task 5: waiting completed. 3 current and 3 remaining participants, phase 1
Task 4: waiting completed. 3 current and 3 remaining participants, phase 1
Task : main waiting completed. 3 current and 3 remaining participants, phase 1
```

## READERWRITERLOCKSLIM

对于需要允许多个读取器但只有一个写入器访问资源的锁定机制，可以使用 ReaderWriterLockSlim 类。该类提供一种锁定功能：如果没有写入器锁定资源，多个读取器可以访问该资源，而只有一个写入器可以锁定该资源。

ReaderWriterLockSlim 类具有用于获取读取锁的阻塞和非阻塞方法，例如 EnterReadLock（阻塞）和 TryEnterReadLock（非阻塞），以及用于获取写入锁的 EnterWriteLock（阻塞）和 TryEnterWriteLock（非阻塞）。如果任务先读取后写入，可以使用 EnterUpgradableReadLock 或 TryEnterUpgradeableReadLock 获取可升级的读取锁。使用此锁，可以在不释放读取锁的情况下获取写入锁。

该类的多个属性提供有关所持锁的信息，例如 CurrentReadCount、WaitingReadCount、WaitingUpgradeableReadCount 和 WaitingWriteCount。

以下示例创建一个包含六个项的集合和一个 ReaderWriterLockSlim 对象。ReaderMethod 方法获取读取锁以读取列表中的所有项并将其写入控制台。

WriterMethod 方法尝试获取写入锁以更改集合中的所有值。在 Main 方法中，启动了六个任务，分别调用 ReaderMethod 方法或 WriterMethod 方法（代码文件 ReaderWriterLockSample/Program.cs）：

```
class Program
{
    private static List<int> _items = new List<int>() { 0, 1, 2, 3, 4, 5 };
    private static ReaderWriterLockSlim _rwl =
        new ReaderWriterLockSlim(LockRecursionPolicy.SupportsRecursion);

    public static void ReaderMethod(object reader)
    {
        try
        {
            _rwl.EnterReadLock();
            for (int i = 0; i < _items.Count; i++)
            {
                Console.WriteLine($"Reader {reader}, loop: {i}, item: {_items[i]}");
                Task.Delay(40).Wait();
            }
        }
        finally
        {
            _rwl.ExitReadLock();
        }
    }

    public static void WriterMethod(object writer)
    {
        try
        {
            while (!_rwl.TryEnterWriteLock(50))
            {
                Console.WriteLine($"Writer {writer} waiting for the write lock*");
                Console.WriteLine($"Current reader count: {_rwl.CurrentReadCount}*");
            }
            Console.WriteLine($"Writer {writer} acquired the lock*");
            for (int i = 0; i < _items.Count; i++)
            {
                _items[i]++;
                Task.Delay(50).Wait();
            }
            Console.WriteLine($"Writer {writer} finished*");
        }
        finally
        {
            _rwl.ExitWriteLock();
        }
    }

    static void Main()
    {
        var taskFactory = new TaskFactory(TaskCreationOptions.LongRunning,
            TaskContinuationOptions.None);
        var tasks = new Task[6];
        tasks[0] = TaskFactory.StartNew(ReaderMethod, 1);
        tasks[1] = TaskFactory.StartNew(ReaderMethod, 1);
        tasks[2] = TaskFactory.StartNew(WriterMethod, 2);
        tasks[3] = TaskFactory.StartNew(ReaderMethod, 3);
        tasks[4] = TaskFactory.StartNew(ReaderMethod, 3);
        tasks[5] = TaskFactory.StartNew(ReaderMethod, 4);
        Task.WaitAll(tasks);
    }
}
```

运行应用程序时，以下输出显示第一个写入器首先获得锁。第二个写入器和所有读取器都需要等待。接下来，读取器可以并发工作，而第二个写入器仍在等待资源：

```
Writer 1 acquired the lock
Writer 2 waiting for the write lock
Current reader count: 0
Current writer count: 0
current reader count: 0
Writer 2 waiting for the write lock
current reader count: 0
Writer 2 waiting for the write lock
Writer 2 waiting for the write lock
current reader count: 0
Writer 1 finished
Current reader count: 0
reader 4, loop: 0, item: 1
reader 1, loop: 0, item: 1
Writer 2 waiting for the write lock
Current reader count: 0
reader 2, loop: 0, item: 1
reader 3, loop: 0, item: 1
reader 3, loop: 0, item: 1
reader 4, loop: 1, item: 2
reader 3, loop: 1, item: 2
reader 3, loop: 1, item: 2
reader 2, loop: 1, item: 2
Writer 2 waiting for the write lock
Current reader count: 0
reader 4, loop: 2, item: 3
reader 1, loop: 2, item: 3
reader 2, loop: 2, item: 3
reader 3, loop: 2, item: 3
Writer 2 waiting for the write lock
Maybe reader 3 will write the lock
Current reader count: 4
reader 4, loop: 3, item: 4
reader 1, loop: 3, item: 4
reader 2, loop: 3, item: 4
reader 2, loop: 3, item: 4
reader 4, loop: 4, item: 5
reader 1, loop: 4, item: 5
Writer 2 waiting for the write lock
Current reader count: 0
reader 2, loop: 4, item: 5
reader 3, loop: 4, item: 5
reader 4, loop: 5, item: 6
reader 1, loop: 5, item: 6
reader 3, loop: 5, item: 6
reader 2, loop: 5, item: 6
Writer 2 waiting for the write lock
current reader count: 4
Writer 2 acquired the lock
Writer 2 finished
```

## 带等待的锁

如果在 lock 块中使用 async 关键字的同时尝试使用 lock 关键字，会出现此编译错误：无法在 lock 语句的主体中等待。原因是 async 完成后，方法可能在与 async 关键字之前不同的线程上运行。lock 关键字需要在获取锁的同一线程中释放锁。

这样的代码块会导致编译错误：

```
static async Task IncorrectLockAsync()
{
    lock (_e_syncLock)
    {
        Console.WriteLine($"#{nameof(IncorrectLockAsync)} started!");
        await Task.Delay(500); // compiler error: cannot await in the body
        // of a lock statement
        Console.WriteLine($"#{nameof(IncorrectLockAsync)} ending!");
    }
}
```

如何解决此问题？不能为此使用 Monitor，因为 Monitor 需要从进入锁的同一线程释放锁。lock 关键字基于 Monitor。

虽然 Mutex 对象可用于跨进程同步，但它有相同的问题：它为线程授予锁。无法从不同线程释放锁。相反，可以使用 Semaphore 或 SemaphoreSlim 类。信号量可以从不同线程释放信号量。

以下代码片段通过在 SemaphoreSlim 对象上使用 WaitAsync 来等待获取信号量。SemaphoreSlim 对象初始化为计数 1，因此对信号量的等待仅被授予一次。在 finally 代码块中，通过调用 Release 方法释放信号量（代码文件 LockAcrossAwait/Program.cs）：

```
private static SemaphoreSlim s_asyncLock = new SemaphoreSlim(1);
static async Task LockWithSemaphore(string title)
{
    Console.WriteLine($"{title} waiting for lock");
    await s_asyncLock.WaitAsync();
    try
    {
        Console.WriteLine($"#{nameof(LockWithSemaphore)} started!");
        await Task.Delay(500);
        Console.WriteLine($"#{title} {nameof(LockWithSemaphore)} ending!");
    }
    finally
    {
        s_asyncLock.Release();
    }
}
```

让我们尝试从多个任务并发调用此方法。RunUseSemaphoreAsync 方法启动六个任务来并发调用 LockWithSemaphore 方法：

```
static async Task RunUseSemaphoreAsync()
{
    Console.WriteLine(nameof(RunUseSemaphoreAsync));
    string[] messages = { "one", "two", "three", "four", "five", "six" };
    Task[] tasks = new Task[messages.Length];
    for (int i = 0; i < messages.Length; i++)
    {
        string message = messages[i];
        tasks[i] = Task.Run(async () =>
        {
            await LockWithSemaphore(message);
        });
    }
    await Task.WhenAll(tasks);
    Console.WriteLine();
}
```

