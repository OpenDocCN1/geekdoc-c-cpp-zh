There's one additional complication that you should be aware of: when you cancel a task, you've seen that the CLR throws an OperationCanceledException exception, and this is the exception that's reported if you're using the await operator to wait for the task. However, if you're using one of the Task wait methods, this exception is transformed into a TaskCanceledException exception. This is the type of exception that you should be prepared to handle in the AggregateException exception handler.

# Using continuations with canceled and faulted tasks

If you must perform additional work when a task is canceled or raises an unhandled exception, you can use the ContinueWith method with the appropriate TaskContinuationOptions value. For example, the following code creates a task that runs the method doWork. If the task is canceled, the ContinueWith method specifies that another task should be created and run the method doCancellationWork. This method can perform some simple logging or tidying up. If the task isn't canceled, the continuation does not run.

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

Similarly, you can specify the value TaskContinuationOptions.OnlyOnFaulted to specify a continuation that runs if the original method run by the task raises an unhandled exception.

# Summary

In this chapter, you learned why it's important to write applications that can scale across multiple processors and processor cores. You saw how to use the Task class to run operations in parallel and how to synchronize concurrent operations and wait for them to complete. You learned how to use the Parallel class to parallelize some common programming constructs, and you also saw when it is inappropriate to parallelize code. You used tasks and threads together in a graphical user interface to improve responsiveness and throughput, and you saw how to cancel tasks in a clean and controlled manner.

+   If you want to continue to the next chapter, keep Visual Studio 2022 running and turn to Chapter 24.

+   If you want to exit Visual Studio 2022 now, on the File menu, select Exit. If you see a Save dialog, select Yes and save the project.