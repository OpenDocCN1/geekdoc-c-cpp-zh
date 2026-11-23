missed. As described in the last section, with the catch statement just the exception of the first task can be retrieved. However, now you have access to the Exception property of the outer task. The Exception property is of type AggregateException. This exception type defines the property InnerExceptions (not only InnerException), which contains a list of all the exceptions from the awaited for. Now you can easily iterate through all the exceptions:

```
```csharp
private static async void ShowAggregatedException()
{
    Task taskResult = null;
    try
    {
        Task t1 = ThrowAfter(2000, "first");
        Task t2 = ThrowAfter(1000, "second");
        await (taskResult = Task.WhenAll(t1, t2));
    }
    catch (Exception ex)
    {
        Console.WriteLine("handled {0}", ex.Message);
        foreach (var exl in taskResult.Exception.InnerExceptions)
            Console.WriteLine("inner exception {0}", exl.Message);
    }
}
```
```

# CANCELLATION

With background tasks that can run longer in some scenarios, it is useful to cancel the tasks. For cancellation, .NET offers a standard mechanism that has been available since .NET 4. This mechanism can be used with the task-based asynchronous pattern.

The cancellation framework is based on cooperative behavior; it is not forceful. A long-running task needs to check itself if it is canceled, in which case it is the responsibility of the task to clean up any open resources and finish its work.

Cancellation is based on the CancellationTokenSource class, which can be used to send cancel requests. Requests are sent to tasks that reference the CancellationToken that is associated with the CancellationTokenSource. The following section looks at an example by modifying the AsyncPatterns sample created earlier in this chapter to add support for cancellation.

# Starting a Cancellation

First, a variable cts of type CancellationTokenSource is defined with the private field members of the class MainWindow. This member will be used to cancel tasks and pass tokens to the methods that should be cancelled (code file AsyncPatterns/MainWindow.xaml.cs):

```
```csharp
public partial class MainWindow : Window
{
    private SearchInfo searchInfo;
    private object locklist = new object();
    private CancellationTokenSource cts;
```
```

For a new button that can be activated by the user to cancel the running task, the event handler method OnCancel is added. Within this method, the variable cts is used to cancel the tasks with the Cancel method: