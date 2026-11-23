
When starting a task, an instance of the `Task` class can be created, and the code that should run can be assigned with an `Action` or `Action<object>` delegate, with either no parameters or one object parameter. In the following example, a method is defined with one parameter. In the implementation, the ID of the task and the ID of the thread are written to the console, as well as information if the thread is coming from a thread pool, and if the thread is a background thread. Writing multiple messages to the console is synchronized by using the `lock` keyword with the `taskMethodLock` synchronization object. This way, parallel calls to `TaskMethod` can be done, and multiple writes to the console are not interleaving each other. Otherwise the text could be written by one task, and the thread information follows by another task (code file `TaskSamples/Program.cs`):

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

The following sections describe different ways to start a new task.

## Tasks Using the Thread Pool

In this section, different ways are shown to start a task that uses a thread from the thread pool. The thread pool offers a pool of background threads and is discussed in more detail in the section “Thread Pools.” For now, it’s helpful to know that the thread pool manages threads on its own, increasing or decreasing the number of threads within the pool as needed. Threads from the pool are used to fulfill some actions, and returned to the pool afterward.

The first way to create a task is with an instantiated TaskFactory, where the method TaskMethod is passed to the StartNew method, and the task is immediately started. The second approach uses the static factory property of the Task class to get access to the TaskFactory, and to invoke the StartNew method. This is very similar to the first version in that it uses a factory, but there’s less control over factory creation. The third approach uses the constructor of the Task class. When the Task object is instantiated, the task does not run immediately. Instead, it is given the status Created. The task is then started by calling the Start method of the task class. The fourth approach, new with .NET 4.5, calls the Run method of the Action<object> delegate, but it’s easy to miss this because it has an overloaded variant to pass an Action<object> delegate, but it’s easy to miss this by assigning a Lambda expression of type Action, and using the parameter within its implementation.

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

The output returned with these variants is as follows. All these versions create a new task, and a thread from the thread pool is used:

using a task factory
Task id: 1, thread: 6
Is pooled thread: True
Is background thread: True

factory via a task
Task id: 2, thread: 4
Is pooled thread: True
Is background thread: True

using the Run method
Task id: 3, thread: 5
Is pooled thread: True
Is background thread: True

using a task constructor and Start
Task id: 4, thread: 3
Is pooled thread: True
Is background thread: True

With both the Task constructor and the StartNew method of the TaskFactory, you can pass values from the enumeration TaskCreationOptions. Using this creation option you can change how the task should behave differently, as is shown in the next sections.

## Synchronous Tasks

A task does not necessarily mean to use a thread from a thread pool—it can use other threads as well. Tasks can also run synchronously, with the same thread as the calling thread. The following code snippet uses the method RunSynchronously of the Task class:

```
private static void RunSynchronousTask()
{
    TaskMethod("just the main thread");
    var t = new Task(TaskMethod, "run sync");
    t.RunSynchronously();
}
```

Here, the TaskMethod is first called directly from the main thread before it is invoked from the newly created Task. As you can see from the following console output, the main thread doesn't have a task ID, it is a foreground thread, and it is not a pooled thread. Calling the method RunSynchronously uses exactly the same thread as the calling thread, but creates a task if one wasn't created previously:

just the main thread
Task id: no task, thread: 1
Is pooled thread: False
Is background thread: False

run sync
Task id: 1, thread: 1
Is pooled thread: False
Is background thread: False

## Tasks Using a Separate Thread

If the code of a task should run for a longer time, TaskCreationOptions.LongRunning should be used to instruct the task scheduler to create a new thread, rather than use a thread from the thread pool. This way, the thread doesn’t need to be managed by the thread pool. When a task is taken from the thread pool, the task scheduler can decide to wait for an already running task to be completed and use this thread instead of creating a new thread with the pool. With a long-running thread, the task scheduler knows immediately that it doesn’t make sense to wait for this one. The following code snippet creates a long running task:

```
private static void LongRunningTask()
{
    var t1 = new Task(TaskMethod, "long running",
        TaskCreationOptions.LongRunning);
    t1.Start();
}
```

Indeed, using the option TaskCreationOptions.LongRunning, a thread from the thread pool is not used. Instead, a new thread is created:

long running
Task id: 1, thread: 3
Is pooled thread: False
Is background thread: True

## Futures—Results from Tasks

When a task is finished, it can write some stateful information to a shared object. Such a shared object must be thread-safe. Another option is to use a task that returns a result. Such a task is also known as future as it returns a result in the future. With early versions of the Task Parallel Library (TPL), the class had the name Future as well. Now it is a generic version of the Task class. With this class it is possible to define the type of the result that is returned with a task.

A method that is invoked by a task to return a result can be declared with any return type. The following example method TaskWithResult returns two int values with the help of a Tuple. The input of the method can be void or of type object, as shown here (code file TaskWithResult/Program.cs):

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

> NOTE Tuples are explained in Chapter 6, “Arrays and Tuples.”

When defining a task to invoke the method TaskWithResult, the generic class Task<TResult> is used. The generic parameter defines the return type. With the constructor, the method is passed to the Func delegate, and the second parameter defines the input value. Because this task needs two input values in the object parameter, a tuple is created as well. Next, the task is started. The Result property of the Task instance t1 blocks and waits until the task is completed. Upon task completion, the Result property contains the result from the task:
