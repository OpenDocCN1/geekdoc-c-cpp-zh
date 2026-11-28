```
finally
{
    await asyncEnumerator.DisposeAsync();
}
```

It's very similar to the code we're using for consuming regular synchronous iterators. However, it does not look familiar because we typically just use the foreach statement instead. An asynchronous version of the statement is available for asynchronous iterators:

```
await foreach (var value in GetValuesAsync())
{
    // process value
}
```

Just like with the foreach statement, the compiler generates the required code itself.

It's also possible to implement asynchronous iterators using the yield keyword, similar to how it can be done for synchronous iterators:

```
private async IAsyncEnumerable<int> GetValuesAsync()
{
    for (var i = 0; i < 10; i++)
    {
        await Task.Delay(100);
        yield return i;
    }
}
```

Cancellation tokens are also supported with this syntax. The EnumeratorCancellation attribute can be used to annotate the parameter which will receive the CancellationToken passed to the GetAsyncEnumerator method:

```
private async IAsyncEnumerable<int>
GetValuesCancellableAsync([EnumeratorCancellation]
CancellationToken token = default)
{
    for (var i = 0; i < 10; i++)
    {
        await Task.Delay(1000, token);
```