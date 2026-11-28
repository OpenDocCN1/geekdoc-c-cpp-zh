In recent versions of ASP.NET MVC (as well as in ASP.NET Core), asynchronous action methods are fully supported. To make an action method asynchronous, only its signature needs to be changed:

```
public async Task<IActionResult> Index()
{
    var data = await GetDataAsync();
    // ...
    return View();
}
```

This is easy enough to do in any existing application. After changing the signature of any action method which needs to call an asynchronous method somewhere down its call stack, all the methods it calls until it reaches the one which has to call the asynchronous method, must also be made asynchronous.

Desktop applications (WPF and also Windows Forms) are all event driven. Their entry points are therefore event handlers. These are also synchronous by default:

```
private void Button_Click(object sender, RoutedEventArgs e)
{
    // ...
}
```

Because they don't return a value, they can't return a Task even when made asynchronous:

```
private async void Button_Click(object sender, RoutedEventArgs e)
{
    var data = await GetDataAsync();
    // ...
}
```

Although other asynchronous methods can be awaited inside it, such an event handler method when invoked, can't be awaited by the application framework. This means that any exceptions thrown by it can't be caught directly.

To prevent the application from crashing, they must either be handled with a try/catch block in each asynchronous event handler or by a global error handler as in the