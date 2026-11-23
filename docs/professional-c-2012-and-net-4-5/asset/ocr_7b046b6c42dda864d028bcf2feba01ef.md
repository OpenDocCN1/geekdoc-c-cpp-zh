# Task-Based Asynchronous Pattern

The WebClient class is updated with .NET 4.5 to offer the task-based asynchronous pattern (TAP) as well. This pattern defines a suffix Async method that returns a Task type. Because the WebClient class already offers a method with the Async suffix to implement the task-based asynchronous pattern, the new method has the name DownloadStringTaskAsync.

The method DownloadStringTaskAsync is declared to return Task<string>. You do not need to declare a variable of Task<string> to assign the result from DownloadStringTaskAsync instead, a variable of type string can be declared, and the await keyword used. The await keyword unblocks the thread (in this case the UI thread) to do other tasks. As soon as the method DownloadStringTaskAsync completes its background processing, the UI thread can continue and get the result from the background task to the string variable resp. Also, the code following this line continues (code file AsyncPatterns/MainWindow.xaml.cs):

```
private async void OnTaskBasedAsyncPattern(object sender,
    RoutedEventArgs e)
{
    foreach (var req in GetSearchRequests())
    {
        var client = new WebClient();
        client.Credentials = req.Credentials;
        string resp = await client.DownloadStringTaskAsync(req.Url);
        IEnumerble<SearchItemResult> images = req.Parse(resp);
        foreach (var image in images)
        {
            searchInfo.List.Add(image);
        }
    }
}
```

> NOTE The async keyword creates a state machine similar to the yield return statement, which is discussed in Chapter 6, “Arrays and Tuples.”

The code is much simpler now. There is no blocking, and no manually switching back to the UI thread, as this is done automatically; and the code has the same order as you’re used to with synchronous programming.

Next, the code is changed to use a different class from WebClient, one in which the task-based event pattern is more directly implemented and synchronous methods are not offered. This class, new with .NET 4.5, is HttpClient. Doing an asynchronous GET request is done with the GetAsync method. Then, to read the content another asynchronous method is needed. ReadAsStringAsync returns the content formatted in a string:

```
private async void OnTaskBasedAsyncPattern(object sender,
    RoutedEventArgs e)
{
    foreach (var req in GetSearchRequests())
    {
        var clientHandler = new HttpClientHandler
        {
            Credentials = req.Credentials
        };
        var client = new HttpClient(clientHandler);
```