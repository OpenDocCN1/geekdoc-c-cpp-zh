```
public void SyncMethodWithBlocking()
{
    var data = GetDataAsync().Result;
    // ...
}
```

However, this would block the invoking thread until the method returned.
Preventing that is the main advantage of asynchronous methods.

+   The asynchronous method could be invoked like a simple void-returning method without accessing the returned value in any way:

```
public void SyncMethodFireAndForget()
{
    GetDataAsync();
    // ...
}
```

This would be useless for methods returning a value (as in this case) because there would be no way to access that value. But even for methods not returning a value, this would mean that the execution of the calling method would continue immediately without waiting for the asynchronous method to return. Also, any exceptions thrown by the asynchronous method cannot be caught in the calling method.

Keeping this in mind, it only makes sense to call asynchronous methods from other asynchronous methods. This means that the requirement for methods to be asynchronous cascades up the call stack, all the way to an entry point method which is not explicitly called by another method in the application code. What exactly these entry point are depends on the type of the application.

In ASP.NET MVC based *web applications*, the entry points are action methods in controllers which handle incoming HTTP requests. By default, they are synchronous:

```
public void IActionResult Index()
{
    // ...
    return View();
}
```