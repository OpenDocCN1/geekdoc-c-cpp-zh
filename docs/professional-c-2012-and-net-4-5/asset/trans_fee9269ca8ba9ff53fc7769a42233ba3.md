

启动任务时，可以创建 `Task` 类的实例，并使用 `Action` 或 `Action<object>` 委托分配要运行的代码，该委托可以没有参数，也可以有一个对象参数。在以下示例中，定义了一个带有一个参数的方法。在实现中，将任务 ID 和线程 ID 写入控制台，以及线程是否来自线程池和线程是否为后台线程的信息。通过使用 `lock` 关键字和 `taskMethodLock` 同步对象，对向控制台写入多条消息进行同步。这样，可以并行调用 `TaskMethod`，且多次向控制台写入不会互相交错。否则，文本可能由一个任务写入，而线程信息则由另一个任务跟随（代码文件 `TaskSamples/Program.cs`）：

```
static object taskMethodLock = new object();
static void TaskMethod(object title)
{
    lock (taskMethodLock)
    {
        Console.WriteLine(title);
        Console.WriteLine("Task id: {0}, thread: {1}",
            Task.CurrentId ?? "?", Thread.CurrentThread.ManagedThreadId,
            Thread.CurrentThread.IsThreadPoolThread ?
            "pool thread" : "not pool thread");
        Console.WriteLine("Is pooled thread: {0}",
            Thread.CurrentThread.IsBackground);
        Console.WriteLine("Is background thread: {0}",
            Thread.CurrentThread.IsBackground);
        Console.WriteLine();
    }
}
```

以下各节描述了启动新任务的不同方式。

## 使用线程池的任务

本节展示了启动使用线程池中线程的任务的不同方式。线程池提供一组后台线程，并在“线程池”一节中详细讨论。目前，有用的是知道线程池自行管理线程，根据需要增加或减少池内的线程数量。池中的线程用于执行某些操作，之后返回到池中。

创建任务的第一种方式是使用实例化的 TaskFactory，将 TaskMethod 方法传递给 StartNew 方法，任务会立即启动。第二种方法使用 Task 类的静态工厂属性来访问 TaskFactory，并调用 StartNew 方法。这与第一个版本非常相似，因为都使用了工厂，但对工厂创建的控制较少。第三种方法使用 Task 类的构造函数。实例化 Task 对象时，任务不会立即运行。相反，它被赋予 Created 状态。然后通过调用任务类的 Start 方法启动任务。第四种方法是 .NET 4.5 中的新方法，它调用 Action<object> 委托的 Run 方法，但容易被忽略，因为它有一个重载变体可以传递 Action<object> 委托，但通过分配 Action 类型的 Lambda 表达式并在其实现中使用参数，也容易被忽略。

```
static void TasksUsingThreadPool()
{
    var tf = new TaskFactory();
    Task t1 = tf.StartNew(TaskMethod, "using a task factory");
    Task t2 = Task.Factory.StartNew(TaskMethod, "factory via a task");
    var t3 = new Task(TaskMethod, "using a task constructor and Start");
    t3.Start();

    Task t4 = Task.Run(() => TaskMethod("using the Run method"));
}
```

这些变体返回的输出如下。所有这些版本都创建一个新任务，并使用线程池中的线程：

使用任务工厂
任务 ID: 1, 线程: 6
是池线程: True
是后台线程: True

通过任务的工厂
任务 ID: 2, 线程: 4
是池线程: True
是后台线程: True

使用 Run 方法
任务 ID: 3, 线程: 5
是池线程: True
是后台线程: True

使用任务构造函数和 Start
任务 ID: 4, 线程: 3
是池线程: True
是后台线程: True

使用 Task 类的构造函数和 TaskFactory 的 StartNew 方法时，可以传递 TaskCreationOptions 枚举的值。使用此创建选项可以更改任务的行为方式，如下一节所示。

## 同步任务

任务不一定意味着使用线程池中的线程——也可以使用其他线程。任务也可以同步运行，与调用线程相同。以下代码片段使用 Task 类的 RunSynchronously 方法：

```
private static void RunSynchronousTask()
{
    TaskMethod("just the main thread");
    var t = new Task(TaskMethod, "run sync");
    t.RunSynchronously();
}
```

在此处，TaskMethod 首先直接从主线程调用，然后再从新创建的 Task 中调用。从以下控制台输出可以看出，主线程没有任务 ID，它是前台线程，且不是池线程。调用 RunSynchronously 方法使用与调用线程完全相同的线程，但如果之前未创建任务，则会创建一个任务：

仅主线程
任务 ID: 无任务, 线程: 1
是池线程: False
是后台线程: False

运行同步
任务 ID: 1, 线程: 1
是池线程: False
是后台线程: False

## 使用单独线程的任务

如果任务的代码需要运行较长时间，应使用 TaskCreationOptions.LongRunning 指示任务调度程序创建新线程，而不是使用线程池中的线程。这样，线程无需由线程池管理。当从线程池获取任务时，任务调度程序可以决定等待已运行的任务完成并使用该线程，而不是使用池创建新线程。对于长时间运行的线程，任务调度程序立即知道等待该线程没有意义。以下代码片段创建一个长时间运行的任务：

```
private static void LongRunningTask()
{
    var t1 = new Task(TaskMethod, "long running",
        TaskCreationOptions.LongRunning);
    t1.Start();
}
```

确实，使用 TaskCreationOptions.LongRunning 选项时，不会使用线程池中的线程。相反，会创建一个新线程：

长时间运行
任务 ID: 1, 线程: 3
是池线程: False
是后台线程: True

## Future—任务结果

任务完成后，可以将一些有状态的信息写入共享对象。此类共享对象必须是线程安全的。另一种选择是使用返回结果的任务。此类任务也称为 future，因为它会在未来返回结果。在任务并行库 (TPL) 的早期版本中，该类也名为 Future。现在它是 Task 类的泛型版本。使用此类可以定义任务返回的结果类型。

由任务调用以返回结果的方法可以声明为任何返回类型。以下示例方法 TaskWithResult 借助 Tuple 返回两个 int 值。该方法的输入可以是 void 或 object 类型，如下所示（代码文件 TaskWithResult/Program.cs）：

```
static Tuple<int, int> TaskWithResult(object division)
{
    Tuple<int, int> div = (Tuple<int, int>)division;
    int result = div.Item1 / div.Item2;
    int reminder = div.Item1 % div.Item2;
    Console.WriteLine("Task creates a result...");
    return Tuple.Create<int, int>(result, reminder);
}
```

> 注意 元组在第 6 章“数组和元组”中解释。

在定义用于调用 TaskWithResult 方法的任务时，使用泛型类 Task<TResult>。泛型参数定义返回类型。使用构造函数时，将方法传递给 Func 委托，第二个参数定义输入值。由于此任务需要在对象参数中传入两个输入值，因此也会创建一个元组。接下来，启动任务。任务实例 t1 的 Result 属性会阻塞并等待，直到任务完成。任务完成后，Result 属性包含任务的结果：

