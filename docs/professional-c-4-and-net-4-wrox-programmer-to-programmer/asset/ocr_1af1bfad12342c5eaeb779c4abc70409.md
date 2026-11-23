If you need to break up the loop, you can use an overload of the ForEach() method with a ParallelLoopState parameter. You can do this in the same way as with the For() method you saw earlier. An overload of the ForEach() method can also be used to access an indexer to get the iteration number as shown.

```
Parallel.ForEach<string>(data,
    (s, pla, l) =>
    {
        Console.WriteLine("{0} {1}", s, l);
    });
```

# Invoking Multiple Methods with the Parallel.Invoke Method

If multiple tasks should run in parallel, you can use the Parallel.Invoke() method. Parallel.Invoke() allows the passing of an array of action delegates, where you can assign methods that should run. The sample code passes the Foo and Bar methods to be invoked in parallel.

```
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

# CANCELLATION FRAMEWORK

.NET 4 includes a new cancellation framework to allow the canceling of long-running tasks in a standard manner. Every blocking call should support this mechanism. As of today, of course, not every blocking call implements this new technology, but more and more are doing so. Among the technologies that offer this mechanism already are tasks, concurrent collection classes, and Parallel LINQ, as well as several synchronization mechanisms.

The cancellation framework is based on cooperative behavior; it is not forceful. A long-running task checks if it is canceled and returns control.

A method that supports cancellation accepts a CancellationToken parameter. This class defines the property IsCancellationRequested, where a long operation can check if it should abort. Other ways for a long operation to check for cancellation are to use a WaitHandle property that is signaled when the token is canceled, or to use the Register() method. The Register() method accepts parameters of type Action and ICancelableOperation. The method that is referenced by the Action delegate is invoked when the token is canceled. This is similar to the ICancelableOperation, where the Cancel() method of an object implementing this interface is invoked when the cancellation is done.

# Cancellation of Parallel.For

Let's start with a simple example using the Parallel.For() method. The Parallel class provides overloads for the For() method, where you can pass parameter of type ParallelOptions. With the ParallelOptions, you can pass a CancellationToken. The CancellationToken is generated