operation is done, a callback is called to notify the caller.

The APIs for asynchronous I/O operations in the .NET framework are based on the Task abstraction which makes the code very similar to the second multithreaded example:

```
var fileInfo = new FileInfo(path);
var buffer = new byte[fileInfo.Length];

using (var stream = new FileStream(path, FileMode.Open, FileAccess.Read, FileShare.Read, buffer.Length, useAsync: true))
{
    var task = stream.ReadAsync(buffer, 0, buffer.Length);
    // other CPU-bound code
    var bytesRead = task.Result;
}
```

Because the I/O operation is asynchronous, the Task returned by the ReadAsync method for most of its duration doesn't run on a thread from the thread pool (as the tasks created with the Task.Run method do), nor on any other thread. This allows the CPU to do other work in the meantime instead of idly waiting for the I/O operation to complete.

However, the call to task.Result in the sample above will wait for the task to complete unless it has already completed by the time of the call. To avoid that, the await keyword can be used. You can learn about that in a forthcoming chapter – “What abstractions for multithreaded programming are provided by the .NET framework?”.