```
catch (Exception e)
{
    // won't catch exception
}
```

What you might not expect is that the Task.WaitAny method will not throw any exceptions from the tasks it waited for. To see if an uncaught exception was thrown by the completed task, it needs to be inspected directly. I use the index of the completed task returned by the method to access the correct task, and check if it has thrown an exception.

The Task.WhenAny method intended for use with the await keyword exhibits similar behavior:

```
try:
{
    var task = await Task.WhenAny(tasks);

    if (task.IsFaulted)
    {
        // handle task.Exception
    }
}
catch (NotImplementedException e)
{
    // won't catch exception
}
```

It doesn't throw any exceptions for the awaited tasks, but it returns the task which has completed. This task can then be inspected directly whether it has completed successfully or has thrown an exception.