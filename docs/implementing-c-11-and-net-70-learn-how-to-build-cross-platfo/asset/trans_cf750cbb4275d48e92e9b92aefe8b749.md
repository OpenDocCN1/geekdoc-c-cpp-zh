

这段代码将按分号将字符串拆分为多个消息。然后，它将创建一个 SignalR 子集，用于表示我们的客户端流。然后，通过在连接对象上调用 send 方法，我们获取 SignalR 服务器中心中的特定端点，以监听来自客户端的流。此后，我们通过在主题上调用 next 方法将单个消息放入流中。最后，发送完消息后，我们在主题上调用 complete 方法来关闭流。

接下来，我们将插入以下代码以从服务器触发流：

```
$('#btn-trigger-stream').click(function () {
    var numberOfJobs = parseInt($('#number-of-jobs').val(), 10);

    connection.stream("TriggerStream", numberOfJobs)
        .subscribe({
        next: (message) => $('#signalr-message-panel').
        prepend($('<div />').text(message))
        });
});
```

在这段代码中，我们通过在连接对象上调用 stream 方法来触发 SignalR 中心上的服务器流式端点。然后，我们调用 subscribe 方法来订阅该流。

配置好 SignalR 连接并添加所有适当的事件处理程序后，我们可以启动连接。在我们的例子中，可以直接调用之前创建的 start 函数：
start();

至此，我们已完成对 JavaScript SignalR 客户端的概述。接下来，我们将构建一个基于 .NET 的客户端。

## SignalR 的 .NET 客户端

为了演示 .NET SignalR 客户端功能，我们将构建一个 .NET 控制台应用程序。但同样的原则可以应用于任何其他类型的应用程序，甚至包括 Blazor WebAssembly。

我们将创建一个控制台应用程序项目，可以通过在 CLI 中执行以下命令来完成：

```
dotnet new console -o SignalRClient
```

接下来，我们需要向项目添加一个 NuGet 包以启用 SignalR 客户端功能。我们需要安装的包名称如下：

```
Microsoft.AspNetCore.SignalR.Client
```

无论您想向哪种类型的 .NET 应用程序添加 SignalR 客户端功能，所使用的包都是相同的。

接下来，我们将以下代码添加到 Program.cs 文件中：

```
using Microsoft.AspNetCore.SignalR.Client;
using System.Threading.Channels;

var url = args[0];

var hubConnection = new HubConnectionBuilder()
    .WithUrl(url)
    .Build();

hubConnection.On<string>("ReceiveMessage",
    message => Console.WriteLine($"Message received from the server: {message}"));

await hubConnection.StartAsync();
```

在前面的代码中，我们正在根据作为应用程序参数提供的 URL 构建 SignalR 连接。它需要是托管 SignalR 中心的 Web 应用程序的完整 URL，包括映射到中心的路径。

接下来，我们将插入以下代码，以便与控制台应用交互并在 SignalR 服务器上触发各种操作：

```
var running = true;

while (running)
{
    var message = string.Empty;
    var groupName = string.Empty;

    Console.WriteLine("Please specify the action:");
    Console.WriteLine("0 - Broadcast a message to all");
    Console.WriteLine("1 - Send a message to others");
    Console.WriteLine("2 - Send a message to self");
    Console.WriteLine("3 - Send a message to a specific client");
    Console.WriteLine("4 - Send a message to a group");
    Console.WriteLine("5 - Send a message to others in the group");
    Console.WriteLine("6 - Broadcast messages from client");
    Console.WriteLine("7 - Trigger a stream from the server");
    Console.WriteLine("exit - Terminate the program");
    var action = Console.ReadLine();
    if (action != "7")
    {
        Console.WriteLine("Please specify the message:");
        message = Console.ReadLine();
    }
    if (action == "4")
    {
        Console.WriteLine("Please specify the group name:");
        groupName = Console.ReadLine();
    }
    switch (action)
    {
    }
}
```

现在，我们只需将 case 插入到 **switch** 块中。首先，我们将插入处理单条消息的 case：

```
case "0":
    await hubConnection.SendAsync("BroadcastMessage", message);
    break;
case "1":
    await hubConnection.SendAsync("SendToOthers", message);
    break;
case "2":
    await hubConnection.SendAsync("SendToCaller", message);
    break;
case "3":
    Console.WriteLine("Please specify the connection id:");
    var connectionId = Console.ReadLine();
    await hubConnection
    .SendAsync("SendToSpecificClient", message, connectionId);
    break;
case "4":
    await hubConnection.SendAsync("SendToGroup", message, groupName);
    break;
case "5":
    await hubConnection.SendAsync("SendToOthersInGroup", message,
        groupName);
    break;
```

