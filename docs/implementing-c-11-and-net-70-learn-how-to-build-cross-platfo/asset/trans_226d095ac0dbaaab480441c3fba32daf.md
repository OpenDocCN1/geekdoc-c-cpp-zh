

如果您尚未安装前面列出的任何依赖项，可以使用第 1 章：熟悉 .NET 7 应用程序结构中提供的设置说明，该章节还回顾了 C# 基础知识。

## SignalR 概述

由于 SignalR 是内置在 ASP.NET Core 中的库，您无需安装任何 NuGet 包即可启用它。您可以通过在程序入口点添加几行代码来启用它。但是，如果您使用任何类型的 ASP.NET Core 项目模板，该库的功能将可用。

虽然 SignalR 使用非常直观的语言让客户端和服务器相互通信，但它内部确实依赖一些标准通信机制。支持三种机制：WebSocket、服务器发送事件和长轮询。但无论选择哪一种，客户端和服务器代码都将保持不变。与直接实现这些机制中的任何一种相比，此代码会更简单。

这些机制可以在客户端或服务器上配置。但默认回退顺序如下：

- 如果可能，请使用 WebSocket。
- 如果无法使用 WebSocket，请使用服务器发送事件。
- 如果 WebSocket 和服务器发送事件都不可用，请使用长轮询。

在大多数情况下，SignalR 内部将仅使用 WebSocket，因为这是其默认机制。但存在由于网络配置而可能无法使用 WebSocket 的场景。服务器发送事件也是如此。然而，长轮询只不过是一个标准 HTTP 请求。因此，任何支持 HTTP 的东西都将支持长轮询。

让我们现在总结一下每种传输机制是什么。

### WebSocket

WebSocket 是一种与 HTTP 协同工作的协议。但与纯 HTTP 不同，它在客户端和服务器之间打开一个持久双工连接。一旦建立，消息可以双向流动。

该协议对于双向通信非常高效。客户端-服务器握手仅在建立连接时执行一次。之后，只有偶尔的心跳消息流经网络以检查连接状态，其大小仅为几个字节。

尽管 WebSocket 协议很高效，但它也存在一些潜在问题。例如，并发连接数有限。此外，并非每种客户端类型都支持它。这就是为什么 SignalR 不仅支持这一种协议的原因。

### 服务器发送事件

服务器发送事件允许客户端订阅服务器并从中接收事件。首先，客户端会向服务器发送一个普通 HTTP 请求，并将 Content-Type 设置为 text/event-stream。该请求不仅期望一个单一响应。它会保持响应通道打开，以便可以继续从服务器接收消息。

服务器发送事件不如 WebSocket 高效的主要原因是它只能单向工作。如果客户端需要向服务器发送消息，则需要重新提交 HTTP 请求。在这样做时，它需要经历完整的握手过程，因此会涉及更多开销。

但并非所有类型的客户端都能订阅服务器发送事件。这就是为什么 SignalR 还有一种可用的传输机制。

### 长轮询

长轮询是 SignalR 中可用的效率最低的传输机制。但是，它适用于任何支持 HTTP 的客户端类型，因为它只不过是一个等待服务器响应的标准 HTTP 请求。

之所以效率低下，正是因为客户端发送的每条消息都必须提交一个新的完整 HTTP 请求。除此之外，它还需要不断重新提交新请求来监听来自服务器的下一条消息。

这就完成了 SignalR 的基本概述。现在，我们将创建一个 ASP.NET Core 应用程序，并在其中设置服务器端 SignalR 中心。

## 在服务器上创建 SignalR 中心

在我们的示例中，将使用 Razor Pages ASP.NET Core 应用程序。但是，SignalR 可以与任何其他 ASP.NET Core 应用程序类型一起使用。

我们将创建一个名为 SignalRServer 的应用程序项目。要从 CLI 执行此操作，可以运行以下命令：

```
dotnet new webapp -o SignalRServer
```

创建项目后，我们可以创建 SignalR 中心。SignalR 中心是一个继承自 Microsoft.AspNetCore.SignalR 命名空间的 Hub 类的类。这是您定义客户端可以调用的终结点的地方。

要创建我们自己的 Hub 实现，我们将在项目中创建 Hubs 文件夹，并向其中添加 MessageHub.cs 文件，内容如下：

```
using Microsoft.AspNetCore.SignalR;
using System.Runtime.CompilerServices;

namespace SignalRServer.Hubs;

public class MessageHub : Hub
{
}
```

这提供了我们 SignalR 中心的基本结构。现在，我们将用各种终结点方法填充它以演示其功能。每个终结点方法必须是公共的。它还可以接受任意数量的参数或任何 JSON 可序列化类型，例如原始 C# 数据类型和数据类。

第一个终结点方法将命名为 BroadcastMessage。它将接受一个字符串参数。当客户端触发时，它将通过调用 Hub 基类的 Clients 属性的所有属性上的 SendAsync 方法，将此消息广播到所有其他连接的客户端：

```
public async Task BroadcastMessage(string message)
{
    await Clients.All.SendAsync("ReceiveMessage", message);
}
```

这将在连接的客户端上触发 ReceiveMessage 事件，即 SendAsync 调用的第一个参数。其他参数是传入客户端该事件的参数。

然后，我们可以添加一个终结点，将消息重新路由到触发终结点的原始客户端以外的连接客户端。这是通过使用 Clients 的 Others 属性来完成的：

```
public async Task SendToOthers(string message)
{
    await Clients.Others.SendAsync("ReceiveMessage", message);
}
```

如果您希望以请求-响应方式使用 SignalR 中心，并让它仅将消息发回给您自己，可以通过 Caller 属性实现，如以下代码所示：

```csharp
public async Task SendToSelf(string message)
{
    await Clients.Caller.SendAsync("ReceiveMessage", message);
}
```

您还可以向特定连接的客户端发送消息。但要做到这一点，您需要知道其唯一连接 ID，这是客户端连接时自动生成的 GUID。要获取当前客户端的连接 ID，可以访问 Hub 基类的 **Context.ConnectionId** 属性。以下是如何使用它向特定客户端发送消息：

```csharp
public async Task SendToSpecificClient(string message, string clientId)
{
    await Clients.Client(clientId).SendAsync("ReceiveMessage", message);
}
```

也可以向多个客户端发送消息。要做到这一点，可以使用 **Clients.Clients** 方法并将客户端 ID 集合作为参数传递。但更简单的方法是将客户端添加到组，然后仅向组发送消息。以下方法演示了如何实现：

```csharp
public async Task SendToGroup(string message, string groupName)
{
    await Clients.Group(groupName).SendAsync("ReceiveMessage", message);
}
```

如果触发终结点的客户端恰好在该组中，可以使用 **OthersInGroup** 方法将消息发送到组中的所有其他成员，排除调用客户端。以下方法演示了如何实现：

```csharp
public async Task SendToOthersInGroup(string message, string groupName)
{
    await Clients.OthersInGroup(groupName).SendAsync("ReceiveMessage", message);
}
```

到目前为止，我们只介绍了单条消息。但是，SignalR 还支持流式传输，无论是从客户端到服务器还是从服务器到客户端。例如，以下方法演示了如何从客户端流中读取。我们只需传递一组实现 **IAsyncEnumerable** 接口的 JSON 可序列化对象。代码将能够从流中读取，直到客户端关闭流：

