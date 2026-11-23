

在任务中
在循环中
在循环中
在循环中
在循环中
**任务已取消**
已请求取消，正在从任务内部取消
异常: AggregateException, 发生一个或多个错误。
内部异常: TaskCanceledException, 任务已取消。

## 线程池

本节将探讨任务背后的机制：线程池。创建线程需要时间。当你有不同的短任务需要执行时，可以预先创建若干线程，并在需要时发送请求。理想情况下，随着需求增加，线程数量会增加，并在需要释放资源时减少。

无需自行创建此类列表。该列表由 ThreadPool 类管理。此类会根据需要增加和减少池中的线程数量，上限为可配置的最大线程数。对于四核 CPU，当前默认值设置为 1,023 个工作线程和 1,000 个 I/O 线程。你可以指定创建池时应立即启动的最小线程数以及池中可用的最大线程数。如果要处理的作业数量超过池中的最大线程数，最新的作业将被排队，并必须等待某个线程完成其工作。

以下示例应用程序首先读取工作线程和 I/O 线程的最大数量，并将此信息写入控制台。然后，在 for 循环中，通过调用 ThreadPool.QueueUserWorkItem 方法并传递 WaitCallBack 类型的委托，将 JobForAThread 方法分配给线程池中的一个线程。线程池接收此请求并从池中选择一个线程来调用该方法。如果池尚未运行，则创建池并启动第一个线程。如果池已在运行且有一个空闲线程可执行任务，则作业将转发到该线程（代码文件 ThreadPoolSamples/Program.cs）：

```
using System;
using System.Threading;
namespace Wrox.ProCSharp.Threading
{
	class Program
	{
		static void Main()
		{
			int nWorkerThreads;
			int nCompletionPortThreads;
			ThreadPool.GetMaxThreads(out nWorkerThreads, out nCompletionPortThreads);
			Console.WriteLine("Max worker threads: {0} - *", nWorkerThreads);
			ThreadPool.SetMaxThreads(11, nWorkerThreads, nCompletionPortThreads);
			for (int i = 0; i < 5; i++)
			{
				ThreadPool.QueueUserWorkItem(JobForAThread);
				Thread.Sleep(3000);
			}
		}
		static void JobForAThread(object state)
		{
			for (int i = 0; i < 3; i++)
			{
				Console.WriteLine("loop {0}, running inside pooled thread {1}",
					i, Thread.CurrentThread.ManagedThreadId);
				Thread.Sleep(50);
			}
		}
	}
}
```

运行应用程序时，可以看到在当前设置下可能有 1,023 个工作线程。这五个作业由四个池线程处理（因为这是一个四核系统）。你的结果可能会有所不同，你可以更改作业的休眠时间和要处理的作业数量，以获得非常不同的结果：

```
Max worker threads: 1023, I/O completion threads: 1000
loop 0, running inside pooled thread 4
loop 0, running inside pooled thread 6
loop 0, running inside pooled thread 5
loop 0, running inside pooled thread 3
loop 0, running inside pooled thread 1
loop 1, running inside pooled thread 3
loop 1, running inside pooled thread 6
loop 1, running inside pooled thread 5
loop 1, running inside pooled thread 4
loop 2, running inside pooled thread 6
loop 2, running inside pooled thread 4
loop 2, running inside pooled thread 5
loop 2, running inside pooled thread 3
loop 2, running inside pooled thread 1
loop 0, running inside pooled thread 4
loop 1, running inside pooled thread 4
loop 2, running inside pooled thread 4
```

线程池非常易于使用，但存在一些限制：

- 所有线程池线程都是后台线程。如果进程的所有前台线程都已完成，则所有后台线程都将停止。你无法将池线程更改为前台线程。
- 你无法设置池线程的优先级或名称。
- 对于 COM 对象，所有池线程都是多线程单元 (MTA) 线程。许多 COM 对象需要单线程单元 (STA) 线程。
- 仅将池线程用于短任务。如果某个线程应始终运行（例如，Word 的拼写检查器线程），请使用 Thread 类创建线程（或在创建 Task 时使用 LongRunning 选项）。

## Thread 类

如果需要更多控制，可以使用 Thread 类。此类允许你创建前台线程并为线程设置不同的优先级。

使用 Thread 类，你可以创建和控制线程。此处的代码是创建并启动新线程的一个非常简单的示例。Thread 类的构造函数被重载，以接受 ThreadStart 或 ParameterizedThreadStart 类型的委托参数。ThreadStart 委托定义一个返回类型为 void 且无参数的方法。创建 Thread 对象后，可以使用 Start 方法启动线程（代码文件 ThreadSamples/Program.cs）：

```
using System;
using System.Threading;
namespace Wrox.ProCSharp.Threading
{
class Program
{
static void Main()
{
    var t1 = new Thread(ThreadMain);
    t1.Start();
}
Console.WriteLine("This is the main thread.");
}
static void ThreadMain()
{
    Console.WriteLine("Running in a thread.");
}
}
```

运行应用程序时，你会得到两个线程的输出：

这是主线程。
在线程中运行。

无法保证哪个输出先出现。线程由操作系统调度；
哪个线程先运行每次都可能不同。

你已了解如何将 Lambda 表达式与异步委托一起使用。你也可以将其与 Thread 类一起使用，方法是将线程方法的实现传递给 Thread 构造函数的参数：

```
using System;
using System.Threading;

namespace Wrox.ProCSharp.Threading
{
    class Program
    {
        static void Main()
        {
            var t1 = new Thread(() => Console.WriteLine("running in a thread, id: {0}",
                Thread.CurrentThread.ManagedThreadId));
            t1.Start();
            Console.WriteLine("This is the main thread, id: {0}",
                Thread.CurrentThread.ManagedThreadId);
        }
    }
}
```

应用程序的输出显示线程名称和 ID：

这是主线程，id: 1
在线程中运行，id: 3

## 向线程传递数据

向线程传递数据有两种方法。你可以使用带有 ParameterizedThreadStart 委托的 Thread 构造函数，或者创建一个自定义类，并将线程的方法定义为实例方法，以便在启动线程前初始化实例的数据。

要向线程传递数据，需要一个保存数据的类或结构体。此处定义了包含字符串的结构体 Data，但你可以传递任何想要的对象：

```
public struct Data
{
    public string Message;
}
```

如果使用 ParameterizedThreadStart 委托，则线程的入口点必须具有 object 类型的参数和 void 返回类型。可以将对象强制转换为其实际类型，此处将消息写入控制台：

```
static void ThreadMainWithParameters(object o)
{
    Data d = (Data)o;
    Console.WriteLine("Running in a thread, received {0}*", d.Message);
}
```

使用 Thread 类的构造函数，你可以分配新的入口点 ThreadMainWithParameters 并调用 Start 方法，传递变量 d：

```
static void Main()
{
    var d = new Data { Message = "Info" };
    var t2 = new Thread(ThreadMainWithParameters);
    t2.Start(d);
}
```

向新线程传递数据的另一种方法是定义一个类（请参阅类 MyThread），在此类中定义所需的字段以及线程的主方法作为类的实例方法：

```
public class MyThread
{
    private string data;
    public MyThread(string data)
    {
        this.data = data;
    }
    public void ThreadMain()
    {
        Console.WriteLine("Running in a thread, data: {0}*", data);
    }
}
```

这样，你可以创建一个 myThread 对象，并将该对象和方法 ThreadMain 传递给 Thread 类的构造函数。线程可以访问该数据：

```
var obj = new MyThread("info");
var t3 = new Thread(obj.ThreadMain);
t3.Start();
```

## 后台线程

只要至少有一个前台线程在运行，应用程序进程就会保持运行。如果有多个前台线程在运行且 Main 方法结束，应用程序进程将保持活动状态，直到所有前台线程完成工作。

使用 Thread 类创建的线程默认是前台线程。线程池线程始终是后台线程。

使用 Thread 类创建线程时，可以通过设置 IsBackground 属性来定义它是前台线程还是后台线程。Main 方法将线程 t1 的 IsBackground 属性设置为 false（即默认值）。启动新线程后，主线程只是向控制台写入一条结束消息。新线程写入一条开始消息和一条结束消息，并在两者之间

