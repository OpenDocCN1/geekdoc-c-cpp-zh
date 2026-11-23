```
private static Func<int, int> GetAddX(int staticVal) {
    return x => staticVal + x;
}
```

This principle is the basis of many of the function construction techniques that will be discussed in later chapters. Even from the simple example like the last one, it becomes obvious that this is a technique in direct competition to object oriented approaches like method overloads. But in contrast to method overloads, the creation of anonymous functions can happen dynamically at runtime, triggered by a single line of code in another function. Specialized functions that are needed to make a particular algorithm easier to write and read can be created in the scope of the single method where they are going to be used, instead of cluttering the level above by being inserted on the class level. This is the core idea of functional modularization.

As a practical example for the use of closures, consider the async pattern used with the standard .NET WebRequest class. The following code shows a common implementation that uses a separate state class, as suggested by the MSDN documentation:

```
public class StateHolder {
    public WebRequest Request { get; set; }
    public string ClientId { get; set; }
    public string Query { get; set; }
}
```

```
private static void QueryVersion(string clientId, string query) {
    // Unrelated to this demo, but important: in the real world, make sure
    // 'query' has been checked to be safe!
    var request = WebRequest.Create("http://www.google.com/search?q=" + query);
    request.BeginGetResponse(QueryCallback1,
        new StateHolder {
            Request = request,
            ClientId = clientId,
            Query = query
        });
}
```

```
private static void FeedBackToClient(string clientId, Stream responseStream) {
    // This method does whatever it takes to get the results back
    // to the client with the given id.
}
```

```
private static void QueryCallback(IAsyncResult ar) {
    var state = ar.AsyncState as StateHolder;
    if (state == null)
        return;
    var responses = state.Request.EndGetResponse(ar);
    FeedBackToClient(state.ClientId, response.GetResponseStream());
    responses.Close();
}
```

The async pattern decouples the place where a potentially long-running operation starts (the BeginGetResponse call in QueryVersion1) from the callback code that is triggered when