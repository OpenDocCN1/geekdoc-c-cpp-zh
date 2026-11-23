```
TaskMethod(*just the main thread*);
var t1 = new Task(TaskMethod, "run sync");
t1.RunSynchronously();
}
```

Here, the TaskMethod is first called directly from the main thread before it is invoked from the newly created Task. As you can see from the following console output, the main thread doesn't have a task ID. It is not a pooled thread. Calling the method RunSynchronously uses the same thread as the calling thread, but creates a task if one wasn't created previously:

```
Just the main thread
Task ID: 2
is pooled thread: False
is background thread: False
run sync
Task ID: 1, thread: 2
is pooled thread: False
is background thread: False
```

# Tasks Using a Separate Thread

If the code of a task should run for a longer time, you should use TaskCreationOptions.LongRunning to instruct the task scheduler to create a new thread, rather than use a thread from the thread pool. This way, the thread doesn't need to be managed by the thread pool. When a task is taken from the thread pool, the task scheduler can decide to wait for an already running task to be completed and use this thread instead of creating a new thread with the pool. With a long-running thread, the task scheduler knows immediately that it doesn't make sense to wait for this one. The following code snippet creates a long-running task (code file TaskSamples/Program.cs):

```
private static void LongRunningTask()
{
    var t1 = new Task(TaskMethod, "long running",
        TaskCreationOptions.LongRunning);
    t1.Start();
}
```

Indeed, using the option TaskCreationOptions.LongRunning, a thread from the thread pool is not used. Instead, a new thread is created:

```
long running
Task ID: 5, thread: 7
is pooled thread: False
is background thread: True
```

# Futures—Results from Tasks

When a task is finished, it can write some stateful information to a shared object. Such a shared object must be thread-safe. Another option is to use a task that returns a result. Such a task is also known as *future* as it returns a result in the future. With early versions of the Task Parallel Library (TPL), the class had the name Future as well. Now it is a generic version of the `Task` class. With this class it is possible to define the type of the result that is returned with a task.

A method that is invoked by a task to return a result can be declared with any return type. The following example method `TaskWithResult` returns two `int` values with the help of a tuple. The input of the method can be void or of type object, as shown here (code file TaskSamples/Program.cs):

```
public static (int Result, int Remainder) TaskWithResult(object division)
{
    (int x, int y) = ((int x, int y))division;
    int result = x / y;
```