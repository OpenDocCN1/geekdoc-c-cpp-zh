

## 事件

事件是系统范围同步资源的下一个。要从托管代码使用系统事件，.NET Framework 在 System.Threading 命名空间中提供了 ManualResetEvent、AutoResetEvent、ManualResetEventSlim 和 CountdownEvent 类。ManualResetEventSlim 和 CountdownEvent 是 .NET 4 中的新类。

> C# 中的 event 关键字（在第 8 章中介绍过）与 System.Threading 命名空间中的事件类无关。event 关键字基于委托；然而，这两个事件类都是 .NET 对系统范围原生事件资源的封装，用于同步。

可以使用事件来通知其他任务某些数据已存在、某项操作已完成等等。事件可以处于已信号或未信号状态。任务可以借助已讨论过的 WaitHandle 类等待事件进入已信号状态。

ManualResetEventSlim 通过调用 Set() 方法置于已信号状态，并通过 Reset() 方法重新置为未信号状态。如果多个线程正在等待事件被置为已信号状态，并且调用了 Set() 方法，则所有等待的线程都会被释放。另外，如果线程仅调用 WaitOne() 方法，但事件已经处于已信号状态，则等待线程可以立即继续。

AutoResetEvent 同样通过调用 Set() 方法置于已信号状态。也可以使用 Reset() 方法将其重新置为未信号状态。但是，如果线程正在等待自动重置事件被置为已信号状态，则当第一个线程的等待状态结束时，事件会自动变为未信号状态。这样一来，如果多个线程正在等待事件被置位，则只有一个线程会从等待状态中释放出来。释放的不是等待事件已信号状态时间最长的线程，而是优先级最高的等待线程。

为了使用 ManualResetEventSlim 类演示事件，Calculator 类定义了 Calculation() 方法，该方法是任务的入点。通过此方法，任务接收用于计算的输入数据，并将结果写入可通过 Result 属性访问的 result 变量。一旦结果完成（经过一段随机时间），就会通过调用 ManualResetEventSlim 的 Set() 方法来置信号事件。

```csharp
public class Calculator
{
    private ManualResetEventSlim mEvent;
    public int Result { get; private set; }
    public Calculator(ManualResetEventSlim ev)
    {
        this.mEvent = ev;
    }
    public void Calculation(object obj)
    {
        Tuple<int, int> data = (Tuple<int, int>)obj;
        Console.WriteLine("Task {0} starts calculation", Task.CurrentId);
        Thread.Sleep(new Random().Next(3000));
        Result = data.Item1 + data.Item2;
        // signal the event-completed!
        Console.WriteLine("Task {0} is ready", Task.CurrentId);
        mEvent.Set();
    }
}
```

程序的 Main() 方法定义了四个 ManualResetEventSlim 对象的数组和四个 Calculator 对象的数组。每个计算器在构造函数中都用一个 ManualResetEventSlim 对象进行初始化，因此每个任务在完成时都有自己的事件对象来发出信号。现在使用 TaskFactory 类来运行不同的任务执行计算。

```csharp
class Program
{
    static void Main()
    {
        const int taskCount = 4;

        var mEvents = new ManualResetEventSlim[taskCount];
        var waitHandles = new WaitHandle[taskCount];
        var calcs = new Calculator[taskCount];

        TaskFactory taskFactory = new TaskFactory();
        for (int i = 0; i < taskCount; i++)
        {
            mEvents[i] = new ManualResetEventSlim(false);
            waitHandles[i] = mEvents[i].WaitHandle;
            calcs[i] = new Calculator(mEvents[i]);

            taskFactory.StartNew(calcs[i].Calculation, Tuple.Create(i + 1, i + 3));
        }
        //...
    }
}
```

现在使用 WaitHandle 类来等待数组中任意一个事件。WaitAny() 会一直等待，直到任意一个事件被置为已信号状态。与 ManualResetEvent 不同，ManualResetEventSlim 不派生自 WaitHandle。这就是为什么要保留一个单独的 WaitHandle 对象集合，该集合从 ManualResetEventSlim 类的 WaitHandle 属性中填充。WaitAny() 返回一个索引值，提供关于已置信号事件的信息。返回的值与传递给 WaitAny() 的事件数组的索引匹配。使用此索引可以读取已置信号事件的信息：

```csharp
for (int i = 0; i < taskCount; i++)
{
    int index = WaitHandle.WaitAny(waitHandles);
    if (index == WaitHandle.WaitTimeout)
    {
        Console.WriteLine("Timeout!!");
    }
    else
    {
        mEvents[index].Reset();
        Console.WriteLine("finished task for {0}, result: {1}",
            index, calcs[index].Result);
    }
}
```

