Holding on to the async object has minimal benefit, thus the following form is preferred:

```
Samples : : CopyAsync ( ) . get ( ) ;
```

It's crucial to remember that the get method will block the caller thread until the async function completes. As a result, using the get method on a UI thread is not recommended since it may cause the program to become sluggish. If we try to do so in an unoptimized build, an assertion will fire. The get method is excellent for console apps or background threads if we don't want to utilize a coroutine for whatever reason.

The get function will return any result to the caller after the async procedure has been completed. The return type for IAsyncAction and IAsyncActionWithProgress is void. That could be beneficial for an async method that begins a file-copy operation but not so much for an async method that reads a file's contents.

To the example, let's add another async method:

```
struct Sampless
{
    Sampless() = delete;
    static Windows::Foundation::IAsyncAction
    CopyAsync();
    static Windows::Foundation::IAsyncOperation<hstring> ReadAsync();
};
```

When using ReadAsync, the get method will send the hstring result to the caller as soon as the process is finished:

```
Sampless : : CopyAsync ( ) . get ( ) ;
hstring result = Sampless : : ReadAsync ( ) . get ( ) ;
```