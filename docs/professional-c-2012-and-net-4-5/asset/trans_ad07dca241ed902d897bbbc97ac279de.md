

使用 Main 方法创建了一个 Barrier 实例。在构造函数中，可以指定参与者的数量。在示例中，这个数字是 3（numberTasks + 1），因为有两个创建的任务，而 Main 方法本身也是一个参与者。使用 Task.Run 创建两个任务，将对集合的迭代分叉为两部分。启动任务后，使用 SignalAndWait，主方法发出其完成信号，并等待直到所有剩余参与者要么发出其完成信号，要么从屏障中移除自己作为参与者。一旦所有参与者都准备就绪，任务的结果将使用 Zip 扩展方法合并在一起：

```
static void Main()
{
    const int numberTasks = 2;
    const int partitionSize = 100000;
    var data = new List<string>(FillData(partitionSize * numberTasks));
    var barrier = new Barrier(numberTasks + 1);
    var tasks = new Task<int>[numberTasks];
    for (int i = 0; i < numberTasks; i++)
    {
        int jobNumber = i;
        tasks[i] = Task.Run(() => CalculationInTask(jobNumber, partitionSize,
        barrier, data));
    }
    barrier.SignalAndWait();
    var resultCollection = tasks[0].Result.Zip(tasks[1].Result, (c1, c2) =>
    {
        return c1 + c2;
    });
    char ch = 'a';
    int sum = 0;
    foreach (var x in resultCollection)
    {
        Console.WriteLine("{0}, count: {1}", ch++, x);
        sum += x;
    }
    Console.WriteLine("main finished {0}", sum);
    Console.WriteLine("remaining {0}", barrier.ParticipantsRemaining);
}
```

## ReaderWriterLockSlim

为了使锁定机制允许多个读取者，但只有一个写入者访问资源，可以使用类 ReaderWriterLockSlim。该类提供了一种锁定功能，如果没有写入者锁定资源，则多个读取者可以访问该资源，且只有一个写入者可以锁定该资源。

ReaderWriterLockSlim 类具有获取读取锁的方法，分为阻塞和非阻塞，例如 EnterReadLock 和 TryEnterReadLock，以及使用 EnterWriteLock 和 TryEnterWriteLock 获取写入锁。如果任务先读取后写入，它可以使用 EnterUpgradableReadLock 或 TryEnterUpgradableReadLock 获取可升级的读取锁。使用此锁，可以在不释放读取锁的情况下获取写入锁。

该类的多个属性提供有关已持有锁的信息，例如 CurrentReadCount、WaitingReadCount、WaitingUpgradeableReadCount 和 WaitingWriteCount。

以下示例创建一个包含六个项的集合和一个 ReaderWriterLockSlim 对象。方法 ReaderMethod 获取读取锁以读取列表的所有项并将其写入控制台。方法 WriterMethod 尝试获取写入锁以更改集合的所有值。在 Main 方法中，启动了六个线程，它们调用方法 ReaderMethod 或方法 WriterMethod（代码文件 ReaderWriterSample/Program.cs）：

```
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

namespace Wrox.ProCSharp.Threading
{
   class Program
   {
      private static List<int> items = new List<int>() { 0, 1, 2, 3, 4, 5 };
      private static ReaderWriterLockSlim rwl =
         new ReaderWriterLockSlim(LockRecursionPolicy.SupportsRecursion);

      static void ReaderMethod(object reader)
      {
         try
         {
            rwl.EnterReadLock();

            for (int i = 0; i < items.Count; i++)
            {
               Console.WriteLine("reader {0}, loop: {1}, item: {2}",
                  reader, i, items[i]);
               Thread.Sleep(40);
            }
         }
         finally
         {
            rwl.ExitReadLock();
         }
      }

      static void WriterMethod(object writer)
      {
         try
         {
            while (!rwl.TryEnterWriteLock(50))
            {
               Console.WriteLine("Writer {0} waiting for the write lock",
                  writer);
               Console.WriteLine("current reader count: {0}",
                  rwl.CurrentReadCount);
            }

            Console.WriteLine("{0} acquired the lock, writer",
               writer);
            for (int i = 0; i < items.Count; i++)
            {
               items[i]++;
               Thread.Sleep(50);
            }
            Console.WriteLine("Writer {0} finished", writer);
         }
         finally
         {
            rwl.ExitWriteLock();
         }
      }

      static void Main()
      {
          var taskFactory = new TaskFactory(TaskCreationOptions.LongRunning,
          TaskContinuationOptions.None);
          var tasks = new Task[6];
          tasks[0] = taskFactory.StartNew(WriterMethod, 1);
          tasks[1] = taskFactory.StartNew(ReaderMethod, 1);
          tasks[2] = taskFactory.StartNew(ReaderMethod, 2);
          tasks[3] = taskFactory.StartNew(ReaderMethod, 3);
          tasks[4] = taskFactory.StartNew(ReaderMethod, 4);
          tasks[5] = taskFactory.StartNew(ReaderMethod, 4);
          for (int i = 0; i < 6; i++)
          tasks[i].Wait();
      }
   }
}
```

