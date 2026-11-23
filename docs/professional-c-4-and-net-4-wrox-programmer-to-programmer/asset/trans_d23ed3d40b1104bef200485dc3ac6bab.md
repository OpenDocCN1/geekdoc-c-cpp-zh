

> 元组在第 6 章“数组和元组”中有说明。

在定义用于调用方法 `TaskWithResult` 的任务时，使用泛型类 `Task<TResult>`。泛型参数定义返回类型。通过构造函数，将方法传递给 `Func` 委托，第二个参数定义输入值。由于此任务需要在 `object` 参数中提供两个输入值，因此也会创建一个元组。接下来，启动任务。`Task` 实例 `t1` 的 `Result` 属性会阻塞并等待，直到任务完成。任务完成后，`Result` 属性包含来自任务的结果。

```csharp
var t1 = new Task<Tuple<int, int>>(TaskWithResult,
    Tuple.Create<int, int>(8, 3));
t1.Start();
Console.WriteLine(t1.Result);
t1.Wait();
Console.WriteLine("result from task: {0} {1}", t1.Result.Item1,
    t1.Result.Item2);
```

## 并行类

与 .NET 4 一起引入的另一种线程抽象是 `Parallel` 类。该类为并行 `for` 和 `foreach` 定义了静态方法。使用语言中定义的 `for` 和 `foreach`，循环由一个线程运行。`Parallel` 类为此任务使用多个任务，因此也使用多个线程。

虽然 `Parallel.For()` 和 `Parallel.ForEach()` 方法会多次调用同一方法，但 `Parallel.Invoke()` 允许并发调用不同的方法。

### 使用 Parallel.For 方法进行循环

`Parallel.For()` 方法类似于 C# `for` 循环语句，用于多次执行任务。使用 `Parallel.For()` 时，迭代会并行运行。迭代顺序未定义。

使用 `For()` 方法时，前两个参数定义循环的开始和结束。示例中的迭代范围是 0 到 9。第三个参数是一个 `Action<int>` 委托。整数参数是传递给委托引用的方法的循环迭代。`Parallel.For()` 的返回类型是结构 `ParallelLoopResult`，它提供关于循环是否完成的信息。

```csharp
ParallelLoopResult result =
    Parallel.For(0, 10, i =>
    {
        Console.WriteLine("0: task: {1}, thread: {2}", i,
            Task.CurrentId, Thread.CurrentThread.ManagedThreadId);
        Thread.Sleep(10);
    });
Console.WriteLine(result.IsCompleted);
```

代码片段 ParallelSamples/Program.cs

在 `Parallel.For()` 的主体中，索引、任务标识符和线程标识符会写入控制台。从输出可以看出，顺序不保证。该程序运行的顺序为 0-5-1-6-2...，使用了三个任务和三个线程。

```text
0, task: 1, thread: 1
5, task: 2, thread: 3
1, task: 1, thread: 4
6, task: 2, thread: 4
1, task: 2, thread: 3
2, task: 1, thread: 1
4, task: 3, thread: 4
7, task: 3, thread: 4
3, task: 1, thread: 1
8, task: 3, thread: 4
9, task: 3, thread: 4
True
```

你也可以提前中断 For() 方法。For() 方法的一个重载接受类型为 Action<int, ParallelLoopState> 的第三个参数。通过定义带有这些参数的方法，你可以通过调用 ParallelLoopState 的 Break() 或 Stop() 方法来影响循环的结果。

请记住，迭代顺序未定义。

```csharp
ParallelLoopResult result =
    Parallel.For(10, 40, (int i, ParallelLoopState pls) =>
    {
        Console.WriteLine("{0} task {1}", i, Task.CurrentId);
        Thread.Sleep(10);
        if (i > 15)
            pls.Break();
    });
Console.WriteLine("IsCompleted: {0}", result.IsCompleted);
Console.WriteLine("lowest break iteration: {0}", result.LowestBreakIteration);
```

此应用程序运行演示，当值高于 15 时迭代会中断，但其他任务可以同时运行，且其他值的任务也可以运行。借助 LowestBreakIteration 属性，你可以决定忽略其他任务的结果。

```text
10 task 1
25 task 2
11 task 1
12 task 3
13 task 2
14 task 1
16 task 3
15 task 3

Parallel.For() iteration: 16
lowest iteration: 16
```

Parallel.For() 可能使用多个线程来执行循环。如果需要在每个线程上执行初始化，可以使用 Parallel.For<TLocal>() 方法。For 方法的泛型版本接受——除了 from 和 to 值之外——三个委托参数。第一个参数的类型是 Func<TLocal>。由于此示例为 TLocal 使用字符串，因此该方法需要定义为 Func<string>，即返回字符串的方法。此方法仅为用于执行迭代的每个线程调用一次。

第二个委托参数定义主体的委托。在示例中，该参数的类型是 Func<int, ParallelLoopState, string, string>。第一个参数是循环迭代；第二个参数 ParallelLoopState 允许停止循环，如前所述。通过第三个参数，主体方法接收来自 init 方法返回的值。主体方法还需要返回与泛型参数定义的类型相同的值。