启动应用程序时，可以看到线程正在执行计算并设置事件，以通知主线程可以读取结果。在随机时间，取决于生成是调试版本还是发布版本以及你的硬件，你可能会看到不同的顺序，以及线程池中执行任务的线程数量也不同。在这里，线程 4 从线程池中被重用来执行两个任务，因为它足够快，先完成了计算：

```
Task 1 starts calculation
Task 4 starts calculation
Task 2 is ready
Task 3 starts calculation
finished task for 0, result: 4
Task 4 starts calculation
Task 3 is ready
finished task for 2, result: 8
Task 1 is ready
finished task for 1, result: 6
Thread 4 is ready
finished task for 3, result: 10
```

在这种情况下，要将一些工作分拆到多个任务中，然后再合并结果，新的 CountdownEvent 类非常有用。不需要为每个任务创建单独的事件对象，只需创建一个即可。CountdownEvent 为所有设置事件的任务定义一个初始数值，在计数达到后，CountdownEvent 会被置为已信号状态。

Calculator 类已修改为使用 CountdownEvent 而不是 ManualResetEvent。不再使用 Set() 方法设置信号，CountdownEvent 定义了 Signal() 方法。

```csharp
public class Calculator
{
    private CountdownEvent cEvent;
    public int Result { get; private set; }
    public Calculator(CountdownEvent ev)
    {
        this.cEvent = ev;
    }
    public void Calculation(object obj)
    {
        Tuple<int, int> data = (Tuple<int, int>)obj;
        Console.WriteLine("Task {0} starts calculation", Task.CurrentId);
        Thread.Sleep(new Random().Next(3000));
        Result = data.Item1 + data.Item2;
        // signal the event-completed!
        Console.WriteLine("Task {0} is ready", Task.CurrentId);
        cEvent.Signal();
    }
}
```
code snippet EventSample/Calculator.cs

现在可以简化 Main() 方法，只需等待单个事件即可。如果不像之前那样分别处理结果，这个新版本可能就是所需的全部内容。

```csharp
const int taskCount = 4;
var cEvent = new CountdownEvent(taskCount);
var calcs = new Calculator[taskCount];
var taskFactory = new TaskFactory();
for (int i = 0; i < taskCount; i++)
{
    calcs[i] = new Calculator(cEvent);
    taskFactory.StartNew(calcs[i].Calculation,
        Tuple.Create(i + 1, i + 3));
}
cEvent.Wait();
Console.WriteLine("all finished");
```

```csharp
for (int i = 0; i < taskCount; i++)
{
    Console.WriteLine("task for {0}, result: {1}", i, calcs[i].Result);
}
```
code snippet EventSample/Program.cs

## 屏障

用于同步，.NET 4 提供了新的 Barrier 类。Barrier 非常适合将工作分拆到多个任务，随后需要合并工作的场景。Barrier 用于需要同步的参与者。在作业活动期间，可以动态添加其他参与者，例如从父任务创建的子任务。参与者可以等待，直到所有其他参与者都完成工作后再继续。

示例应用程序使用包含 2,000,000 个字符串的集合。使用多个任务遍历集合，并统计以 a、b、c 等开头的字符串数量。

FillData() 方法创建一个集合并用随机字符串填充它。

```csharp
public static IEnumerable<string> FillData(int size)
{
    List<string> data = new List<string>(size);
    Random r = new Random();
    for (int i = 0; i < size; i++)
    {
        data.Add(GetString(r));
    }
    return data;
}

private static string GetString(Random r)
{
    StringBuilder sb = new StringBuilder(6);
    for (int i = 0; i < 6; i++)
    {
        sb.Append((char)r.Next(26) + 97);
    }
    return sb.ToString();
}
```
code snippet BarrierSample/Program.cs

CalculationInTask() 方法定义任务执行的工作。通过参数，接收一个包含四个项的元组。第三个参数是 Barrier 实例的引用。当任务完成工作时，任务使用 RemoveParticipant() 方法从屏障中移除自己。

```csharp
static int[] CalculationInTask(object p)
{
    var pi = p as Tuple<int, int, Barrier, List<string>>;
    Barrier barrier = pi.Item3;
    List<string> data = pi.Item4;

    int start = pi.Item1 * pi.Item2;
    int end = start + pi.Item2;
    Console.WriteLine("Task {0} partition from {1} to {2}", pi.Item1, start, end);
    int[] charCount = new int[26];
    for (int j = start; j < end; j++)
    {
        char c = data[j][0];
        charCount[c - 97]++;
    }
```

