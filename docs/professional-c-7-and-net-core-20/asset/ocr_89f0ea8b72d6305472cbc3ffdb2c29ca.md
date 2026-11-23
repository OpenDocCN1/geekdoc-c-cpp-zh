```
TraceThreadAndTask($"started ({nameof(CallerWithAsync)})");
string result = await GreetingAsync("Stephanie");
Console.WriteLine(result);
TraceThreadAndTask($"ended ({nameof(CallerWithAsync)})");
```

When you run the application, you can see from the first output that there's no task. The GreetingAsync method is running in a task, and this task is using a different thread from the caller. The synchronous Greeting method then runs in this task. As the Greeting method returns, the GreetingAsync method returns, and the scope is back in the CallerWithAsync method after the await. Now, the CallerWithAsync method runs in a different thread than before. There's no task anymore, but although the method started with thread 2, after the await thread 3 was used. The await made sure that the continuation happens after the task was completed, but it now uses a different thread. This behavior is different between Console applications and applications that have a synchronization context as you see later in this chapter in the “Async with Windows Apps” section:

```
started CallerWithAsync in thread 2 and no task
running GreetingAsync in thread 3 and task 1
Running Greeting in thread 3 and task 1
Ended Greeting in thread 3 and task 1
Ended CallerWithAsync in thread 3 and no task
```

Instead of passing the result from the asynchronous method to a variable, you can also use the await keyword directly by passing an argument. Here, the result from the GreetingAsync method is awaited as it was in the previous code snippet, but this time the result is directly passed to the Console.WriteLine method:

```
private async static void CallerWithAsync2()
{
    TraceThreadAndTask($"started ({nameof(CallerWithAsync2)})");
    Console.WriteLine(await GreetingAsync("Stephanie"));
    TraceThreadAndTask($"ended ({nameof(CallerWithAsync2)})");
}
```

**NOTE** With C# 7, the async modifier can be used with methods that return void or return an object that offers the GetAwaiter method. .NET offers the Task and ValueTask types. With the Windows Runtime you can also use IAsyncOperation. You should avoid using the async modifier with void methods; read more about this in the “Error Handling” section later in this chapter.

The next section explains what's driving the await keyword. Behind the scenes, continuation tasks are used.

# Using the Awaiter

You can use the async keyword with any object that offers the GetAwaiter method and returns an awaiter. An awaiter implements the interface INotifyCompletion with the method OnCompleted. This method is invoked when the task is completed. With the following code snippet, instead of using await on the Task, the GetAwaiter method of the task is used. GetAwaiter from the Task class returns a TaskAwaiter. Using the OnCompleted method, a local function is assigned that is invoked when the task is completed (code file Foundations/Program.cs):

```
private static void CallerWithAwaiter()
{
    TraceThreadAndTask($"started ({nameof(CallerWithAwaiter)})");
    TaskAwaiter<string> awaiter = GreetingAsync("Matthias").GetAwaiter();
    awaiter.OnCompleted(OnCompleteAwaiter);
```