

服务的一部分，它必须为其提供的每个服务注册一个服务主函数。服务程序可以在单个程序中提供许多服务；例如，<windows>\system32\services.exe 是包含 Alerter、Application Management、Computer Browser 和 DHCP Client 等项目的服务程序。

SCM 为每个应启动的服务调用服务主函数。服务主函数的一项重要任务是向 SCM 注册处理程序。

处理程序函数是服务程序的第三部分。处理程序必须响应来自 SCM 的事件。服务可以被停止、挂起和恢复，处理程序必须对这些事件做出反应。

在向 SCM 注册处理程序后，服务控制程序可以向 SCM 发布请求，以停止、挂起和恢复服务。服务控制程序与 SCM 和服务本身独立。操作系统包含许多服务控制程序，例如前面所示的 MMC Services 管理单元。您也可以编写自己的服务控制程序；图 27-3 所示的 SQL Server Configuration Manager 就是一个很好的示例。

![](img/9fdff676649c44eb6299d9627f96c2c3_835_0.png)

图 27-3

## 服务控制程序

正如名称所暗示的那样，使用服务控制程序，您可以停止、挂起和恢复服务。为此，您可以向服务发送控制代码，处理程序应对这些事件做出反应。还可以询问服务其实际状态（服务是运行中、挂起还是处于某些故障状态），并实现响应自定义控制代码的自定义处理程序。

## 服务配置程序

由于服务必须在注册表中配置，因此不能将 xcopy 安装与服务一起使用。注册表包含服务的启动类型，可以设置为自动、手动或禁用。您还需要配置服务程序的用户和服务的依赖项——例如，当前服务启动前必须先启动的任何服务。所有这些配置都在服务配置程序中完成。安装程序可以使用服务配置程序来配置服务，但此程序也可用于以后更改服务配置参数。

## Windows 服务的类

在 .NET Framework 中，可以在 System.ServiceProcess 命名空间中找到实现服务三个部分的服务类：

- 必须从 `ServiceBase` 类继承才能实现服务。`ServiceBase` 类用于注册服务并响应启动和停止请求。
- `ServiceController` 类用于实现服务控制程序。使用此类，您可以向服务发送请求。
- `ServiceProcessInstaller` 和 `ServiceInstaller` 类，顾名思义，是用于安装和配置服务程序的类。

现在您已准备好创建新服务。

## 创建 Windows 服务程序

本章中您创建的服务托管了一个报价服务器。客户端发出的每个请求，报价服务器都会从报价文件中返回一条随机报价。解决方案的第一部分使用三个程序集，一个用于客户端，两个用于服务器。图 27-4 提供了解决方案的概述。程序集 `QuoteServer` 包含实际功能。服务在内存缓存中读取报价文件，并借助套接字服务器响应报价请求。`QuoteClient` 是一个 WPF 富客户端应用程序。该应用程序创建客户端套接字以与 `QuoteServer` 通信。第三个程序集是实际服务。`QuoteService` 启动和停止 `QuoteServer`；服务控制服务器。

![](img/9fdff676649c44eb6299d9627f96c2c3_836_0.png)

图 27-4

在创建程序的服务部分之前，请在额外的 C# 类库中创建一个简单的套接字服务器，该服务器将由您的服务进程使用。如何实现这一点将在以下部分中讨论。

### 为服务创建核心功能

可以在 Windows 服务中构建任何功能，例如扫描文件以执行备份或病毒检查，或启动 WCF 服务器。但是，所有服务程序都有一些相似之处。程序必须能够启动（并返回给调用者）、停止和挂起。本节将使用套接字服务器探讨此类实现。

在 Windows 8 中，简单 TCP/IP 服务可以作为 Windows 组件的一部分进行安装。简单 TCP/IP 服务的一部分是“每日一语”，即 qotd，TCP/IP 服务器。此简单服务监听端口 17，并使用文件 \windows\system32\drivers\etc\quotes 中的随机消息回答每个请求。借助示例服务，将构建类似的服务器。示例服务器返回 Unicode 字符串，而 qotd 服务器返回 ASCII 字符串，这与之形成对比。

首先，创建名为 QuoteServer 的类库并实现服务器代码。以下将逐步介绍文件 QuoteServer.cs 中 QuoteServer 类的源代码：

```
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Linq;
using System.Net;
using System.Net.Sockets;
using System.Text;
using System.Threading.Tasks;

namespace Wrox.ProCSharp.WinServices
{
    public class QuoteServer
    {
        private TcpListener listener;
        private int port;
        private string filename;
        private List<string> quotes;
        private Random random;
        private Task listenerTask;
```

QuoteServer 构造函数被重载，以便可以向调用传递文件名和端口。仅传递文件名的构造函数为服务器使用默认端口 7890。默认构造函数将报价的默认文件名定义为 quotes.txt：

```
public QuoteServer()
    : this("quotes.txt")
{
}

public QuoteServer(string filename)
    : this(filename, 7890)
{
}

public QuoteServer(string filename, int port)
{
    Contract.Requires<ArgumentNullException>(filename != null);
    Contract.Requires<ArgumentException>(port > IPEndPoint.MinPort &&
        port < IPEndPoint.MaxPort);

    this.filename = filename;
    this.port = port;
}
```

ReadQuotes 是一个帮助器方法，用于读取构造函数中指定的文件中的所有报价。所有报价都添加到 List<string> quotes 中。此外，您正在创建 Random 类的一个实例，该实例将用于返回随机报价：

```
protected void ReadQuotes()
{
    try
    {
        quotes = File.ReadAllLines(filename).ToList();
        if (quotes.Count == 0)
        {
            throw new QuoteException("quotes file is empty");
        }
        random = new Random();
    }
    catch (IOException ex)
    {
        throw new QuoteException("I/O Error", ex);
    }
}
```

另一个帮助器方法是 GetRandomQuoteOfTheDay。此方法从 quotes 集合中返回一个随机报价：

```
protected string GetRandomQuoteOfTheDay()
{
    int index = random.Next(0, quotes.Count);
    return quotes[index];
}
```

在 Start 方法中，使用帮助器方法 ReadQuotes 将包含报价的完整文件读入 List<string> quotes 中。之后，启动一个新线程，该线程立即调用 Listener 方法——类似于第 26 章“网络”中的 TcpReceive 示例。

此处使用任务是因为 Start 方法不能阻塞并等待客户端；它必须立即返回给调用者（SCM）。如果方法不能及时返回给调用者（30 秒），SCM 会假设启动失败。侦听器任务是一个长期运行的后台线程。应用程序可以在不停止此线程的情况下退出：

```
public void Start()
{
    ReadQuotes();
    listenerTask = Task.Factory.StartNew(Listener,
        TaskCreationOptions.LongRunning);
}
```

任务函数 Listener 创建一个 TcpListener 实例。AcceptSocket 方法等待客户端连接。一旦客户端连接，AcceptSocket 就会返回与客户端关联的套接字。接下来，调用 GetRandomQuoteOfTheDay 以使用 socket.Send 将返回的随机报价发送到客户端：

```
protected void Listener()
{
    try
    {
        IPAddress ipAddress = IPAddress.Any;
        listener = new TcpListener(ipAddress, port);
        listener.Start();
        while (true)
        {
            Socket clientSocket = listener.AcceptSocket();
            string message = GetRandomQuoteOfTheDay();
            var encoder = new UnicodeEncoding();
            byte[] buffer = encoder.GetBytes(message);
            clientSocket.Send(buffer, buffer.Length, 0);
        }
    }
```

