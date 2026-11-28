
To wait for this clean up to complete, the calling thread should call the Join method after calling the Abort method:

```csharp
thread.Abort();
thread.Join();
```

After the catch (or finally) block in the thread delegate completes, the ThreadAbortException exception will be rethrown, preventing any code after that block to be executed.

To prevent that, the Thread.ResetAbort method can be called in the catch or finally block.

However, this should only be done when you also own the code that created the thread. Otherwise, the caller won't expect the execution of the thread to continue after the Abort method was called. A following call to the Join method might therefore block for an unexpectedly long time.

## Q62. What abstractions for Multithreaded programming are provided by the .NET framework?

.NET Framework 4 introduced the Task Parallel Library (TPL) as the preferred set of APIs for writing multithreaded code.

To run a piece of code in the background, you need to wrap it into a task:

```csharp
var backgroundTask = Task.Run(() => DoComplexCalculation(42));
// do other work
var result = backgroundTask.Result;
```

The Task.Run method accepts a Func<T> if that code needs to return a result, or an Action if it doesn't return any result.

Of course, in both cases you can use a lambda, just as I did in the example above. This allowed me to invoke the long running method with a parameter.

A thread from the thread pool will process the task. The CLR (Common Language Runtime) includes a default scheduler that takes care of queuing and executing the tasks using threads from the thread pool. Instead of the default scheduler, you can implement your own scheduling algorithm by deriving from the TaskScheduler class and using it. This topic is beyond the scope of this book.

Having the task scheduled to run on a thread from the thread pool takes away direct control over the executing thread. The task scheduler's heuristics will in most cases achieve better performance than manual management of threads would. The scheduler is designed to adapt to the current executing environment and tailor the number of threads in the pool to the available resources.

In the sample we just saw, I accessed the Result property to use the result of the code running in the background thread, in the calling thread. For tasks that do not return a result, I could instead call the Wait method to wait for the background code to complete. Both approaches will block the calling method until the background task completes.

For local processing of collections, the LINQ API provides a simple abstraction for distributing the work over multiple threads. It is called Parallel LINQ (PLINQ). Using it is as simple as just calling the AsParallel method on the data source (which implements the IEnumerable interface):

```csharp
var query = list.AsParallel()
.Select(item => DoComplexCalculation(item));
```

The above code will produce the same result as the version without the AsParallel method call:

```csharp
var query = list.Select(item => DoComplexCalculation(item));
```

However, instead of processing the items sequentially, it will partition the data in the background and distribute the load over multiple threads running on separate CPU cores. Mostly, no additional changes to the original LINQ code are required because the AsParallel method returns an instance of ParallelQuery<T> for which the same LINQ extension methods are available, as available for the IEnumerable<T> and IQueryable<T> interfaces.

The effect of PLINQ will depend on the workload. The more computationally expensive the processing is, the larger the benefit of running it in parallel. Of course, performance also depends on the number of CPU cores. By default, PLINQ tries to use all the cores, but this can be configured programmatically:

```csharp
var query = list.AsParallel().WithDegreeOfParallelism(2)
    .Select(item => DoComplexCalculation(item));
```

The PLINQ implementation assumes that calculations for individual items are independent. If that's not true, the result of the query might not be correct. This of course also means that no shared resources should be accessed in these calculations. If they are, they must be protected using standard locking mechanisms (e.g. the lock statement) which will probably negate most of the benefits of using PLINQ.

Even when the processing code adheres to these assumptions, the result might be different because of the parallel processing with PLINQ. By default, PLINQ will not preserve the order of the items processed. This not only means that the order of items will be different in the result, but also that in certain cases, the result itself could be different, e.g. when using the Take method to limit the number of items in the result:

```csharp
var query = list.AsParallel()
    .Select(item => DoComplexCalculation(item))
    .Take(10);
```

With sequential LINQ, the order of items in the source list would be preserved. The result would consist of the first 10 items in the source list processed by the DoComplexCalculation method. Because PLINQ doesn't preserve the order, there's no guarantee that the above query will return the same 10 items. It will return the 10 items from the source list which will be processed first, in the order they were processed.

When the order of items is important, this can be communicated to PLINQ with the AsOrdered method:

```csharp
var query = list.AsParallel().AsOrdered()
    .Select(item => DoComplexCalculation(item))
    .Take(10);
```

The query will now return the same result as sequential processing with LINQ would. It will have a negative impact on the performance though. Therefore, the AsOrdered method should only be used when order is important.

## Q63. What is the recommended Asynchronous Pattern in .NET?

Since version 4, the recommended pattern for asynchronous programming in the .NET framework is task-based asynchronous programming (TAP).

As the name implies, it is based on the Task class introduced with the Task Parallel Library (TPL). A task represents an operation running in the background (either asynchronously or on a different thread):

```csharp
var backgroundTask = Task.Run(() => DoComplexCalculation(42));
```

By invoking the Wait method or accessing the Result property on the Task class, the invoking thread can wait for a task:

```csharp
var result = backgroundTask.Result;
```

However, this will block the invoking thread in the meantime.

Since C# 5 (and .NET framework 4.5), the await keyword is a better alternative:

```csharp
var result = await backgroundTask;
```

The execution of the code following the await call will still continue only after the awaited task completes, but the thread won't idle until that happens. Instead, it will be released to do other work. Once the awaited task completes, the code after it will continue to be executed.

The TPL provides helper methods for orchestrating tasks. The simplest one of them is the ContinueWith method. When used, asynchronous execution can continue with another method passed in as a delegate:

```csharp
var compositeTask = Task.Run(() => DoComplexCalculation(42))
.ContinueWith(previous => DoAnotherComplexCalculation(previous.Result));
```

The same can be achieved in a more readable way, using the await keyword:

```csharp
var intermediateResult = await Task.Run(() =>
DoComplexCalculation(42));
var result = DoAnotherComplexCalculation(intermediateResult);
```

There is an important difference in behavior, though.

The line of code after the awaited task will be executed only if that task completed successfully. The delegate of the ContinueWith method will be executed even if the task ends prematurely as canceled or faulted because of an exception. Some overloads of the ContinueWith method accept an additional parameter specifying under which conditions the continuation should run:

```csharp
var initialTask = Task.Run(() => DoComplexCalculation(42));
var successfulContinuation = initialTask.ContinueWith(previous =>
DoAnotherComplexCalculation(previous.Result),
TaskContinuationOptions.OnlyOnRanToCompletion);
var failedContinuation = initialTask.ContinueWith(previous =>
HandleError(previous.Exception), TaskContinuationOptions.OnlyOnFaulted);
var canceledContinuation = initialTask.ContinueWith(previous =>
HandleCancelation(), TaskContinuationOptions.OnlyOnCanceled);
```
