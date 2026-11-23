

```csharp
var receivedString = Encoding.UTF8.GetString(receiveBuffer,
0,
receiveResult.Count);

var echoString = string.Concat(UserName,
" said: ",
receivedString);

ArraySegment<byte> outputBuffer =
new ArraySegment<byte>(
Encoding.UTF8.GetBytes(echoString));

ChatApp.BroadcastMessage(echoString);
}
}
```

当请求到达时，你首先需要确保套接字连接已打开。你从传入的 WebSocketContext 对象中获取套接字并检查 State 属性。

接下来，调用 ReceiveAsync 方法，返回 WebSocketReceiveResult 对象。从中你可以确定消息是关闭消息还是二进制消息。如果发送了关闭消息，则连接将关闭——在此示例中只能发送文本。

ReceiveAsync 调用中的一个参数是 receiveBuffer。这是一个将填充消息数据的字节数组。在功能更完善的聊天程序中，你需要确保消息不超过最大大小限制。

现在是处理消息的时候了。因为这是一个字节数组，你需要将数据转换为文本格式。你可以使用 Encoding.UTF8.GetString 方法来实现，该方法接受字节数组并返回消息字符串。你将发送消息的用户名与 ChatApp 类的 Broadcast 方法调用进行拼接。

Broadcast 方法遍历所有 ChatUser 对象并调用 SendMessage 方法，该方法如下所示：

```csharp
public async Task SendMessage(string message)
{
if (_context == null && _context.WebSocket.State == WebSocketState.Open)
{
var outputBuffer = new ArraySegment<byte>(
Encoding.UTF8.GetBytes(message));
await _context.WebSocket.SendAsync(
outputBuffer,
WebSocketMessageType.Text,
true,
CancellationToken.None);
}
}
```

SendMessage 方法接受消息字符串并将其放回字节数组。然后将此字节数组作为参数发送到 SendAsync 方法。_context 变量是用户首次注册聊天程序时创建的 WebSocketContext，因此消息会通过活动连接发送回去。因为页面中的 JavaScript 正在监听 DOM 中 WebSocket 对象的 onMessage 事件，所以消息会被接收并在页面上显示。

## 摘要

本章介绍了 System.Net 命名空间中可用于跨网络通信的 .NET Framework 类。你已经了解了一些用于在网络和 Internet 上打开客户端连接的 .NET 基类，以及如何向服务器发送请求和接收响应（最明显的用途是接收 HTML 页面）。通过利用 WebBrowser 控件，你可以轻松在桌面应用程序中使用 Internet Explorer。

经验法则是，在使用 System.Net 命名空间中的类进行编程时，应始终尽可能使用最通用的类。例如，使用 TcpClient 类而不是 Socket 类可以使你的代码与许多较低级别的套接字细节隔离。再进一步，WebRequest 类使你能够利用 .NET Framework 的可插拔协议架构。当 Microsoft 和其他第三方开发人员引入新功能时，你的代码将准备好利用新的应用级别协议。

最后，你学习了如何使用网络类中的异步功能，这为 Windows Forms 应用程序提供了响应式用户界面的专业感。

## Windows 服务

### 本章内容

- Windows 服务的体系结构
- Windows 服务安装程序
- Windows 服务控制程序
- Windows 服务故障排除

### 本章 WROX.COM 代码下载

本章的 wrox.com 代码下载位于 http://www.wrox.com/remtitle.cgi?isbn=1118314425 的“下载代码”选项卡中。代码位于第 27 章下载中，并根据章中使用的名称单独命名。

- 报价服务器
- 报价客户端
- 报价服务
- 服务控制

### 什么是 Windows 服务？

Windows 服务是可以在引导时自动启动的程序，无需任何人登录到计算机。如果你需要在无需用户交互的情况下启动程序，或者需要以不同于交互用户的用户身份运行（该用户可能拥有更多权限），则可以创建 Windows 服务。示例可能包括 WCF 主机（如果出于某种原因无法使用 IIS）、从网络服务器缓存数据的程序，或在后台重新组织本地磁盘数据的程序。

本章首先介绍 Windows 服务的体系结构，创建一个托管网络服务器的 Windows 服务，并提供启动、监控、控制和排查 Windows 服务故障的信息。

如前所述，Windows 服务是在操作系统引导时可以自动启动的应用程序。这些应用程序可以在没有交互用户登录系统的情况下运行，并可以在后台执行一些处理。

例如，在 Windows Server 上，系统网络服务应可从客户端访问，无需用户登录到服务器；在客户端系统上，服务使你能够执行诸如在线获取新软件版本或在本地磁盘上执行某些文件清理等操作。

你可以配置 Windows 服务从特别配置的用户帐户或系统用户帐户运行——系统用户帐户的权限甚至高于系统管理员。

> 注意 除非另有说明，当我们提到服务时，指的是 Windows 服务。

以下是一些服务示例：

- 简单 TCP/IP 服务是一个托管一些小型 TCP/IP 服务器的服务程序：回显、日期时间、报价等。
- 万维网发布服务是 Internet Information Services (IIS) 的一项服务。
- 事件日志是一项将消息记录到事件日志系统的服务。
- Windows 搜索是一项在磁盘上创建数据索引的服务。
- SuperFetch 是一项将常用应用程序和库预加载到内存中的服务，从而提高这些应用程序的启动时间。

你可以使用如图 27-1 所示的服务管理工具查看系统上的所有服务。可以通过从控制面板中选择“管理工具”来找到此程序。

![](img/9fdff676649c44eb6299d9627f96c2c3_833_0.png)

图 27-1

## Windows 服务体系结构

运行 Windows 服务需要三种程序类型：

- 服务程序
- 服务控制程序
- 服务配置程序

服务程序是服务的实现。通过_服务控制程序_，可以向服务发送请求，例如启动、停止、暂停和继续。通过_服务配置程序_，可以安装服务；它会被复制到文件系统，并且有关服务的信息需要写入注册表。此注册表信息由_服务控制管理器_ (SCM) 用于启动和停止服务。虽然 .NET 组件可以简单地通过 xcopy 安装——因为它们不需要将信息写入注册表——但服务的安装需要注册表配置。服务配置程序也可用于稍后更改该服务的配置。Windows 服务的这三个要素将在以下小节中讨论。

### 服务程序

为了了解 .NET 中服务实现的整体情况，本节简要介绍了 Windows 服务的一般体系结构以及服务的内部功能。

服务程序实现服务的功能。它需要三个部分：

- 主函数
- 服务主函数
- 处理程序

不过，在讨论这些部分之前，暂时离题简要介绍一下服务控制管理器 (SCM) 会很有用，它在服务中扮演着重要角色——向你的服务发送启动和停止请求。

### 服务控制管理器

SCM 是操作系统中与服务通信的部分。使用序列图，图 27-2 说明了这种通信的工作原理。

![](img/9fdff676649c44eb6299d9627f96c2c3_834_0.png)

### 主函数、服务主函数和处理程序

服务的主函数是程序的正常入口点，即 main 方法。服务的主函数可能注册多个服务主函数。_服务主函数_ 包含实际功能

