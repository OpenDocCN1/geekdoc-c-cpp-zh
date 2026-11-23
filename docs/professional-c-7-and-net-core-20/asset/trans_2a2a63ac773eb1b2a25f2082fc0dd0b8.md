

Func<TLocal>。由于此示例中为 TLocal 使用字符串，因此该方法需要定义为 Func<string>，即返回字符串的方法。该方法仅为每个用于执行迭代的线程调用一次。

第二个委托参数定义了循环体的委托。在示例中，该参数的类型为 Func<int, ParallelLoopState, string, string, string>。第一个参数是循环迭代；第二个参数 ParallelLoopState 可用于停止循环，如前所示。通过第三个参数，循环体方法接收来自 init 方法返回的值。循环体方法还需要返回与泛型 For 参数定义的类型相同的值。

For 方法的最后一个参数指定一个委托，Action<TLocal>，在示例中接收一个字符串。此方法（线程退出方法）仅为每个线程调用一次（代码文件 ParallelSamples/Program.cs）：

```
public static void ParallelForWithInit()
{
    Parallel.For<string>(0, 10, i =>
    {
        // invoked once for each thread
        log($"init thread {i}");
        return $"t{Thread.CurrentThread.ManagedThreadId}";
    },
    (i, pls, str) =>
    {
        // invoked for each member
        log($"body {i} t{str}");
        Task.Delay(10).Wait();
        return $"{i} {i}";
    },
    (str) =>
    {
        // final action on each thread
        log($"finally {str}");
    });
}
```

运行此程序一次的结果如下：

```
init thread task: 7, thread: 6
init thread task: 6, thread: 5
body i: 4 str: t6 task: 7, thread: 6
body i: 2 str: t5 task: 7, thread: 5
init thread task: 5, thread: 1
body i: 0 str: t5 task: 5, thread: 1
init thread task: 9, thread: 8
body i: 8 str: t8 task: 9, thread: 8
init thread task: 8, thread: 7
body i: 6 str: t7 task: 8, thread: 7
finally i 1 task: 6, thread: 5
init thread task: 16, thread: 5
finally i 8 task: 9, thread: 8
init thread task: 19, thread: 8
body i: 7 str: t17 task: 17, thread: 8
finally i 6 task: 8, thread: 7
init thread task: 18, thread: 7
body i: 7 str: t7 task: 18, thread: 7
finally i 4 task: 7, thread: 6
init thread task: 10, thread: 10
body i: 3 str: t10 task: 15, thread: 10
body i: 5 str: t5 task: 16, thread: 5
finally i 1 task: 5, thread: 1
finally i 5 task: 16, thread: 5
finally i 3 task: 15, thread: 10
finally i 7 task: 18, thread: 7
finally i 1 task: 17, thread: 8
finally i 9 task: 17, thread: 8
```

输出显示，init 方法仅为每个线程调用一次；循环体接收初始化中的第一个字符串，并将该字符串传递给同一线程的下一次循环体迭代。最后，最终操作仅为每个线程调用一次，并接收每个循环体的最后结果。

凭借此功能，此方法非常适合累积大型数据集合的结果。

## 使用 Parallel.ForEach 方法进行循环

Parallel.ForEach 以类似于 foreach 语句的方式遍历实现 IEnumerable 的集合，但以异步方式执行。同样，顺序不保证（代码文件 ParallelSamples/Program.cs）：

```
public static void ParallelForEach()
{
    string[] data = { "zero", "one", "two", "three", "four", "five",
        "six", "seven", "eight", "nine", "ten", "eleven", "twelve" };
    ParallelLoopResult result =
        Parallel.ForEach<string>(data, s =>
        {
            Console.WriteLine(s);
        });
}
```

如果需要中断循环，可以使用带有 ParallelLoopState 参数的 ForEach 方法重载。可以与之前对 For 方法所做的同样方式操作。ForEach 方法的重载还可用于访问索引器以获取迭代编号，如下所示：

```
Parallel.ForEach<string>(data, (s, pls, i) =>
{
    Console.WriteLine($"{s} ({i})");
});
```

## 使用 Parallel.Invoke 方法调用多个方法

如果多个任务需要并行运行，可以使用 Parallel.Invoke 方法，它提供任务并行模式。Parallel.Invoke 允许传递 Action 委托数组，从而分配应运行的方法。示例代码将 Foo 和 Bar 方法传递给并行调用（代码文件 ParallelSamples/Program.cs）：

```
public static void ParallelInvoke()
{
    Parallel.Invoke(Foo, Bar);
}
```

```
public static void Foo() =>
    Console.WriteLine("foo");

public static void Bar() =>
    Console.WriteLine("bar");
```

Parallel 类非常易于使用——无论是任务并行还是数据并行。如果需要更多控制，并且不希望等待使用 Parallel 类启动的操作完成，则 Task 类非常有用。当然，也可以结合使用 Task 和 Parallel 类。

