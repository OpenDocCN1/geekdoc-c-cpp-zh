

} else {
    // didn't get the lock, do something else
}

## SpinLock

如果基于对象的锁对象（Monitor）的开销因垃圾回收而过高，可以使用 SpinLock 结构。SpinLock 自 .NET 4 起可用。如果你有大量的锁（例如，列表中的每个节点）且持有时间始终极短，SpinLock 很有用。你应避免持有多个 SpinLock，并且不要调用可能阻塞的任何内容。

除了架构差异之外，SpinLock 的用法与 Monitor 类非常相似。你使用 Enter 或 TryEnter 获取锁，使用 Exit 释放锁。SpinLock 还提供两个属性来提供当前是否被锁定的信息：IsHeld 和 IsHeldByCurrentThread。

> **注意** 传递 SpinLock 实例时要小心。因为 SpinLock 定义为结构体，将一个变量赋值给另一个变量会创建副本。始终按引用传递 SpinLock 实例。

## WaitHandle

WaitHandle 是一个抽象基类，可用于等待信号被设置。你可以等待不同的事物，因为 WaitHandle 是一个基类，且有些类是从它派生的。

在本章前面描述异步委托时，WaitHandle 已经在使用。异步委托的 BeginInvoke 方法返回一个实现 IAsyncResult 接口的对象。使用 IAsyncResult，你可以通过 AsyncWaitHandle 属性访问 WaitHandle。当你调用 WaitOne 方法时，线程会等待直到收到与等待句柄关联的信号（代码文件 AsyncDelegate/Program.cs）：

```
static void Main()
{
    TakesWhileDelegate di = TakesWhile;

    IAsyncResult ar = di.BeginInvoke(1, 3000, null, null);
    while (true)
    {
        Console.Write(".");
        if (ar.AsyncWaitHandle.WaitOne(50, false))
        {
            Console.WriteLine("Can get the result now");
            break;
        }
    }
    int result = di.EndInvoke(ar);
    Console.WriteLine("result: {0}", result);
}
```

使用 WaitHandle，你可以等待一个信号发生（WaitOne）、多个必须全部被信号的对象（WaitAll），或多个对象中的一个（WaitAny）。WaitAll 和 WaitAny 是 WaitHandle 类的静态成员，接受一组 WaitHandle 参数。

WaitHandle 具有一个 SafeWaitHandle 属性，通过该属性你可以将本机句柄分配给操作系统资源并等待该句柄。例如，你可以分配一个 SafeFileHandle 以等待文件 I/O 操作完成，或分配一个自定义的 SafeTransactionHandle，如第 25 章“事务”中所示。

类 Mutex、EventWaitHandle 和 Semaphore 都派生自基类 WaitHandle，因此你可以将它们中的任何一个用于等待。

## Mutex

Mutex（互斥）是 .NET Framework 中提供跨多进程同步的类之一。它与 Monitor 类非常相似，因为只有一个所有者。也就是说，只有一个线程可以对互斥体获取锁并访问由互斥体保护的同步代码区域。

使用 Mutex 类的构造函数，你可以定义互斥体是否最初由调用线程拥有、为互斥体定义名称，并确定互斥体是否已存在。在以下示例中，第三个参数定义为 out 参数，用于在互斥体新建时接收一个布尔值。如果返回值为 false，则互斥体已定义。互斥体可能在不同进程中定义，因为带有名称的互斥体为操作系统所知，并在不同进程之间共享。如果未为互斥体分配名称，则该互斥体为无名互斥体，且不在不同进程之间共享。

```
bool createdNew;
Mutex mutex = new Mutex(false, "ProcSharpMutex", out createdNew);
```

要打开现有互斥体，也可以使用 Mutex.OpenExisting 方法，该方法不需要与使用构造函数创建互斥体相同的 .NET 权限。

因为 Mutex 类派生自基类 WaitHandle，你可以执行 WaitOne 来获取互斥体锁，并在该期间成为互斥体的所有者。通过调用 ReleaseMutex 方法释放互斥体：

