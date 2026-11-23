An advantage of the asynchronous pattern is that it can be implemented easily just by using the functionality of delegates. The program now behaves as it should: the UI is no longer blocked. However, using the asynchronous pattern is difficult. Fortunately, .NET 2.0 introduced the event-based asynchronous pattern, which makes it easier to deal with UI updates. This pattern is discussed next.

NOTE Delegate types and Lambda expressions are explained in Chapter 8, “Delegates, Lambdas, and Events.” Threads and thread pools are covered in Chapter 21, “Threads, Tasks, and Synchronization.”

# Event-Based Asynchronous Pattern

The method OnAsyncEventPattern makes use of the event-based asynchronous pattern. This pattern is implemented by the WebClient class and thus it can be directly used.

This pattern defines a method with the suffix “Async”. Therefore, for example, for the synchronous method DownloadString, the WebClient class offers the asynchronous variant DownloadStringAsync. Instead of defining a delegate that is invoked when the asynchronous method is completed, an event is defined. The DownloadStringCompleted event is invoked as soon as the asynchronous method DownloadStringAsync is completed. The method assigned to the event handler is implemented within a Lambda expression. The implementation is very similar to before, but now it is possible to directly access UI elements because the event handler is invoked from the thread that has the synchronization context, and this is the UI thread in the case of Windows Forms and WPF applications (code file AsyncPatterns/MainWindow.xaml.cs):

```
```
private void OnAsyncEventPattern(object sender, RoutedEventArgs e)
{
    foreach (var reg in GetSearchRequests())
    {
        var client = new WebClient();
        client.Credentials = req.Credentials;
        client.DownloadStringCompleted += (sender1, el) =>
        {
            string resp = el.Result;
            IEnumerable<SearchChartResult> images = req.Parse(resp);
            foreach (var image in images)
            {
                searchInfoList.Add(image);
            }
        };
        client.DownloadStringAsync(new Uri(req.Url));
    }
}
```
```

An advantage of the event-based asynchronous pattern is that it is easy to use. Note, however, that it is not that easy to implement this pattern in a custom class. One way to use an existing implementation of this pattern to make synchronous methods asynchronous is with the BackgroundWorker class. BackgroundWorker implements the event-based asynchronous pattern.

This makes the code a lot simpler. However, the order is reversed compared to synchronous method calls. Before invoking the asynchronous method, you need to define what happens when the method call is completed. The following section plunges into the new world of asynchronous programming with the async and await keywords.