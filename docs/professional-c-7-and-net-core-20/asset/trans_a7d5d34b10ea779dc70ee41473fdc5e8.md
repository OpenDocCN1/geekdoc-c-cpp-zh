

```
{
    private object _syncRoot = new object();
    private Demo _d;

    public SynchronizedDemo(Demo d)
    {
        _d = d;
    }

    public override bool IsSynchronized => true;

    public override void DoThis()
    {
        lock (_syncRoot)
        {
            _d.DoThis();
        }
    }

    public override void DoThat()
    {
        lock (_syncRoot)
        {
            _d.DoThat();
        }
    }
}

public virtual bool IsSynchronized => false;

public static Demo Synchronized(Demo d)
{
    if (d.IsSynchronized)
    {
        return new SynchronizedDemo(d);
    }
    return d;
}

public virtual void DoThis()
{
}

public virtual void DoThat()
{
}
}
```

请记住，当你使用 SynchronizedDemo 示例时，只有方法是同步的。调用此类的其他成员没有同步。

现在，将最初未同步的 SharedState 类更改为使用 SyncRoot 模式。如果你尝试通过使用 SyncRoot 模式锁定对属性的访问来使 SharedState 类线程安全，你仍然会得到前面“竞态条件”部分中显示的竞态条件：

```csharp
public class SharedState
{
    private int _state = 0;
    private object _syncRoot = new object();
    public int State // there's still a race condition,
    // don't do this!
    {
        get { lock (_syncRoot) { return _state; } }
        set { lock (_syncRoot) { _state = value; } }
    }
}
```

调用 DoTheJob 方法的线程正在访问 SharedState 类的 get 访问器以获取状态的当前值，然后 set 访问器为状态设置新值。在调用 get 和 set 访问器之间，对象未被锁定，另一个线程可以读取临时值（代码文件 SynchronizationSamples/Job.cs）：

```csharp
public void DoTheJob()
{
    for (int i = 0; i < 50000; i++)
    {
        _sharedState.State += 1;
    }
}
```

因此，最好将 SharedState 类保持原样，不具备线程安全性（代码文件 SynchronizationSamples/SharedState.cs）：

```csharp
public class SharedState
{
    public int State { get; set; }
}
```

此外，在 DoTheJob 方法内部添加 lock 语句（代码文件 SynchronizationSamples/Job.cs）：

```csharp
public void DoTheJob()
{
    for (int i = 0; i < 50000; i++)
    {
        lock (_sharedState)
        {
            _sharedState.State += 1;
        }
    }
}
```

这样，应用程序的结果始终如预期。

> 注意 在某一位置使用 lock 语句并不意味着访问该对象的所有其他线程都在等待。你必须为每个访问共享状态的线程显式使用同步。

当然，你也可以更改 SharedState 类的设计，并将递增作为原子操作提供。这是一个设计问题——类的哪些功能应该是原子的？下一个代码片段只是保持递增被锁定：

```csharp
public class SharedState
{
    private int _state = 0;
    private object _syncRoot = new object();
    public int State => _state;
    public int IncrementState()
    {
        lock (_syncRoot)
        {
            return ++_state;
        }
    }
}
```

然而，有一种更快的方法来锁定状态的递增，如下一节所示。

## 互锁

Interlocked 类用于使变量的简单语句成为原子操作。i++ 不是线程安全的。它包括从内存中获取值、将值加 1 以及将值存回内存。这些操作可能会被线程调度器中断。Interlocked 类提供以线程安全方式递增、递减、交换和读取值的方法。

使用 Interlocked 类比其他同步技术快得多。但是，你只能将其用于简单的同步问题。

例如，与其使用 lock 语句在将变量 someState 设置为新值（如果为 null）时锁定对其的访问，不如使用更快的 Interlocked 类：

```csharp
lock (this)
{
    if (_someState == null)
    {
        _someState = newState;
    }
}
```

具有相同功能的更快版本使用 Interlocked.CompareExchange 方法。

与其如这里所示在 lock 语句内执行递增操作：

```csharp
public int State
{
    get
    {
        lock (this)
        {
            return ++_state;
        }
    }
}
```

你可以使用更快的 Interlocked.Increment：

```csharp
public int State
{
    get => Interlocked.Increment(ref _state);
}
```

## 监视器

C# 编译器将 lock 语句解析为使用 Monitor 类。以下 lock 语句

```csharp
lock (obj)
{
    // synchronized region for obj
}
```