```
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

因为命名互斥体在系统范围内是已知的，你可以使用它来防止应用程序被启动两次。在以下 Windows Forms 应用程序中，会调用 Mutex 对象的构造函数。然后验证名为 SingletonWinAppMutex 的互斥体是否已存在。如果存在，应用程序将退出：

```
static class Program
{
    [STAThread]
    static void Main()
    {
        bool createdNew;
        var mutex = new Mutex(false, "SingletonWinAppMutex",
            out createdNew);
        if (!createdNew)
        {
            MessageBox.Show("You can only start one instance " +
                "of the application");
            Application.Exit();
            return;
        }
        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);
        Application.Run(new Form1());
    }
}
```

## Semaphore

信号量与互斥体非常相似；但与互斥体不同，信号量可以一次由多个线程使用。信号量是一个计数互斥体，这意味着使用信号量时，你可以定义允许同时访问由信号量保护的资源的线程数量。如果你需要限制可以访问可用资源的线程数量，这非常有用。例如，如果系统有三个可用的物理 I/O 端口，则三个线程可以同时访问它们，但第四个线程需要等待，直到资源由其他线程之一释放。

.NET 4.5 提供两个具有信号量功能的类：Semaphore 和 SemaphoreSlim。Semaphore 可以命名，可以使用系统范围的资源，并允许在不同进程之间进行同步。SemaphoreSlim 是一个轻量级版本，针对较短的等待时间进行了优化。

在以下示例应用程序中，Main 方法中创建了六个任务和一个计数为 3 的信号量。在 Semaphore 类的构造函数中，你可以定义可以使用信号量获取的锁的数量（第二个参数）以及最初可用的锁的数量（第一个参数）。如果第一个参数的值低于第二个参数，则两个值之间的差值定义了已分配的信号量计数。与互斥体一样，你也可以为信号量分配一个名称以在不同进程之间共享。此处未为信号量定义名称，因此它仅在此进程中使用。创建 SemaphoreSlim 对象后，将启动六个任务，它们都会获取同一个信号量：

```
using System;
using System.Threading;
using System.Threading.Tasks;
namespace Wrox.ProCSharp.Threading
{
class Program
{
static void Main()
{
int semaphoreCount = 3;
int taskCount = 6;
var semaphore = new SemaphoreSlim(semaphoreCount, semaphoreCount);
var tasks = new Task[taskCount];
for (int i = 0; i < taskCount; i++)
{
tasks[i] = Task.Run(() => TaskMain(semaphore));
}
Task.WaitAll(tasks);
Console.WriteLine("All tasks finished");
}
}
```

在任务的主方法 TaskMain 中，任务执行 Wait 来锁定信号量。请记住，信号量的计数为 3，因此三个任务可以获取锁。任务 4 必须等待；此处将 600 毫秒的超时定义为最大等待时间。如果在等待时间过去后仍无法获取锁，线程会向控制台写入一条消息，休眠一段时间，然后释放锁。一旦获取锁，线程会向控制台写入一条消息，休眠一段时间，然后释放锁。同样，在释放锁时，重要的是在所有情况下都释放资源。这就是为什么在 finally 处理程序中调用 Semaphore 类的 Release 方法：

```
static void TaskMain(SemaphoreSlim semaphore)
{
    bool isCompleted = false;
    while (!isCompleted)
    {
        if (semaphore.Wait(600))
        {
            try
            {
                Console.WriteLine("Task {0} locks the semaphore", Task.CurrentId);
                Thread.Sleep(2000);
            }
            finally
            {
                Console.WriteLine("Task {0} releases the semaphore", Task.CurrentId);
                semaphore.Release();
                isCompleted = true;
            }
        }
        else
        {
            Console.WriteLine("Timeout for task {0}; wait again",
                Task.CurrentId);
        }
    }
}
```

运行应用程序时，你确实可以看到，使用三个线程时，锁会立即获取。ID 为 4 和 5 的任务必须等待。等待会在循环中继续，直到其他线程之一释放信号量：

```
Task 1 locks the semaphore
Task 2 locks the semaphore
Task 3 locks the semaphore
Timeout for task 4; wait again
Timeout for task 5; wait again
Timeout for task 4; wait again
Timeout for task 5; wait again
Task 2 releases the semaphore
Task 5 locks the semaphore
Task 2 releases the semaphore
Task 1 releases the semaphore
Task 6 locks the semaphore
Task 3 releases the semaphore
Task 4 locks the semaphore
Task 6 releases the semaphore
Task 4 releases the semaphore
Task 5 releases the semaphore
All tasks finished
```

