In the following code snippet, a `WebRequest` is created using the `Create` method of the `WebRequest` class. Using this request object, the `BeginGetResponse` method starts the asynchronous HTTP GET request to the server. The calling thread is not blocked. The first parameter of the method is an `AsyncCallback`. This is a delegate referencing a void method with an `IAsyncResult` argument. The implementation is done with the local function `ReadResponse`. This method is invoked as soon as the network request is completed. Within the implementation, the request object is used again to retrieve the result using `GetResponseStream`. In the code sample, `Stream` and `StreamReader` are used to access the returned string content (code file `AsyncHistory/Program.cs`):

```
private static void AsynchronousPattern()
{
    Console.WriteLine(nameof(AsynchronousPattern));
    WebRequest request = WebRequest.Create(url);
    IAsyncResult result = request.BeginGetResponse(ReadResponse, null);

    void ReadResponse(IAsyncResult ar)
    {
        using (WebResponse response = request.EndGetResponse(ar))
        {
            Stream stream = response.GetResponseStream();
            var reader = new StreamReader(stream);
            string content = reader.ReadToEnd();
            Console.WriteLine(content.Substring(0, 100));
            Console.WriteLine();
        }
    }
}
```

Because a local function is used with the implementation, the request variable from the outer scope can be directly accessed with the closure functionality of the local function. Similar behavior is available with lambda expressions. In case a separate method would be used, the request object must be passed to this method. This is possible by passing the request object as the second argument of the `BeginGetResponse` method. This parameter can be retrieved in the called method using the `AsyncState` property of the `IAsyncResult`.

> **NOTE** Local functions are explained in Chapter 13, “Functional Programming with C#.”

There’s a problem with using the asynchronous pattern with UI applications: The method invoked from the `AsyncCallback` is not running in the UI thread, thus you cannot access members of UI elements without switching to the UI thread. An exception with the information The calling thread cannot access this object because a different thread owns it. would be thrown. To make this easier, the .NET Framework 2.0 introduced the event-based asynchronous pattern, which makes it easier to deal with UI updates. This pattern is discussed next.

# # Event-Based Asynchronous Pattern

The method `EventBasedAsyncPattern` makes use of the event-based asynchronous pattern. This pattern defines a method with the suffix `Async`. Again, the example code uses the `WebClient` class. With the synchronous method `DownloadString`, the `WebClient` class offers the asynchronous variant `DownloadStringAsync`. When the request is completed, the `DownloadStringCompleted` event is fired. With the event handler of this event, the result can be retrieved. The `DownloadStringCompleted` event is of type `DownloadStringCompletedEventHandler`. The second argument is of type `DownloadStringCompletedEventArgs`. This argument returns the result string with the `Result` property (code file `AsyncHistory/Program.cs`):