将解析为调用 Enter 方法，该方法等待直到线程获得对象的锁。同一时间只有一个线程可以是对象锁的所有者。一旦锁被解析，线程即可进入同步区域。Monitor 类的 Exit 方法释放锁。编译器将 Exit 方法放入 try 块的 finally 处理程序中，以便在抛出异常时也释放锁：

```csharp
Monitor.Enter(obj);
try
{
    // synchronized region for obj
}
finally
{
    Monitor.Exit(obj);
}
```

> 注意 第 14 章“错误和异常”介绍了 try/finally 块。

Monitor 类相对于 C# 的 lock 语句有一个巨大的优势。你可以为等待获取锁添加超时值。因此，与其无休止地等待获取锁，不如使用以下示例中显示的 TryEnter 方法，传递一个定义等待锁的最大时间的超时值。如果获取了 obj 的锁，TryEnter 将布尔 ref 参数设置为 true，并对由对象 obj 保护的对象执行同步访问。如果 obj 被另一个线程锁定超过 500 毫秒，TryEnter 返回 false，线程不再等待，而是用于做其他事情。也许稍后，线程可以再次尝试获取锁。

```csharp
bool lockTaken = false;
Monitor.TryEnter(obj, 500, ref lockTaken);
if (lockTaken)
{
    try
    {
        // acquired the lock
        // synchronized region for obj
    }
    finally
    {
        Monitor.Exit(obj);
    }
}
else
{
    // didn't get the lock, do something else
}
```

## 自旋锁

如果基于对象的锁对象（Monitor）的开销由于垃圾回收而过高，你可以使用 SpinLock 结构。如果你有许多锁（例如，列表中的每个节点）且持有时间始终极短，SpinLock 很有用。你应避免持有多个 SpinLock，并且不要调用可能阻塞的任何内容。

除了架构差异之外，SpinLock 的用法与 Monitor 类非常相似。你使用 Enter 或 TryEnter 获取锁，并使用 Exit 释放锁。SpinLock 还提供两个属性来提供当前是否被锁定的信息：IsHeld 和 IsHeldByCurrentThread。

> 注意 传递 SpinLock 实例时要小心。因为 SpinLock 定义为结构，将一个变量赋值给另一个变量会创建副本。始终按引用传递 SpinLock 实例。

## 等待句柄

WaitHandle 是一个抽象基类，你可以使用它来等待信号被设置。你可以等待不同的事物，因为 WaitHandle 是一个基类，并且有些类是从它派生的。

使用 WaitHandle，你可以等待一个信号发生（WaitOne）、多个必须全部被信号的对象（WaitAll），或多个对象中的一个（WaitAny）。WaitAll 和 WaitAny 是 WaitHandle 类的静态成员，接受 WaitHandle 参数数组。

WaitHandle 具有一个 SafeWaitHandle 属性，你可以使用它将本机句柄分配给操作系统资源并等待该句柄。例如，你可以分配 SafeFileHandle 以等待文件 I/O 操作完成。

Mutex、EventWaitHandle 和 Semaphore 类都派生自基类 WaitHandle，因此你可以将这些类中的任何一个用于等待。

## 互斥体

Mutex（互斥）是 .NET Framework 中提供跨多个进程同步的类之一。它与 Monitor 类非常相似，因为只有一个所有者。也就是说，只有一个线程可以获取互斥体的锁并访问由互斥体保护的同步代码区域。

使用 Mutex 类的构造函数，你可以定义互斥体是否最初由调用线程拥有、为互斥体定义名称，并确定互斥体是否已存在。在以下示例中，第三个参数定义为 out 参数，以便在互斥体新创建时接收布尔值。如果返回的值为 false，则互斥体已定义。互斥体可能在不同进程中定义，因为带有名称的互斥体为操作系统所知并在不同进程之间共享。如果未为互斥体分配名称，则互斥体为无名称且不在不同进程之间共享。

```csharp
bool createdNew;
var mutex = new Mutex(false, "ProCSharpMutex", out createdNew);
```

要打开现有互斥体，你也可以使用 Mutex.OpenExisting 方法，该方法不需要与使用构造函数创建互斥体相同的 .NET 权限。

因为 Mutex 类派生自基类 WaitHandle，你可以执行 WaitOne 来获取互斥体锁并在该段时间内成为互斥体的所有者。通过调用 ReleaseMutex 方法释放互斥体：

```csharp
if (mutex.WaitOne())
{
    try
    {
        // synchronized region
    }
    finally
    {
        mutex.ReleaseMutex();
    }
}
else
{
    // some problem happened while waiting
}
```

