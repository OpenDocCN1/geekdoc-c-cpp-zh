| To | Do this |
|---|---|
| Perform loop iterations and statement sequences by using parallel tasks | Use the Parallel.For and Parallel.ForEach methods to perform loop iterations by using tasks:
Parallel.For(0, 100, performLoopProcessing);
...
private void performLoopProcessing(int x)
{
    // Perform loop processing
}
Use the Parallel.Invoke method to perform concurrent method calls by using separate tasks:
Parallel.Invoke(
    doWork,
    doMoreWork,
    doYetMoreWork
); |
| Handle exceptions raised by one or more tasks | Catch the AggregateException exception. Use the Handle method to specify a method that can handle each exception in the AggregateException object. If the exception-handling method handles the exception, return true; otherwise, return false.
try
{
    Task task = Task.Factory.StartNew(...);
    ...
}
catch (AggregateException ae)
{
    ae.Handle(new Func<Exception, bool>(handleException));
    ...
}
private bool handleException(Exception e)
{
    if (e is TaskCanceledException)
    {
        ...
        return true;
    }
    else
    {
        return false;
    }
} |