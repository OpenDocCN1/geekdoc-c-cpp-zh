

读取所有字节并将其发送到网络流，你必须关闭所有打开的文件、连接和流。

在连接的另一端，TcpReceive 应用程序在传输完成后显示接收到的文件（参见图 26-12）。

![](img/9fdff676649c44eb6299d9627f96c2c3_821_0.png)

### 图 26-12

窗体由一个名为 txtDisplay 的单个 TextBox 控件组成。TcpReceive 应用程序使用 TcpListener 等待传入连接。为了防止应用程序界面冻结，你使用后台线程等待并读取连接。因此，你需要包含 System.Threading 命名空间以及这些其他命名空间：

```
using System;
using System.IO;
using System.Net;
using System.Net.Sockets;
using System.Threading;
using System.Windows.Forms;
```

在窗体的构造函数内，你启动一个后台线程：

```
public Form1()
{
    InitializeComponent();
    Thread thread = new Thread(new ThreadStart(Listen));
    thread.Start();
}
```

其余重要代码如下：

```
public void Listen()
{
    IPAddress localAddr = IPAddress.Parse("127.0.0.1");
    Int32 port = 2112;
    TcpListener tcpListener = new TcpListener(localAddr, port);
    tcpListener.Start();

    TcpClient tcpClient = tcpListener.AcceptTcpClient();

    NetworkStream ns = tcpClient.GetStream();
    StreamReader sr = new StreamReader(ns);
    string result = sr.ReadToEnd();
    Invoke(new UpdateDisplayDelegate(UpdateDisplay), new object[] { result });
    tcpClient.Close();
    tcpListener.Stop();
}

public void UpdateDisplay(string text)
{
    txtDisplay.Text = text;
}

protected delegate void UpdateDisplayDelegate(string text);
```

线程在 Listen 方法中开始执行，允许你对 AcceptTcpClient 进行阻塞调用而不会停止界面。请注意，IP 地址 (127.0.0.1) 和端口号 (2112) 已硬编码到应用程序中，因此你需要从客户端应用程序输入相同的端口号。

你使用 AcceptTcpClient 返回的 TcpClient 对象打开一个新流用于读取。与前面的示例一样，你创建一个 StreamReader 将传入的网络数据转换为字符串。在关闭客户端和停止侦听器之前，你更新窗体的文本框。你不希望直接从后台线程访问文本框，因此你使用窗体的 Invoke 方法配合委托，并将结果字符串作为对象参数数组的第一个元素传递。Invoke 确保你的调用被正确封送到拥有用户界面中控件句柄的线程。

## TCP 与 UDP

本节涵盖的另一种协议是 UDP（用户数据报协议）。UDP 是一种功能少、开销小的简单协议。开发人员通常在速度和性能要求高于可靠性要求的应用程序中使用 UDP——例如，视频流。相比之下，TCP 提供多种功能来确认数据的传送。在丢失或损坏数据包的情况下，TCP 提供错误校正和重传。最后，但同样重要的是，TCP 缓冲传入和传出数据，并保证在传输过程中乱序的数据包序列在传送到应用程序之前被重新组装。即使有额外的开销，TCP 也是因特网上使用最广泛的协议，因为它具有高可靠性。

## UDP 类

如你所料，UdpClient 类的接口比 TcpClient 更小、更简单。这反映了协议相对较简单的特性。尽管 TCP 和 UDP 类在底层都使用套接字，但 UdpClient 类不包含用于返回网络流以进行读取和写入的方法。相反，成员方法 Send 接收字节数组作为参数，而 Receive 函数返回字节数组。另外，因为 UDP 是无连接协议，你可以将通信终结点作为参数传递给 Send 和 Receive 方法来指定，而不是在构造函数或 Connect 方法中早期指定。你还可以在每次后续发送或接收时更改终结点。

以下代码片段使用 UdpClient 类向回显服务发送消息。运行回显服务的服务器在端口 7 上接受 TCP 或 UDP 连接。回显服务只是将发送到服务器的任何数据回传给客户端。此服务用于诊断和测试很有用，尽管许多系统管理员出于安全原因禁用回显服务：

