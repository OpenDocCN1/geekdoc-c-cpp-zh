
> Tuples are explained in Chapter 6, “Arrays and Tuples.”

When defining a task to invoke the method `TaskWithResult`, the generic class `Task<TResult>` is used. The generic parameter defines the return type. With the constructor, the method is passed to the `Func` delegate, and the second parameter defines the input value. Because this task needs two input values in the `object` parameter, a tuple is created as well. Next, the task is started. The `Result` property of the `Task` instance `t1` blocks and waits until the task is completed. Upon task completion, the `Result` property contains the result from the task.

```csharp
var t1 = new Task<Tuple<int, int>>(TaskWithResult,
    Tuple.Create<int, int>(8, 3));
t1.Start();
Console.WriteLine(t1.Result);
t1.Wait();
Console.WriteLine("result from task: {0} {1}", t1.Result.Item1,
    t1.Result.Item2);
```

## PARALLEL CLASS

Another abstraction of threads that is new with .NET 4 is the `Parallel` class. This class defines static methods for a parallel `for` and `foreach`. With the language defined for `for` and `foreach`, the loop is run from one thread. The `Parallel` class uses multiple tasks and, thus, multiple threads for this job.

While the `Parallel.For()` and `Parallel.ForEach()` methods invoke the same method several times, `Parallel.Invoke()` allows invoking different methods concurrently.

### Looping with the Parallel.For Method

The `Parallel.For()` method is similar to the C# `for` loop statement to do a task a number of times. With the `Parallel.For()`, the iterations run in parallel. The order of iteration is not defined.

With the `For()` method, the first two parameters define the start and end of the loop. The sample has the iterations from 0 to 9. The third parameter is an `Action<int>` delegate. The integer parameter is the iteration of the loop that is passed to the method referenced by the delegate. The return type of `Parallel.For()` is the struct `ParallelLoopResult`, which provides information about if the loop is completed.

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

code snippet ParallelSamples/Program.cs

In the body of the `Parallel.For()`, the index, task identifier, and thread identifier are written to the console. As you can see from this output, the order is not guaranteed. This run of the program had the order 0-5-1-6-2... with three tasks and three threads.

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

You can also break the For() method early. A method overload of the For() method accepts a third parameter of type Action<int, ParallelLoopState>. By defining a method with these parameters, you can influence the outcome of the loop by invoking the Break() or Stop() methods of the ParallelLoopState.

Remember, the order of iterations is not defined.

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

This run of the application demonstrates that the iteration breaks up with a value higher than 15, but other tasks can simultaneously run and tasks with other values can run. With the help of the LowestBreakIteration property, you can decide to ignore results from other tasks.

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

Parallel.For() might use several threads to do the loops. If you need an initialization that should be done with every thread, you can use the Parallel.For<TLocal>() method. The generic version of the For method accepts — besides the from and to values — three delegate parameters. The first parameter is of type Func<TLocal>. Because the example here uses a string for TLocal, the method needs to be defined as Func<string>, a method returning a string. This method is invoked only once for each thread that is used to do the iterations.

The second delegate parameter defines the delegate for the body. In the example, the parameter is of type Func<int, ParallelLoopState, string, string>. The first parameter is the loop iteration; the second parameter, ParallelLoopState, allows for stopping the loop, as you saw earlier. With the third parameter, the body method receives the value that is returned from the init method. The body method also needs to return a value of the type that was defined with the generic parameter.

The last parameter of the For() method specifies a delegate, Action<TLocal>; in the example, a string is received. This method again is called only once for each thread; this is a thread exit method.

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

The result of one time running this program is shown here:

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

### Looping with the Parallel.ForEach Method

Parallel.ForEach iterates through a collection implementing IEnumerable in a way similar to the foreach statement, but in an asynchronous manner. Again, the order is not guaranteed.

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

If you need to break up the loop, you can use an overload of the ForEach() method with a ParallelLoopState parameter. You can do this in the same way as with the For() method you saw earlier. An overload of the ForEach() method can also be used to access an indexer to get the iteration number as shown.

```csharp
Parallel.ForEach<string>(data,
    (s, pls, l) =>
    {
        Console.WriteLine("{0} {1}", s, l);
    });
```

### Invoking Multiple Methods with the Parallel.Invoke Method

If multiple tasks should run in parallel, you can use the Parallel.Invoke() method. Parallel.Invoke() allows the passing of an array of action delegates, where you can assign methods that should run. The sample code passes the Foo and Bar methods to be invoked in parallel.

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

code snippet ParallelSamples/Program.cs

## CANCELLATION FRAMEWORK

.NET 4 includes a new cancellation framework to allow the canceling of long-running tasks in a standard manner. Every blocking call should support this mechanism. As of today, of course, not every blocking call implements this new technology, but more and more are doing so. Among the technologies that offer this mechanism already are tasks, concurrent collection classes, and Parallel LINQ, as well as several synchronization mechanisms.

The cancellation framework is based on cooperative behavior; it is not forceful. A long-running task checks if it is canceled and returns control.

A method that supports cancellation accepts a CancellationToken parameter. This class defines the property IsCancellationRequested, where a long operation can check if it should abort. Other ways for a long operation to check for cancellation are to use a WaitHandle property that is signaled when the token is canceled, or to use the Register() method. The Register() method accepts parameters of type Action and ICancelableOperation. The method that is referenced by the Action delegate is invoked when the token is canceled. This is similar to the ICancelableOperation, where the Cancel() method of an object implementing this interface is invoked when the cancellation is done.

### Cancellation of Parallel.For

Let's start with a simple example using the Parallel.For() method. The Parallel class provides overloads for the For() method, where you can pass parameter of type ParallelOptions. With the ParallelOptions, you can pass a CancellationToken. The CancellationToken is generated
