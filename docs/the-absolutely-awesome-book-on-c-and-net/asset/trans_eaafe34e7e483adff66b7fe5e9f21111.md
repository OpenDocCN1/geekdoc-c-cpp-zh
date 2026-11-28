
如图 1 所示，

- UI 线程响应点击事件调用了该方法（转换 1）。
- 它执行代码，直到到达 GetResponse 方法（以红点标记），该方法启动了长时间运行的网络操作（转换 2）。
- 线程在那里被阻塞，直到该方法完成。只有到那时，它才继续执行代码，直到方法结束（转换 3）。
- 完成后，线程被释放以处理其他事件（转换 4）。

从用户体验角度来看，这种行为是有问题的。用户不仅不知道应用程序中正在发生什么，而且在此期间，用户与应用程序的任何其他交互也都不会被处理。

这会使应用程序看起来无响应。

当这种情况持续太久时，操作系统会显示一个对话框，告知用户这一情况。

![](img/b98a38c540857907ae1e7d5272514e49_344_0.png)

图 2：Windows 会警告已停止响应的应用程序

使用 `async` 和 `await` 关键字的异步编程提供了一种以最少代码更改避免此问题的简单方法。以下是上一个示例中事件处理程序的异步版本：

```csharp
private async void OnClickAsync(object sender, RoutedEventArgs e)
{
    StatusText.Text = "Downloading...";

    var request = WebRequest.Create(requestedUrl);
    using (WebResponse response = await request.GetResponseAsync())
    {
        StatusText.Text = string.Empty;

        // process the response
    }
}
```

只需要进行三处更改：

- 方法签名从 `void` 更改为 `async void`，表明该方法是异步的，允许我们在其方法体中使用 `await` 关键字。
- 我们不再调用同步的 `GetResponse` 方法，而是调用异步的 `GetResponseAsync` 方法。按照约定，异步方法名通常带有 `Async` 后缀。
- 我们在异步方法调用之前添加了 `await` 关键字。

这会改变事件处理程序的处理方式：

![](img/b98a38c540857907ae1e7d5272514e49_345_0.png)

图 3：异步方法中的代码执行

如图 3 所示，

- UI 线程仍然响应点击事件调用该方法（转换 1）。
- 但现在只有方法中直到对 GetResponseAsync 方法的异步调用（以红点标记）之前的部分是同步执行的（转换 2）。
- 此时，事件处理程序的执行暂停（转换 3），UI 线程可以处理其他事件（例如渲染状态文本）。
- 同时，下载操作在后台继续。一旦完成，UI 线程会收到通知，并将从 GetResponseAsync 调用开始继续执行事件处理程序（转换 4）。
- 它首先会将类型为 `Task<WebResponse>` 的方法结果解包为 `WebResponse`，并将其赋给 `response` 变量。然后，它将同步执行该方法的其余部分（转换 5）。
- 完成后，UI 线程将再次可用于处理其他事件（转换 6）。

尽管服务器上的 Web 应用程序不需要自己专门的 UI 线程，但它们仍然可以从异步编程中受益。

每个传入请求都由一个专用线程处理。当该线程忙于处理一个请求时，它无法开始处理另一个请求。由于线程池中可用的线程数量有限，这限制了可以并行处理的请求数量。因此，任何等待 I/O 操作完成的线程都是被浪费的资源。

如果改为异步执行 I/O 操作，则在该操作完成之前不再需要该线程，并且该线程会被释放回线程池，从而可用于处理其他请求。尽管这可能会略微增加单个请求的延迟，但会提高应用程序的整体吞吐量。

## Q67. 在现有代码中开始使用异步方法的最佳方式是什么？

只能在签名中包含 `async` 关键字的异步方法中使用 `await` 关键字来等待异步方法：

```
public async Task AsyncMethod()
{
    var data = await GetDataAsync();
    // ...
}
```

在签名中不包含 `async` 关键字的同步方法中，不允许使用 `await` 关键字，这样的代码将无法编译。

还有其他方法可以从同步方法调用异步方法，但它们都有各自的缺点：

- 可以通过访问 `Result` 属性或调用其返回值的 `Wait` 方法，使对异步方法的调用变为同步：

```
public void SyncMethodWithBlocking()
{
    var data = GetDataAsync().Result;
    // ...
}
```

然而，这会阻塞调用线程，直到该方法返回。避免这种情况正是异步方法的主要优势。

- 可以像调用简单的返回 void 的方法一样调用异步方法，而不以任何方式访问返回值：

```
public void SyncMethodFireAndForget()
{
    GetDataAsync();
    // ...
}
```

对于返回值的（如本例中的）方法，这将毫无用处，因为没有办法访问该值。但即使对于不返回值的方法，这也意味着调用方法的执行会立即继续，而不等待异步方法返回。此外，异步方法抛出的任何异常都无法在调用方法中捕获。

考虑到这一点，只有从其他异步方法调用异步方法才有意义。这意味着方法必须为异步的要求会沿调用栈向上传递，一直传递到入口点方法，该方法不会被应用程序代码中的另一个方法显式调用。这些入口点具体是什么取决于应用程序的类型。

在基于 ASP.NET MVC 的*Web 应用程序*中，入口点是控制器中处理传入 HTTP 请求的操作方法。默认情况下，它们是同步的：

```
public void IActionResult Index()
{
    // ...
    return View();
}
```

在 ASP.NET MVC 的较新版本中（以及 ASP.NET Core 中），完全支持异步操作方法。要使操作方法变为异步，只需更改其签名：

```
public async Task<IActionResult> Index()
{
    var data = await GetDataAsync();
    // ...
    return View();
}
```

在任何现有应用程序中，这都非常容易做到。在更改了任何需要在调用栈中某处调用异步方法的操作方法的签名后，它调用的所有方法，直到它到达必须调用异步方法的那个方法为止，都必须也改为异步。

桌面应用程序（WPF 以及 Windows Forms）都是事件驱动的。因此，它们的入口点是事件处理程序。这些事件处理程序默认也是同步的：

```
private void Button_Click(object sender, RoutedEventArgs e)
{
    // ...
}
```

由于它们不返回值，即使改为异步，它们也不能返回 Task：

```
private async void Button_Click(object sender, RoutedEventArgs e)
{
    var data = await GetDataAsync();
    // ...
}
```

尽管可以在其中等待其他异步方法，但这样的方法在调用时，无法被应用程序框架等待。这意味着它抛出的任何异常都无法被直接捕获。

为了防止应用程序崩溃，必须在每个异步事件处理程序中使用 try/catch 块处理它们，或者像下面的 WPF 示例那样使用全局错误处理程序：

```
public App()
{
    DispatcherUnhandledException += App_DispatcherUnhandledException;
}
```

```
private void App_DispatcherUnhandledException(object sender,
    DispatcherUnhandledExceptionEventArgs e)
{
    var exception = e.Exception; // get exception
    // ...
    e.Handled = true; // prevent the application from crashing
}
```

因此，在向现有应用程序添加异步调用时，除了将事件处理程序和调用栈中的所有中间方法改为异步外，还需要修改并可能增强错误处理。

在控制台应用程序中，唯一的入口点是静态 Main 方法：

```
static void Main(string[] args)
{
    // ...
}
```

从 C# 7.1 开始，可以简单地将该方法转换为异步方法：

```
static async Task Main(string[] args)
{
    var data = await GetDataAsync();
    // ...
}
```

如果你希望控制台应用程序以返回代码退出，异步 Main 方法也可以返回一个整数值：
