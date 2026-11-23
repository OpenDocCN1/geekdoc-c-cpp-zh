Punc<TLocal>. Because the example here uses a string for TLocal, the method needs to be defined as Func<string>, a method returning a string. This method is invoked only once for each thread that is used to do the iterations.

The second delegate parameter defines the delegate for the body. In the example, the parameter is of type Punc<int, ParallelLoopState, string, string, string>. The first parameter is the loop iteration; the second parameter, ParallelLoopState, enables stopping the loop, as shown earlier. With the third parameter, the body method receives the value that is returned from the init method. The body method also needs to return a value of the type that was defined with the generic For parameter.

The last parameter of the For method specifies a delegate, Action<TLocal>, in the example, a string is received. This method, a thread exit method, is called only once for each thread (code file ParallelSamples/Program.cs :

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

The result of running this program once is shown here:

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
```