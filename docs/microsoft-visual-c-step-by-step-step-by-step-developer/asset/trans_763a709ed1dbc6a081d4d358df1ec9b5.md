

在您的应用程序中，可以捕获 AggregateException 异常，然后遍历此集合并执行任何必要的处理。

为帮助您，AggregateException 类提供了 Handle 方法。Handle 方法接受一个 Func<Exception, bool> 委托，该委托引用一个以 Exception 对象为参数并返回布尔值的方法。当您调用 Handle 时，引用的方法会针对 AggregateException 对象集合中的每个异常运行。引用的方法可以检查异常并采取适当操作。如果引用的方法处理了异常，则应返回 true。否则，应返回 false。当 Handle 方法完成时，任何未处理的异常将被捆绑到一个新的 AggregateException 异常中，并抛出该异常。随后的外部异常处理程序可以捕获此异常并对其进行处理。

以下代码片段展示了一个可以注册到 AggregateException 异常处理程序的方法示例。如果检测到 DivideByZeroException 异常，此方法仅显示消息 "Division by zero occurred"；如果发生 IndexOutOfRangeException 异常，则显示消息 "Array index out of bounds"。任何其他异常均保持未处理状态。

```
private bool handleException(Exception e)
{
    if (e is DivideByZeroException)
    {
        displayErrorMessage("Division by zero occurred");
        return true;
    }
    if (e is IndexOutOfRangeException)
    {
        displayErrorMessage("Array index out of bounds");
        return true;
    }
    return false;
}
```

当您使用 Task 等待方法之一时，可以捕获 AggregateException 异常并注册 handleException 方法，如下所示：

```
try
{
    Task first = Task.Run(...);
    Task second = Task.Run(...);
    Task.WaitAll(first, second);
}
catch (AggregateException ae)
{
    ae.Handle(handleException);
}
```

如果任何任务生成 DivideByZeroException 或 IndexOutOfRangeException 异常，handleException 方法将显示适当消息并将异常确认为已处理。任何其他异常均被归类为未处理，并将以常规方式从 AggregateException 异常处理程序中传播出去。

## 将延续与已取消和出错的任务配合使用

如果在任务被取消或引发未处理异常时必须执行额外工作，可以使用 ContinueWith 方法并指定适当的 TaskContinuationOptions 值。例如，以下代码创建一个运行 doWork 方法的任务。如果任务被取消，ContinueWith 方法指定应创建并运行另一个任务来执行 doCancellationWork 方法。该方法可以执行一些简单的日志记录或清理工作。如果任务未被取消，则延续不会运行。

```
Task task = new Task(doWork);
task.ContinueWith(doCancellationWork, TaskContinuationOptions.OnlyOnCanceled);
task.Start();
...
private void doWork()
{
    // The task runs this code when it is started
    ...
}
...
private void doCancellationWork(Task task)
{
    // The task runs this code when doWork completes
    ...
}
```

同样，您可以指定 TaskContinuationOptions.OnlyOnFaulted 值，以指定在任务运行的原始方法引发未处理异常时运行的延续。

## 摘要

- 如果要继续下一章，请保持 Visual Studio 2022 运行并转到第 24 章。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果看到保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行操作 |
| :--- | :--- |
| 创建任务并运行它 | 使用 Task 类的静态 Run 方法在单个步骤中创建并运行任务。例如：Task task = Task.Run(() => doWork()); private void doWork() { ... // The task runs this code when it is started } 或者，创建一个引用要运行方法的新 Task 对象并调用 Start 方法。例如：Task task = new Task(doWork); Task.Start(); |
| 等待任务完成 | 调用 Task 对象的 Wait() 方法。例如：... Task.Wait(); 或者使用 await 运算符（仅在异步方法中）。例如：await task; |
| 等待多个任务完成 | 调用 Task 类的静态 WaitAll 方法，并指定要等待的任务。例如：Task task1 = ...; Task task2 = ...; Task task3 = ...; Task task4 = ...; Task.WaitAll(task1, task2, task3, task4); |
| 指定在任务完成时在新任务中运行的方法 | 调用任务的 ContinueWith 方法并将方法指定为延续。例如：Task task = new Task(doWork); task.ContinueWith(doMoreWork, TaskContinuationOptions.NotOnFaulted); |
| 使用并行任务执行循环迭代和语句序列 | 使用 Parallel.For 和 Parallel.ForEach 方法通过任务执行循环迭代。例如：Parallel.For(0, 100, performLoopProcessing); ... private void performLoopProcessing(int x) { // Perform loop processing } 或者使用 Parallel.Invoke 方法通过单独的任务执行并发方法调用。例如：Parallel.Invoke( doWork, doMoreWork, doYetMoreWork ); |
| 处理一个或多个任务引发的异常 | 捕获 AggregateException 异常。使用 Handle 方法指定可以处理 AggregateException 对象中每个异常的方法。如果异常处理方法处理了异常，则返回 true；否则，返回 false。例如：try { Task task = Task.Run(...); task.Wait(); ... } catch (AggregateException ae) { ae.Handle(handleException); ... } private bool handleException(Exception e) { if (e is TaskCanceledException) { ... return true; } else { return false; } } |
| 在任务中启用取消 | 通过创建 CancellationTokenSource 对象并在任务运行的方法中使用 CancellationToken 参数来实现协作式取消。在任务方法中，调用 CancellationToken 参数的 ThrowIfCancellationRequested 方法以抛出 OperationCanceledException 异常并终止任务。例如：private void generateGraphData(..., CancellationToken token) { ... token.ThrowIfCancellationRequested(); ... } |

## 通过执行异步操作来改善响应时间

完成本章后，您将能够：

- 定义并使用异步方法，以改善执行长时间运行和 I/O 密集型操作的应用程序的交互式响应时间。
- 解释如何通过并行化来减少执行复杂 LINQ 查询所需的时间。
- 使用并发集合类在并行任务之间安全地共享数据。

第 23 章“使用任务提高吞吐量”演示了如何使用 Task 类并行执行操作并提高计算密集型应用程序的吞吐量。但是，尽管最大化应用程序可用的处理能力可以使其运行得更快，但响应能力也很重要。请记住，Windows 用户界面使用单个执行线程运行，但用户期望应用程序在选择窗体上的按钮时做出响应——即使应用程序当前正在执行大型复杂计算。此外，即使任务不是计算密集型，也可能需要相当长的时间才能运行——例如，I/O 密集型任务正在等待从远程网站通过网络接收信息——而在等待可能需要不确定时间才能发生的事件时阻止用户交互显然不是良好的设计实践。解决这两个问题的方案相同：异步执行任务，并让用户界面线程空闲以处理用户交互。

响应时间问题不仅限于用户界面。例如，第 21 章“使用查询表达式查询内存中数据”展示了如何使用语言集成查询 (LINQ) 以声明方式访问内存中保存的数据。典型的 LINQ 查询生成可枚举的结果集，您可以串行遍历此集合以检索数据。如果用于生成结果集的数据源很大，运行 LINQ 查询可能需要很长时间。许多面临查询优化问题的数据库管理系统通过使用算法来解决此问题，这些算法将识别查询数据的过程分解为一系列任务。然后它们并行运行这些任务，并在任务完成时合并结果以生成完整的结果集。.NET 的设计者决定为 LINQ 提供类似的设施，结果就是并行 LINQ (PLINQ)。您将在本章第二部分学习 PLINQ。

