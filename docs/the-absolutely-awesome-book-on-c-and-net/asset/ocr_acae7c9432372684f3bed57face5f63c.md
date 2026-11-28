```
```csharp
webClient.DownloadStringCompleted += (sender, args) => {
    webClient.Dispose();
    if (args.Cancelled)
    {
        // handle cancellation
    }
    else if (args.Error != null)
    {
        // handle error
    }
    else
    {
        var contents = args.Result;
        // process the result
    }
};
```
```

To avoid having multiple different asynchronous patterns in your code, it's best to convert any calls to methods following the event-based asynchronous patterns into tasks, and then use them according to the task-based asynchronous pattern. The TaskCompletionSource class can be used to achieve that:

```
```csharp
var taskSource = new TaskCompletionSource<string>();
var webClient = new WebClient();
webClient.DownloadStringCompleted += (sender, args) => {
    webClient.Dispose();
    if (args.Cancelled)
    {
        taskSource.SetCanceled();
    }
    else if (args.Error != null)
    {
        taskSource.SetException(args.Error);
    }
    else
    {
        taskSource.SetResult(args.Result);
    }
};
```
```