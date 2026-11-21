# Asynchronous method pitfalls

The async and await operators have been known to cause confusion among programmers. It's important to understand that:

+   Marking a method as async does not mean that it runs asynchronously. It means that the method can contain statements that may run asynchronously.

+   The await operator indicates that a method should be run by a separate task and the calling code is suspended until the method call completes. The thread used by the calling code is released and can be reused. This is important if the thread is the user interface thread, as it enables the user interface to remain responsive.

+   Using the await operator isn't the same as using the Wait method of a task. The Wait method always blocks the current thread and doesn't allow it to be reused until the task completes.

+   By default, after an await operator, the code that resumes execution attempts to obtain the original thread that was used to invoke the asynchronous method call. If this thread is busy, the code will be blocked. You can use the ConfigureAwait(false) method to specify that the operation can be resumed on any available thread and reduce the chances of blocking. This is especially useful for web applications and services that may need to handle many thousands of concurrent requests.

+   You shouldn't use ConfigureAwait(false) if the code that runs after an await operator must execute on the original thread. In the example discussed earlier, adding ConfigureAwait(false) to each awaited operation will result in the likelihood that the continuations the compiler generates will run on separate threads. This includes the continuation that attempts to set the Text property for message, causing the display of the following message: The application called an interface that was marshaled for a different thread.

```
private async void slowMethod()
{
    await doFirstLongRunningOperation().ConfigureAwait(false);
    await doSecondLongRunningOperation().ConfigureAwait(false);
    await doThirdLongRunningOperation().ConfigureAwait(false);
    message.Text = "Processing Complete";
}
```

+   Careless use of asynchronous methods that return results and that run on the user interface thread can generate deadlocks, causing the application to freeze. Consider the following example:

```
private async void myMethod()
{
    var data = generateResult();
    ...
    message.Text = $"Result: {data.Result}";
}

private async Task<string> generateResult()
{
    string result;
    ...
}
```