```
using System;
using System.Text;
using System.Net;
using System.Net.Sockets;
namespace Wrox.ProCSharp.InternetAccess.UdpExample
{
    class Class1
    {
        [STAThread]
        static void Main(string[] args)
        {
            UdpClient udpClient = new UdpClient();
            string sendMsg = "Hello Echo Server";
            byte[] sendBytes = Encoding.ASCII.GetBytes(sendMsg);
            udpClient.Send(sendBytes, sendBytes.Length,
                "SomeEchoServer.net", 7);
            IPEndPoint ep = new IPEndPoint(0, 0);
            byte[] rcvBytes = udpClient.Receive(ref ep);
            string rcvMessage = Encoding.ASCII.GetString(rcvBytes,
                0, rcvBytes.Length);
            // should print out "Hello Echo Server"
            Console.WriteLine(rcvMessage);
        }
    }
}
```

在这里，你大量使用 Encoding.ASCII 类将字符串转换为字节数组，反之亦然。还要注意，你将 IPEndPoint 按引用传递给 Receive 方法。因为 UDP 不是面向连接的协议，每次调用 Receive 可能会从不同的终结点接收数据，因此 Receive 会用发送主机的 IP 地址和端口填充此参数。UdpClient 和 TcpClient 都在最底层的类 Socket 之上提供了一层抽象。

## Socket 类

Socket 类在网络编程中提供了最高级别的控制。演示该类的最简单方法之一是使用 Socket 类重写 TcpReceive 应用程序。更新后的 Listen 方法在此示例中显示：

```
public void Listen()
{
    Socket listener = new Socket(AddressFamily.InterNetwork,
        SocketType.Stream,
        ProtocolType.Tcp);
    listener.Bind(new IPEndPoint(IPAddress.Any, 2112));
    listener.Listen(0);
    Socket listener = listener.Accept();
    Stream netStream = new NetworkStream(socket);
    StreamReader reader = new StreamReader(netStream);
    string result = reader.ReadToEnd();
    Invoke(new UpdateDisplayDelegate(UpdateDisplay),
        new object[] { result });
    socket.Close();
    listener.Close();
}
```

Socket 类需要更多代码行才能完成相同的任务。首先，构造函数参数需要指定用于 TCP 协议流式套接字的 IP 寻址方案。这些参数只是 Socket 类可用的众多组合之一。TcpClient 类可以为你配置这些设置。然后，你将侦听器套接字绑定到端口并开始侦听传入连接。当传入请求到达时，你可以使用 Accept 方法创建新套接字来处理连接。你最终将 StreamReader 实例附加到套接字以读取传入数据，方式与之前大致相同。

Socket 类还包含多种用于异步接受、连接、发送和接收的方法。你可以像使用 WebRequest 类的异步页面请求一样，将这些方法与回调委托一起使用。如果你确实需要深入了解套接字的内部工作原理，GetSocketOption 和 SetSocketOption 方法可供使用。这些方法使你能够查看和配置选项，包括超时、生存时间和其他低级选项。

## 构建服务器控制台应用程序

深入了解 Socket 类后，以下示例创建一个充当传入套接字请求服务器的控制台应用程序。并行创建第二个示例（另一个控制台应用程序），它向服务器控制台应用程序发送消息。

要构建的第一个应用程序是充当服务器的控制台应用程序。此应用程序将在特定 TCP 端口上打开套接字并侦听任何传入消息。此控制台应用程序的完整代码如下所示：

```
using System;
using System.Net;
using System.Net.Sockets;
using System.Text;

namespace SocketConsole
{
    class Program
    {
        static void Main()
        {
            Console.WriteLine("Starting: Creating Socket object");
            Socket listener = new Socket(AddressFamily.InterNetwork,
                SocketType.Stream,
                ProtocolType.Tcp);

            listener.Bind(new IPEndPoint(IPAddress.Any, 2112));
            listener.Listen(10);

            while (true)
            {
                Console.WriteLine("Waiting for connection on port 2112");
                Socket socket = listener.Accept();
                string receivedValue = string.Empty;

                while (true)
                {
                    byte[] receivedBytes = new byte[1024];
                    int numBytes = socket.Receive(receivedBytes);
                    Console.WriteLine("Receiving...");
                    receivedValue += Encoding.ASCII.GetString(receivedBytes,
                        0, numBytes);

                    if (receivedValue.IndexOf("<FINAL>") > -1)
                        break;
                }
            }
        }
    }
}
```

