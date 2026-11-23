```
{
    var t1 = new Thread(ThreadMain);
    t1.Start();
}
Console.WriteLine("This is the main thread.");
}
static void ThreadMain()
{
    Console.WriteLine("Running in a thread.");
}
}
```

When you run the application, you get the output of the two threads:

This is the main thread.
Running in a thread.

There is no guarantee regarding what output comes first. Threads are scheduled by the operating system;
which thread comes first can be different each time.

You have seen how a Lambda expression can be used with an asynchronous delegate. You can use it with
the Thread class as well by passing the implementation of the thread method to the argument of the Thread
constructor:

```
using System;
using System.Threading;

namespace Wrox.ProCSharp.Threading
{
    class Program
    {
        static void Main()
        {
            var t1 = new Thread(() => Console.WriteLine("running in a thread, id: {0}",
                Thread.CurrentThread.ManagedThreadId));
            t1.Start();
            Console.WriteLine("This is the main thread, id: {0}",
                Thread.CurrentThread.ManagedThreadId);
        }
    }
}
```

The output of the application shows both the thread name and the ID:

This is the main thread, id: 1
Running in a thread, id: 3

# Passing Data to Threads

There are two ways to pass some data to a thread. You can either use the Thread constructor with the
ParameterizedThreadStart delegate or create a custom class and define the method of the thread as an
instance method so that you can initialize data of the instance before starting the thread.

For passing data to a thread, a class or struct that holds the data is needed. Here, the struct Data containing
a string is defined, but you can pass any object you want:

```
public struct Data
{
    public string Message;
}
```