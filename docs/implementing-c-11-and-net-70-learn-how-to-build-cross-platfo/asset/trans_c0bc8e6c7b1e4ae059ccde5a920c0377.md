

```csharp
public async Task BroadcastStream(IAsyncEnumerable<string> stream)
{
    await foreach (var item in stream)
    {
        await Clients.Caller.SendAsync("$Server received {item}");
    }
}
```

使用服务器流式传输时，客户端仍需通过向适当端点发送参数化调用来启动流。然后，我们可以继续将对象添加到流中，如以下方法所示。这些对象将由触发该端点的客户端从流中读取。

```csharp
public async IAsyncEnumerable<string> TriggerStream(
    int jobsToProcess,
    [EnumeratorCancellation]
    CancellationToken cancellationToken)
{
    for (var i = 0; i < jobsToProcess; i++)
    {
        cancellationToken.ThrowIfCancellationRequested();
        yield return $"*Job {i} processed successfully.*";
        await Task.Delay(1000, cancellationToken);
    }
}
```

SignalR 集线器还有一些由事件触发的可重写方法。例如，当客户端连接时，会触发 OnConnectedAsync 方法。以下重写示例展示了如何在连接后立即将客户端添加到 ConnectedClients 组：

```csharp
public override async Task OnConnectedAsync()
{
    await Groups.AddToGroupAsync(Context.ConnectionId,
        "ConnectedClients");
    await base.OnConnectedAsync();
}
```

同样，你可以重写 OnDisconnectedAsync 方法，当客户端断开连接时会触发该方法。在以下示例中，当这种情况发生时，我们将客户端从 ConnectedClients 组中移除：

```csharp
public override async Task OnDisconnectedAsync(Exception? exception)
{
    await Groups.RemoveFromGroupAsync(Context.ConnectionId,
        "ConnectedClients");
    await base.OnDisconnectedAsync(exception);
}
```

我们对 SignalR 集线器的初始实现现已完成。现在需要做的是将其注册并分配到一个 URL 路径。为此，我们将首先在 app 变量生成之前，将以下代码行放入 Program.cs 文件中来注册所有 SignalR 依赖项：

```csharp
builder.Services.AddSignalR();
```

然后，你需要通过在 app 变量上调用 MapHub 方法，将集线器类注册到特定路径。在这样做之前，请确保在文件开头的 using 语句中添加集线器类的命名空间。在以下示例中，我们将 MessageHub 类映射到 /messagehub URL 路径：

```csharp
app.MapHub<MessageHub>("/messagehub");
```

我们的集线器现已就绪。但我们可以对其进行改进。如你可能已注意到，我们的大多数端点方法都会向连接客户端上的 ReceiveMessage 事件发送消息。我们使用字符串字面量来指定事件名称，但并非必须这样做。我们可以使集线器成为强类型，这样客户端事件将作为方法可用。

## 强类型集线器

要实现强类型 SignalR 集线器，我们需要添加一个表示客户端形状的接口。在我们的示例中，我们将 IMessageHubClient.cs 文件添加到 Hubs 文件夹，并用以下内容填充它：

```csharp
namespace SignalRServer.Hubs;
```

```csharp
public interface IMessageHubClient
{
    Task ReceiveMessage(string message);
}
```

接下来，如果我们想将 MessageHub 类转换为强类型 SignalR 集线器，则需要将其签名更改为以下内容：

```csharp
MessageHub : Hub<IMessageHubClient>
```

现在，所有调用 SendAsync 方法的代码行都会抛出错误。你只需将它们替换为对 ReceiveMessage 的调用，并从其参数中删除事件名称，这样你的调用将类似于以下内容：

```csharp
await Clients.All.ReceiveMessage(message);
```

接下来，我们将了解如何将依赖项注入到 SignalR 集线器中。

## SignalR 集线器中的依赖注入

就像 MVC 和 Web API 控制器一样，SignalR 集线器可以将服务注入其中。这些服务可以注入到构造函数或单个端点方法中。

例如，假设我们有一个名为 SomeService 的类。我们可以在 Program.cs 文件中注册一个作用域实例，如下行所示：

```csharp
builder.Services.AddScoped<SomeService>();
```

然后，我们可以在 MessageHub 类中定义以下私有字段：

```csharp
private readonly SomeService _someService;
```

此外，我们可以为该类添加以下构造函数，它将把该字段的值赋为从依赖注入接收到的实例：