原理相同，与我们在 JavaScript 客户端中使用的类似。我们正在 SignalR 连接对象上调用 SendAsync 方法。第一个参数是服务器端 SignalR 中心上的名称。其余参数是该方法接受的参数。

然后，我们将插入以下 case 以处理客户端流：

```
case "6":
    var channel = Channel.CreateBounded<string>(10);
    await hubConnection.SendAsync("BroadcastStream", channel.Reader);
    foreach (var item in message.Split(';'))
    {
        await channel.Writer.WriteAsync(item);
    }
    channel.Writer.Complete();
    break;
```

在这里，我们创建一个通道。然后，我们调用 SendAsync 方法，并将通道的读取器作为其中一个参数传递。然后，我们使用通道的写入器将消息写入通道。完成后，我们关闭通道写入器。

此后，我们将添加以下 case 以处理服务器流式功能：

```
case "7":
    Console.WriteLine("How many jobs to run?");
    var numberOfJobs = int.Parse(Console.ReadLine() ?? "0");
    var cancellationTokenSource = new CancellationTokenSource();
    var stream = hubConnection.StreamAsync<string>(
        "TriggerStream", numberOfJobs, cancellationTokenSource.Token);
    await foreach (var reply in stream)
    {
        Console.WriteLine(reply);
    }
    break;
```

在这里，我们通过在 hubConnection 对象上调用 StreamAsync 方法来创建一个流。然后，我们从该流中读取。

我们可以通过添加以下 case 来完成 switch 块：

```
case "exit":
    running = false;
    break;
default:
    Console.WriteLine("Unknown action. Please try again.");
    break;
```

现在，我们可以先启动托管 SignalR 中心的 ASP.NET Core 应用程序，然后执行以下命令来启动新添加的控制台应用程序，将基 URL 占位符替换为 Web 应用程序的实际基 URL：

```
dotnet run -- {base URL}/messagehub
```

至此，我们已完成对 .NET 7 上 SignalR 的概述。让我们总结一下所学内容。

## 结论

在本章中，我们了解了如何使用 ASP.NET Core 上的 SignalR 构建交互式 Web 应用程序。我们学习了如何在 ASP.NET Core 应用的服务器端启用它，以及需要安装哪些依赖项以在客户端启用它。

我们还了解到，SignalR 使用三种通信机制之一，这些机制可以配置。但无论选择哪种机制，使用 SignalR 的应用程序代码都将保持不变，因为该库抽象了其传输机制的具体实现。

我们还了解到，支持任何类型的 SignalR 客户端。有一些 JavaScript 库可以帮助您在 Web 页面或独立的 Node.js 应用程序中构建 SignalR 客户端。但也有 .NET NuGet 包可以将任何 .NET 应用程序转换为 SignalR 客户端，包括浏览器内的 Blazor WebAssembly 应用程序。

在即将到来的章节中，我们将了解 .NET 上的 gRPC 实现，这是一个用于网络上服务之间非常高效通信的框架。

### 要点回顾

- SignalR 的设计旨在实现客户端和服务器之间的持久连接，允许双方实时交换临时消息。
- SignalR 的服务器组件包含在 ASP.NET Core 中，但客户端组件需要安装。
- SignalR 内部使用三种通信机制之一：WebSocket、Server-sent Events 和 long-polling。
- SignalR 适用于任何类型的客户端，包括浏览器内和独立客户端。
- SignalR 使用 JSON 有效载荷，但也可以使用 MessagePack，后者是 JSON 的二进制版本，因此占用空间更小。

### 选择题

- 1. SignalR on ASP.NET Core 不支持以下哪种通信机制？
- a. Long-polling
- b. Server-sent events
- c. ForeverFrame
- d. WebSocket

- 2. SignalR 中通信机制的回退顺序是什么？
- a. WebSocket, long-polling, server-sent events
- b. WebSocket, server-sent events, long-polling
- c. ForeverFrame, WebSocket, long-polling
- d. Server-sent events, long-polling, WebSocket

- 3. 微软官方支持哪些 SignalR 客户端类型？
- a. JavaScript
- b. Blazor WebAssembly
- c. 通用 .NET 客户端
- d. 以上全部

