

## 第 27 章 快速参考

| 要 | 执行此操作 |
| --- | --- |
| 创建任务并运行它 | 要么使用 `TaskFactory` 对象的 `StartNew` 方法在单个步骤中创建并运行任务：
`Task task = taskFactory.StartNew(doWork);`
...
`private void doWork()`
`{`
`    // The task runs this code when it is started`
`    ...`
`}`
或者创建一个引用要运行的方法的新 `Task` 对象并调用 `Start` 方法：
`Task task = new Task(doWork);`
`task.Start();` |
| 等待任务完成 | 调用 `Task` 对象的 `Wait` 方法：
`Task task = ...;`
`...`
`task.Wait();` |
| 等待多个任务完成 | 调用 `Task` 类的静态 `WaitAll` 方法，并指定要等待的任务：
`Task task1 = ...;`
`Task task2 = ...;`
`Task task3 = ...;`
`Task task4 = ...;`
`...`
`Task.WaitAll(task1, task2, task3, task4);` |
| 当任务完成时，指定在新任务中运行的方法 | 调用任务的 `ContinueWith` 方法，并将方法指定为延续：
`Task task = new Task(doWork);`
`task.ContinueWith(doMoreWork);`
`TaskContinuationOptions.NotOnFaulted);` |
| 从任务返回值 | 使用 `Task<TResult>` 对象运行方法，其中类型参数 `T` 指定方法返回值的类型。使用任务的 `Result` 属性等待任务完成并返回值：
`Task<int> calculateValueTask = new Task<int>(() =>`
`calculateValue(...));`
`calculateValueTask.Start(); // Invoke the calculateValue method`
`...`
`int calculatedData = calculateValueTask.Result; // Block until`
`calculateValueTask completes` |
| 使用并行任务执行循环迭代和语句序列 | 使用 Parallel.For 和 Parallel.ForEach 方法通过任务执行循环迭代：
Parallel.For(0, 100, performLoopProcessing);
...
private void performLoopProcessing(int x)
{
    // Perform loop processing
}
使用 Parallel.Invoke 方法通过单独的任务执行并发方法调用：
Parallel.Invoke(
    doWork,
    doMoreWork,
    doYetMoreWork
); |
| 处理一个或多个任务引发的异常 | 捕获 AggregateException 异常。使用 Handle 方法指定可以处理 AggregateException 对象中每个异常的方法。如果异常处理方法处理了异常，则返回 true；否则，返回 false。
try
{
    Task task = Task.Factory.StartNew(...);
    ...
}
catch (AggregateException ae)
{
    ae.Handle(new Func<Exception, bool>(handleException));
    ...
}
private bool handleException(Exception e)
{
    if (e is TaskCanceledException)
    {
        ...
        return true;
    }
    else
    {
        return false;
    }
} |
| 在任务中支持取消 | 通过创建 CancellationTokenSource 对象并在任务运行的方法中使用 CancellationToken 参数来实现协作式取消。在任务方法中，调用 CancellationToken 参数的 ThrowIfCancellationRequested 方法以引发 OperationCanceledException 异常并终止任务：

private void generateGraphData(..., CancellationToken token)
{
    ...
    token.ThrowIfCancellationRequested();
    ...
} |

## 第 28 章

## 执行并行数据访问

完成本章后，您将能够：

- 使用 PLINQ 并行化耗时的 LINQ 查询。
- 使用并行并发集合类以线程安全的方式维护数据集合。
- 使用并行同步原语协调并发任务操作的数据访问。

在第 27 章“任务并行库简介”中，您了解了如何利用 .NET Framework 的新功能并行执行操作。早期章节还向您展示了如何使用语言集成查询 (LINQ) 以声明方式访问数据。典型的 LINQ 查询生成可枚举的结果集，您可以串行遍历此集以检索数据。如果用于生成结果集的数据源很大，运行 LINQ 查询可能需要很长时间。许多面临查询优化问题的数据库管理系统通过使用算法来解决此问题，这些算法将识别查询数据的过程分解为一系列任务，然后并行运行这些任务，并在任务完成后合并结果以生成最终结果集。任务并行库 (TPL) 的设计者决定为 LINQ 提供类似的设施，结果就是并行 LINQ，即 PLINQ。您将在本章前半部分学习 PLINQ。

但是，PLINQ 并不总是应用程序最合适的技术。如果您手动创建自己的任务，则需要确保运行任务的并发线程正确协调其活动。TPL 提供了使您能够等待任务完成的方法，您可以使用这些方法在非常粗糙的级别上协调任务。但请考虑如果两个任务尝试访问和修改相同数据会发生什么。如果两个任务同时运行，它们的重叠操作可能会损坏数据。这种情况可能导致难以纠正的错误，主要是因为它们的不可预测性。自版本 1.0 起，Microsoft .NET Framework 就提供了可用于锁定数据和协调线程的原语，但要有效地使用它们，您必须很好地了解线程交互的方式。TPL 包含这些原语的一些变体，并包括可以跨任务同步数据访问的专用集合类。这些类隐藏了协调数据访问所涉及的大部分复杂性。您将在本章后半部分了解如何使用其中一些新的同步原语和集合类。

## 使用 PLINQ 并行化声明式数据访问

在早期章节中，您了解了 LINQ 从可枚举数据结构检索数据有多么强大。在 .NET Framework 4.0 中，LINQ 已使用 TPL 的一部分技术进行了扩展，以帮助您提高性能并并行化某些查询操作。这些扩展就是 PLINQ。

PLINQ 通过将数据集划分为分区，然后使用任务并行检索每个分区中与查询指定的条件匹配的数据来工作。每个分区检索到的结果在任务完成后合并为单个可枚举结果集。PLINQ 适用于涉及大量元素的数据集的场景，或者如果指定的匹配数据条件涉及复杂且昂贵的操作。

PLINQ 的主要目标是尽可能非侵入式。如果您有大量现有的 LINQ 查询，您不希望必须修改代码才能使它们与最新版本的 .NET Framework 一起运行。为实现此目标，.NET Framework 包含可与可枚举对象一起使用的扩展方法 AsParallel。AsParallel 方法返回一个 ParallelQuery 对象，其行为与原始可枚举对象类似，只不过它为许多 LINQ 运算符（例如 join 和 where）提供了并行实现。这些新的 LINQ 运算符实现基于 TPL，并使用各种算法尽可能并行运行 LINQ 查询的部分内容。

与平行计算世界中的往常一样，AsParallel 方法并非魔法。您无法保证代码会加速；这完全取决于您的 LINQ 查询的性质以及它们执行的任务是否适合并行化。要了解 PLINQ 的工作原理及其有用的情况，查看一些示例会有所帮助。以下部分中的练习演示了一对简单的场景。

## 使用 PLINQ 在遍历集合时提高性能

第一个场景很简单。考虑一个遍历集合并基于处理器密集型计算从集合中检索元素的 LINQ 查询。只要计算是独立的，这种形式的查询就可以从并行执行中受益。集合中的元素可以分为若干个分区；确切数量取决于计算机的当前负载和可用 CPU 的数量。每个分区中的元素可以由单独的线程处理。当所有分区都已处理完毕时，可以合并结果。任何支持通过索引访问元素的集合（例如数组或实现 IList<T> 接口的集合）都可以以这种方式管理。

