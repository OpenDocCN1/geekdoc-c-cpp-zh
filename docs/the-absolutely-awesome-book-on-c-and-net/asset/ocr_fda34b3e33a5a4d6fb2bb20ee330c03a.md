Since C# 6, the standard error handling mechanisms in the language can be used to achieve the same behavior:

```
try
{
    var intermediateResult = await Task.Run(() =>
    DoComplexCalculation(42));
    var result = DoAnotherComplexCalculation(intermediateResult);
}
catch (TaskCanceledException)
{
    await HandleCancelation();
}
catch (Exception exception)
{
    await HandleError(exception);
}
```

Since this code is much easier to read and understand, the ContinueWith method is rarely used today.

If you need to run more than one task concurrently; there are methods available to help you coordinate them. To use these methods, you should start all the tasks immediately and collect references to them, e.g. in an array:

```
var backgroundTasks = new[]
{
    Task.Run(() => DoComplexCalculation(1)),
    Task.Run(() => DoComplexCalculation(2)),
    Task.Run(() => DoComplexCalculation(3))
};
```

The static helper methods will allow you to wait for all the tasks to complete, either synchronously or asynchronously:

```
// wait synchronously
Task.WaitAll(backgroundTasks);
// wait asynchronously
await Task.WhenAll(backgroundTasks);
```