## 任务

为了更好地控制并行操作，可以使用命名空间 `System.Threading.Tasks` 中的 `Task` 类。任务表示应执行的某个工作单元。此工作单元可以在单独的线程中运行，也可以以同步方式启动任务，这会导致调用线程等待。使用任务，既拥有抽象层，也对底层线程有大量控制。

任务在组织需要完成的工作方面提供了更大的灵活性。例如，可以定义延续工作——任务完成后应执行的操作。这可以根据任务是否成功来区分。还可以以层次结构组织任务。例如，父任务可以创建新的子任务。可选地，这可以创建依赖关系，因此取消父任务也会取消其子任务。

## 启动任务

要启动任务，可以使用 `TaskFactory` 或 `Task` 的构造函数和 `Start` 方法。`Task` 构造函数在创建任务时提供了更大的灵活性。

`TaskSamples` 的示例代码使用了以下命名空间：

## 命名空间

- System
- System.Linq
- System.Threading
- System.Threading.Tasks

启动任务时，可以创建 `Task` 类的实例，并使用 `Action` 或 `Action<object>` 委托（无参数或一个对象参数）分配应运行的代码。在以下示例中，定义了带有一个参数的方法：`TaskMethod`。该实现调用 `Log` 方法，将任务 ID 和线程 ID 写入控制台，以及线程是否来自线程池和是否为后台线程的信息。使用 `lock` 关键字和 `_oLogLock` 同步对象对向控制台写入多条消息进行同步。这样，可以并行调用 `Log`，且对控制台的多次写入不会互相交错。否则，标题可能由一个任务写入，而线程信息则由另一个任务跟进（代码文件 `TaskSamples/Program.cs`）：

```
public static void TaskMethod(object o)
{
    Log(o?.ToString());
}

private static object _oLogLock = new object();

private static void Log(string title)
{
    lock (_oLogLock)
    {
        Console.WriteLine(title);
        Console.WriteLine($"Task id: {Task.CurrentId?.ToString() ?? "no task"}, " +
            $"Thread: {Thread.CurrentThread.ManagedThreadId}");
        Console.WriteLine($"Is thread pool thread: " +
            $"{Thread.CurrentThread.IsThreadPoolThread}");
        Console.WriteLine($"Is background thread: " +
            $"{Thread.CurrentThread.IsBackground}");
        Console.WriteLine();
    }
}
```

以下部分介绍了启动新任务的不同方式。

## 使用线程池的任务

本节展示了多种启动使用线程池中线程的任务的方式。线程池提供一组后台线程。线程池自行管理线程，根据需要增加或减少池中的线程数量。池中的线程用于执行某些操作，之后返回到池中。

创建任务的第一种方式是使用实例化的 TaskFactory，将 TaskMethod 方法传递给 StartNew 方法，任务会立即启动。第二种方法是使用 Task 类的静态属性来访问 TaskFactory，并调用 StartNew 方法。这与第一个版本非常相似，都使用工厂，但对工厂创建的控制较少。第三种方法是使用 Task 类的构造函数。实例化任务对象时，任务不会立即运行，而是被赋予 Created 状态。然后通过调用 Task 类的 Start 方法启动任务。第四种方法是调用 Task 的 Run 方法，该方法会立即启动任务。Run 方法没有用于传递 Action<object> 委托的重载变体，但可以通过分配 Action 类型的 Lambda 表达式并在其实现中使用参数来轻松模拟此功能（代码文件 TaskSamples/Program.cs）：

```
public void TasksUsingThreadPool()
{
    var tf = new TaskFactory();
    Task t1 = tf.StartNew(TaskMethod, "using a task factory");
    Task t2 = Task.Factory.StartNew(TaskMethod, "factory via a task");
    var t3 = new Task(TaskMethod, "using a task constructor and Start");
    t3.Start();
    Task t4 = Task.Run( () => TaskMethod("using the Run method"));
}
```

这些变体返回的输出如下。所有这些版本都会创建一个新任务，并使用线程池中的线程：

```
using a task factory
Task Id: 1, Thread: 4
is pooled thread: True
is background thread: True
factory via a task
Task Id: 2, Thread: 3
is pooled thread: True
is background thread: True
using a task constructor and Start
Task Id: 3, thread: 5
is pooled thread: True
is background thread: True
using the run method
Task Id: 4, thread: 6
is pooled thread: True
is background thread: True
```

使用 Task 构造函数和 TaskFactory 的 StartNew 方法时，可以传递 TaskCreationOptions 枚举的值。使用此创建选项，可以更改任务的行为方式，如下一部分所示。

## 同步任务

任务不一定意味着使用线程池中的线程——也可以使用其他线程。任务还可以与调用线程相同的线程同步运行。以下代码片段使用 Task 类的 RunSynchronously 方法（代码文件 TaskSamples/Program.cs）：

```
private static void RunSynchronouslyTask()
{