```csharp
public MessageHub(SomeService someService)
{
    _someService = someService;
}
```

但是，如果你只需要在单个方法中使用该服务，那么将其注入构造函数并设置类级变量可能有些大材小用。因此，你也可以通过将服务作为方法的最后一个参数来将其注入到单个端点方法中：

```csharp
public async Task BroadcastMessage(string message, SomeService someService)
```

你也可以通过向其添加 [FromServices] 特性来使其更加明确：

```csharp
public async Task BroadcastMessage(string message,
[FromServices] SomeService someService)
```

如果你希望只能使用显式版本，可以在注册 SignalR 依赖项时将 DisableImplicitFromServicesParameters 设置为 false，如以下示例所示：

```csharp
services.AddSignalR(options =>
{
    options.DisableImplicitFromServicesParameters = true;
});
```

现在，我们将概述 SignalR 支持的消息序列化格式。

## JSON 与 MessagePack

默认情况下，SignalR 在客户端和服务器之间传输消息时使用 JSON 进行序列化。它还支持 MessagePack 协议。该协议类似于 JSON，但是二进制的。这意味着消息在序列化后不可读。但与此同时，它们的体积要小得多。

要在 SignalR 服务器上启用 MessagePack 协议，你只需下载一个额外的 NuGet 包并应用一些额外配置。你需要安装的 NuGet 包名称如下：

```
Microsoft.AspNetCore.SignalR.Protocols.MessagePack
```

要启用 MessagePack，你只需在 Program.cs 文件中注册 SignalR 依赖项时调用 AddMessagePackProtocol() 方法：

```csharp
services.AddSignalR().AddMessagePackProtocol();
```

这就结束了对 SignalR 服务器配置的概述。接下来，我们将了解 SignalR 客户端。我们将从浏览器内的 JavaScript 客户端开始。

## SignalR 的 JavaScript 客户端

要使 SignalR 的 JavaScript 客户端正常工作，我们需要为其安装一个库。安装它主要有以下两种方式：

- 1. 从内容分发网络 (CDN) 获取，或
- 2. 从源代码构建一个。

使用 CDN 是最简单的方式。网上已经有一个可用的 JavaScript 文件。你只需指向它即可。为此，请打开位于 Pages 文件夹的 Shared 文件夹中的 _Layout.cshtml 文件。你需要找到引用 site.js 文件的 script HTML 元素，并在其前面插入以下元素：

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/microsoft-signalr/6.0.1/signalr.min.js"></script>
```

尽管 CDN 链接非常易于设置，但你依赖的是托管在外部的脚本。这就是为什么你可以选择从源代码构建库，然后直接将其复制到项目文件夹中。以下是使用 Node.js 包管理器 (NPM) 构建库的步骤：

- 1. 在你的机器上安装 Node.js。
- 2. 在任意文件夹中执行 npm init -y 命令。
- 3. 执行以下命令以安装最新版本的 SignalR 库：

```
npm install @microsoft/signalr
```

- 4. 现在，你应该在启动 NPM 项目的文件夹中有一个 node_modules 文件夹。在这个文件夹内，你可以导航到以下路径：

```
@microsoft/signalr/dist/browser
```

这个文件夹将包含 signalr.js 和 signalr.min.js 文件。你可以将其中任何一个文件复制到 ASP.NET Core 项目 wwwroot 文件夹中的适当位置。这些文件是等效的。它们之间的唯一区别是 signalr.js 包含以人类可读形式的所有脚本，而 signalr.min.js 是压缩的，这意味着所有不必要的字符（例如空格）都已删除，所有变量名都已缩短。此脚本不再是人类可读的，但将占用显著更少的空间。

然后，你只需将对该文件的引用插入到 _Layout.cshtml 文件中，位置与你插带有 CDN 链接的 script 元素的位置相同（假设你已将 signalr.js 文件放置在 lib 文件夹内的 signalr 文件夹中）：

```html
<script src="~/lib/signalr/signalr.js"></script>
```

我们的库现已就绪。现在，我们需要通过添加适当的 HTML 标记和 JavaScript 来构建客户端。

## 为 SignalR 客户端添加 HTML 标记

要为我们的 SignalR 客户端添加标记，我们将打开 Pages 文件夹内的 Index.cshtml 文件，并用以下内容替换文件中的 HTML 标记：

```html
<div class="row" style="padding-top: 50px;">
<div class="col-md-4">
</div>
<div class="col-md-7">
<p>SignalR Messages:</p>
```