For() 方法的最后一个参数指定一个委托，Action<TLocal>；在示例中，接收一个字符串。此方法同样仅为每个线程调用一次；这是一个线程退出方法。

```csharp
Parallel.For<string>(0, 20,
    () =>
    {
        // invoked once for each thread
        Console.WriteLine("Init thread {0}, task {1}", Thread.CurrentThread.ManagedThreadId, Task.CurrentId);
        return Thread.CurrentThread.Name;
    },
    (int i, ParallelLoopState pls, string str) =>
    {
        // Invoked for each member
        Console.WriteLine("body 1 {0} i={1} thread {2} task {3}", i, str,
            Thread.CurrentThread.ManagedThreadId,
            Task.CurrentId);
        Thread.Sleep(10);
        return String.Format("{0} ({1})", i, str);
    },
    (str1) =>
    {
        // Final action on each thread
        Console.WriteLine("finally {0}", str1);
    });
```

此程序运行一次的结果如下：

```text
init thread 1, task 1
body 1 0 str1 1 thread 1 task 1
body 1 1 str1 1 0 thread 1 task 1
init thread 3, task 2
body 1 10 str1 13 thread 3 task 2
init thread 1, task 3
body 1 11 str1 14 thread 1 task 3
body 1 2 str1 1 1 thread 4 task 1
body 1 12 str1 1 1 thread 4 task 3
body 1 11 str1 1 10 thread 3 task 2
body 1 4 str1 1 1 3 thread 4 task 3
body 1 13 str1 1 1 4 thread 4 task 1
body 1 12 str1 1 1 1 thread 3 task 2
body 1 5 str1 1 1 4 thread 4 task 3
body 1 7 str1 1 1 6 thread 1 task 1
body 1 13 str1 1 1 7 thread 3 task 2
body 1 14 str1 1 1 8 thread 1 task 2
body 1 8 str1 1 1 13 thread 3 task 1
body 1 14 str1 1 1 13 thread 3 task 2
body 1 9 str1 1 1 8 thread 1 task 1
body 1 18 str1 1 1 17 thread 4 task 3
body 1 10 str1 1 1 18 thread 4 task 2
body 1 19 str1 1 1 18 thread 4 task 3
finally 1 9
body 1 16 str1 1 15 thread 3 task 2
Finally 1 19
Finally 1 16
```

### 使用 Parallel.ForEach 方法进行循环

Parallel.ForEach 以类似于 foreach 语句的方式遍历实现 IEnumerable 的集合，但以异步方式进行。同样，顺序不保证。

```csharp
string[] data = { "zero", "one", "two", "three", "four",
    "five", "six", "seven", "eight", "nine",
    "ten", "eleven", "twelve" };
```

```csharp
ParallelLoopResult result =
    Parallel.ForEach<string>(data, s =>
    {
        Console.WriteLine(s);
    });
```

如果需要中断循环，可以使用带有 ParallelLoopState 参数的 ForEach() 方法重载。可以以与之前看到的 For() 方法相同的方式执行此操作。ForEach() 方法的重载还可以用于访问索引器以获取迭代编号，如所示。

```csharp
Parallel.ForEach<string>(data,
    (s, pls, l) =>
    {
        Console.WriteLine("{0} {1}", s, l);
    });
```

### 使用 Parallel.Invoke 方法调用多个方法

如果多个任务应并行运行，可以使用 Parallel.Invoke() 方法。Parallel.Invoke() 允许传递一个操作委托数组，你可以在其中分配应运行的方法。示例代码传递 Foo 和 Bar 方法以供并行调用。

```csharp
static void ParallelInvoke()
{
    Parallel.Invoke(Foo, Bar);
}

static void Foo()
{
    Console.WriteLine("foo");
}

static void Bar()
{
    Console.WriteLine("bar");
}
```

代码片段 ParallelSamples/Program.cs

## 取消框架

.NET 4 包含一个新的取消框架，以允许以标准方式取消长时间运行的任务。每个阻塞调用都应支持此机制。当然，截至目前，并非每个阻塞调用都实现了这项新技术，但越来越多的调用正在这样做。已经提供此机制的技术包括任务、并发集合类、Parallel LINQ 以及多个同步机制。

取消框架基于协作行为；它不是强制性的。长时间运行的任务会检查是否已取消并返回控制权。

支持取消的方法接受 CancellationToken 参数。该类定义 IsCancellationRequested 属性，长时间运行的操作可以检查该属性以确定是否应中止。长时间运行的操作检查取消的其他方式包括使用在令牌取消时会发出信号的 WaitHandle 属性，或使用 Register() 方法。Register() 方法接受类型为 Action 和 ICancelableOperation 的参数。当令牌取消时，Action 委托引用的方法会被调用。这与 ICancelableOperation 类似，其中实现此接口的对象的 Cancel() 方法在取消完成时被调用。

### Parallel.For 的取消

让我们从使用 Parallel.For() 方法的简单示例开始。Parallel 类为 For() 方法提供重载，你可以在其中传递 ParallelOptions 类型的参数。使用 ParallelOptions，可以传递 CancellationToken。CancellationToken 是生成的

