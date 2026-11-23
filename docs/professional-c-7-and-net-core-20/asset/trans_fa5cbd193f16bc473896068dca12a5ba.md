

程序的 Main 方法定义了四个 ManualResetEventSlim 对象的数组和四个 Calculator 对象的数组。每个计算器在构造函数中都用一个 ManualResetEventSlim 对象进行初始化，因此每个任务都有自己的事件对象，用于在完成时发出信号。现在，Task 类用于使不同任务能够运行计算（代码文件 EventSample/Program.cs）：

```
class Program
{
    static void Main()
    {
        const int taskCount = 4;
        var mEvents = new ManualResetEventSlim[taskCount];
        var waitHandles = new WaitHandle[taskCount];
        var calcs = new Calculator[taskCount];
        for (int i = 0; i < taskCount; i++)
        {
            mEvents[i] = new ManualResetEventSlim(false);
            waitHandles[i] = mEvents[i].WaitHandle;
            calcs[i] = new Calculator(mEvents[i]);
            Task.Run(() => calcs[i].Calculation(i + 1, i + 3));
        }
        //...
    }
}
```

现在使用 WaitHandle 类来等待数组中任意一个事件。WaitAny 会一直等待，直到任意一个事件被发出信号。与 ManualResetEvent 不同，ManualResetEventSlim 不派生自 WaitHandle。这就是为什么要保留一组单独的 WaitHandle 对象集合，该集合从 ManualResetEventSlim 类的 WaitHandle 属性中填充。WaitAny 返回一个索引值，提供关于已发出信号的事件的信息。返回的值与传递给 WaitAny 的 WaitHandle 数组的索引匹配。使用此索引，可以读取来自已发出信号的事件的信息：

```
for (int i = 0; i < taskCount; i++)
{
    int index = WaitHandle.WaitAny(waitHandles);
    if (index == WaitHandle.WaitTimeout)
    {
        Console.WriteLine("Timeout!");
    }
    else
    {
        mEvents[index].Reset();
        Console.WriteLine($"finished task for {index}, result: {calcs[index].Result}");
    }
}
```

启动应用程序时，可以看到任务正在执行计算并设置事件，以通知主线程可以读取结果。在随机时间，具体取决于生成是调试版本还是发布版本以及您的硬件，您可能会看到不同的顺序和不同数量的任务执行调用：

- 任务 4 开始计算
- 任务 5 开始计算
- 任务 6 开始计算
- 任务 7 开始计算
- 任务 8 开始计算
- 任务 3 已完成，结果：10
- 任务 4 已就绪
- 任务 0 已完成，结果：4
- 任务 6 已就绪
- 任务 1 已完成，结果：6
- 任务 5 已就绪
- 任务 2 已完成，结果：8

在这种情况下，要将一些工作分叉到多个任务中并稍后合并结果，新的 CountdownEvent 类非常有用。不需要为每个任务创建单独的事件对象，只需创建一个即可。CountdownEvent 为所有设置事件的任务定义一个初始数字，在计数达到后，CountdownEvent 会发出信号。

Calculator 类已修改为使用 CountdownEvent 而不是 ManualResetEvent。CountdownEvent 不再使用 Set 方法设置信号，而是定义了 Signal 方法（代码文件 EventSampleWithCountdown/Calculator.cs）：

```
public class Calculator
{
   private CountdownEvent _cEvent;
   public int Result { get; private set; }

   public Calculator(CountdownEvent ev)
   {
      _cEvent = ev;
   }

   public void Calculation(int x, int y)
   {
      Console.WriteLine($"Task [{Task.CurrentId}] starts calculation");
      Task.Delay(new Random().Next(1000)).Wait();
      Result = x + y;

      // signal the event-completed:
      Console.WriteLine($"Task [{Task.CurrentId}] is ready");
      _cEvent.Signal();
   }
}
```

现在可以简化 Main 方法，只需等待单个事件即可。如果不再像之前那样分别处理结果，这个新版本可能就是所需的全部内容：

```
const int taskCount = 4;
var cEvent = new CountdownEvent(taskCount);
var calcs = new Calculator[taskCount];
for (int i = 0; i < taskCount; i++)
{
   calcs[i] = new Calculator(cEvent);
   Task.Run(() => calcs[i].Calculation(i + 1, i + 3));
}
cEvent.Wait();

Console.WriteLine("all finished");
for (int i = 0; i < taskCount; i++)
{
   Console.WriteLine($"task for {i}, result: {calcs[i].Result}");
}
```

## 屏障

对于同步，Barrier 类非常适合将工作分叉到多个任务并且稍后必须合并工作的场景。Barrier 用于需要同步的参与者。在作业活动期间，可以动态添加参与者——例如，从父任务创建的子任务。参与者可以等待，直到所有其他参与者都完成工作后再继续。