运行应用程序，以下输出显示第一个写入者首先获得锁。第二个写入者和所有读取者都需要等待。接下来，读取者可以并发工作，而第二个写入者仍在等待资源：

写入者 1 已获取锁
写入者 2 正在等待写入锁
当前读取者计数：0
写入者 2 正在等待写入锁
当前读取者计数：0
写入者 2 正在等待写入锁
当前读取者计数：0
写入者 1 已完成
读取者 1，循环：0，项：1
读取者 4，循环：0，项：1
写入者 2 正在等待写入锁
当前读取者计数：4
读取者 2，循环：0，项：1
读取者 3，循环：0，项：1
读取者 4，循环：1，项：2
读取者 1，循环：1，项：2
读取者 3，循环：1，项：2
读取者 2，循环：1，项：2
写入者 2 正在等待写入锁
当前读取者计数：4
读取者 4，循环：2，项：3
读取者 1，循环：2，项：3
读取者 3，循环：2，项：3
读取者 2，循环：2，项：3
写入者 2 正在等待写入锁
当前读取者计数：4
读取者 4，循环：3，项：4
读取者 2，循环：3，项：4
读取者 3，循环：3，项：4
读取者 1，循环：3，项：4
读取者 4，循环：4，项：5
读取者 2，循环：4，项：5
读取者 3，循环：4，项：5
写入者 2 正在等待写入锁
当前读取者计数：4
读取者 2，循环：4，项：5
读取者 3，循环：4，项：5
读取者 4，循环：5，项：6
读取者 1，循环：5，项：6
读取者 2，循环：5，项：6
读取者 3，循环：5，项：6
写入者 2 正在等待写入锁
当前读取者计数：4
写入者 2 已获取锁
写入者 2 已完成

## 计时器

.NET Framework 提供了多个 Timer 类，可用于在给定时间间隔后调用方法。下表列出了 Timer 类及其命名空间，以及它们的功能：

| 命名空间 | 描述 |
| :--- | :--- |
| System.Threading | System.Threading 命名空间中的 Timer 类提供核心功能。在构造函数中，可以传递一个委托，该委托应在指定的时间间隔被调用。 |
| System.Timers | System.Timers 命名空间中的 Timer 类是一个组件，因为它继承自 Component 基类。因此，可以将其从工具箱拖放到服务器应用程序（例如 Windows 服务）的设计界面上。此 Timer 类使用 System.Threading.Timer，但提供基于事件的机制，而不是委托。 |
| System.Windows.Forms | 使用 System.Threading 和 System.Timers 命名空间中的 Timer 类时，回调或事件方法是从与调用线程不同的线程调用的。Windows Forms 控件绑定到创建线程。通过 System.Windows.Forms 命名空间中的 Timer 类将回调到此线程。 |
| System.Web.UI | 此命名空间中的 Timer 是一个 AJAX 扩展，可用于网页。 |
| System.Windows.Threading | System.Windows.Threading 命名空间中的 DispatcherTimer 类由 WPF 应用程序使用。DispatcherTimer 在 UI 线程上运行。 |

使用 System.Threading.Timer 类，可以将要调用的方法作为构造函数的第一个参数传递。该方法必须满足 TimerCallback 委托的要求，该委托定义 void 返回类型和一个 object 参数。使用第二个参数，可以传递任何对象，该对象随后在回调方法的 object 参数中接收。例如，可以传递一个 Event 对象以向调用方发信号。第三个参数指定首次调用回调的时间跨度。使用最后一个参数，指定回调的重复间隔。如果计时器应仅触发一次，则将第四个参数设置为 -1。

如果在创建 Timer 对象后应更改时间间隔，可以使用 Change 方法传递新值（代码文件 TimerSample/Program.cs）：

```
private static void ThreadingTimer()
{
    var t1 = new System.Threading.Timer(TimeAction, null,
        TimeSpan.FromSeconds(2), TimeSpan.FromSeconds(3));
    Thread.Sleep(15000);
    t1.Dispose();
}
```