BarrierSample 示例有些复杂，但值得演示 Barrier 类型的功能。该示例创建多个包含两百万个随机字符串的集合。使用多个任务遍历集合并统计以 a、b、c 等开头的字符串数量。工作不仅在不同任务之间分配，也在任务内部分配。所有任务遍历完第一个字符串集合后，结果会被汇总，随后任务继续处理下一个集合。

FillData 方法创建一个集合并用随机字符串填充它（代码文件 BarrierSample/Program.cs）：

```
public static IEnumerable<string> FillData(int size)
{
    var r = new Random();
    return Enumerable.Range(0, size).Select(x => GetString(r));
}

private static string GetString(Random r)
{
    var sb = new StringBuilder(6);
    for (int i = 0; i < 6; i++)
    {
        sb.Append((char)(r.Next(26) + 97));
    }
    return sb.ToString();
}
```

定义了一个辅助方法 LogBarrierInformation 来显示有关 Barrier 的信息：

```
private static void LogBarrierInformation(string info, Barrier barrier)
{
    Console.WriteLine($"Task {Task.CurrentId}: {info}. " +
        $"barrier.ParticipantCount: current and " +
        $"barrier.ParticipantsRemaining: remaining participants, " +
        $"phase {barrier.CurrentPhaseNumber}");
}
```

CalculationInTask 方法定义任务执行的工作。通过参数，第三个参数引用 Barrier 实例。用于计算的数据是一个 IList<string> 数组。最后一个参数是一个交错 int 数组，将用于在任务进展时写入结果。

任务在循环中进行处理。每次循环处理一个 IList<string> 数组元素。每次循环完成后，任务通过调用 SignalAndWait 方法发出已就绪的信号，并等待所有其他任务也完成此处理。此循环持续到任务完全完成。然后，任务通过调用 RemoveParticipant 方法从屏障中移除自身（代码文件 BarrierSample/Program.cs）：

```
private static void CalculationInTask(int jobNumber, int partitionSize,
    Barrier barrier, IList<string>[] coll, int loops, int[][] results)
{
    LogBarrierInformation($"CalculationInTask started", barrier);
    for (int i = 0; i < loops; i++)
    {
        var data = new List<string>(coll[i]);
        int start = jobNumber * partitionSize;
        int end = start + partitionSize;
        Console.WriteLine($"Task {Task.CurrentId} in loop {i}: partition " +
            $"from {start} to {end}");
        for (int j = start; j < end; j++)
        {
            char c = data[j][0];
            results[i][c - 97]++;
        }
    }
    Console.WriteLine($"Calculation completed from task {Task.CurrentId} " +
        $"in loop {i}. {results[i][0]} times a, {results[i][25]} times z");
}
```

```
LogBarrierInformation("sending signal and wait for all", barrier);
barrier.SignalAndWait();
LogBarrierInformation(" waiting completed", barrier);
}
barrier.RemoveParticipant();
LogBarrierInformation("Finished task, removed participant", barrier);
}
```

使用 Main 方法创建一个 Barrier 实例。在构造函数中，可以指定参与者的数量。在示例中，这个数字是 3（numberTasks + 1），因为有两个创建的任务，主方法也是参与者之一。使用 Task.Run 创建两个任务，将对集合的遍历分叉为两部分。启动任务后，使用 SignalAndWait，主方法发出其完成信号，并等待所有剩余参与者要么发出完成信号，要么从屏障中移除自身作为参与者。一旦所有参与者都完成一次迭代，任务的结果就会使用 Zip 扩展方法合并在一起。然后进行下一次迭代，以等待来自任务的下一组结果（代码文件 BarrierSample/Program.cs）：

```
static void Main()
{
const int numberTasks = 2;
const int partitionSize = 1000000;
const int loops = 5;
var taskResults = new Dictionary<int, int[]>();
for (int i = 0; i < loops; i++)
{
data[i] = new List<string>(FillData(partitionSize * numberTasks));
}
}
```

```
var barrier = new Barrier(numberTasks + 1);
LogBarrierInformation("initial participants in barrier", barrier);
for (int i = 0; i < numberTasks; i++)
{
barrier.AddParticipant();
int jobNumber = i;
taskResults.Add(jobNumber, new int[loops][]);
for (int loop = 0; loop < loops; loop++)
{
taskResults[jobNumber][loop] = new int[26];
}
}
Task.Run(() => CalculationInTask(jobNumber, partitionSize, barrier, data, loops, taskResults[jobNumber]));
}
```

```
for (int loop = 0; loop < 5; loop++)
{
LogBarrierInformation("main task, start signaling and wait", barrier);
barrier.SignalAndWait();
LogBarrierInformation("main task waiting completed", barrier);
List<int[]> resultCollection1 = taskResults[0];
int[] resultCollection2 = taskResults[1];
var resultCollection = resultCollection1.Zip(resultCollection2, (c1, c2) => c1 + c2);
char ch = 'a';
int sum = 0;
foreach (var x in resultCollection)
{
Console.WriteLine("{0}({1}), count: {2}");
}
```

