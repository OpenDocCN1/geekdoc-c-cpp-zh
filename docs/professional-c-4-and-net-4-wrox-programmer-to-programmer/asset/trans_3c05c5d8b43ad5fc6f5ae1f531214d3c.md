

在此示例中，字节整数地址被赋予IP地址的二进制表示，字符串ipString被赋予文本"234.56.78.9"。

IPAddress还提供了一些常量静态字段来返回特殊地址。例如，环回地址允许机器向自身发送消息，而广播地址允许向本地网络进行多播：

```
// The following line will set loopback to "127.0.0.1".
// the loopback address indicates the local host.
string loopback = IPAddress.Loopback.ToString();

// The following line will set broadcast address to "255.255.255.255".
// the broadcast address is used to send a message to all machines on
// the local network.
string broadcast = IPAddress.Broadcast.ToString();
```

## IPHostEntry

IPHostEntry类封装了与特定主机计算机相关的信息。该类通过HostName属性（返回字符串）提供主机名，而AddressList属性返回IPAddress对象数组。您将在下一个示例中使用IPHostEntry类：DnsLookupResolver。

## Dns

Dns类能够与默认DNS服务器通信以检索IP地址。两个重要的（静态）方法是Resolve()，它使用DNS服务器获取给定主机名的主机详细信息；以及GetHostByAddress()，它也返回主机详细信息，但这次使用IP地址。两种方法都返回一个IPHostEntry对象：

```
IPHostEntry wroxhost = Dns.Resolve("www.wrox.com");
IPHostEntry wroxhostCopy = Dns.GetHostByAddress("208.215.179.178");
```

在此代码中，两个IPHostEntry对象都将包含Wrox.com服务器的详细信息。

Dns类与IPAddress和IPHostEntry类不同，因为它具有实际与服务器通信以获取信息的能力。相比之下，IPAddress和IPHostEntry更像是带有便捷属性的简单数据结构，以允许访问底层数据。

## DnsLookup示例

DNS和IP相关类通过一个查找DNS名称的示例进行说明：DnsLookup（参见图24-10）。

此示例应用程序仅提示用户在主文本框中键入DNS名称。当用户单击Resolve按钮时，示例使用Dns.Resolve()方法检索IPHostEntry引用并显示主机名和IP地址。请注意，显示的主机名可能与键入的名称不同。如果一个DNS名称（www.microsoft.com）仅充当另一个DNS名称（lb1.www.ms.akadns.net）的代理，则可能发生这种情况。

DnsLookup应用程序是一个标准的C# Windows应用程序。控件按图24-10所示添加，分别命名为txtBoxInput、btnResolve、txtBoxHostName和listBoxIPs。然后，您只需将以下方法添加到Form1类中，作为btnResolve Click事件的事件处理程序：

```
void btnResolve_Click(object sender, EventArgs e)
{
    try
    {
        IPHostEntry iphost = Dns.GetHostEntry(txtBoxInput.Text);
```

![](img/70ec1e507fa16a933b9a183760a019c9_716_0.png)

图 24-10

```
foreach (IPAddress ip in iphost.AddressList)
{
    string ipaddresses = ip.AddressFamily.ToString();
    listBoxIPs.Items.Add(ipaddresses);
    listBoxIPs.Items.Add(" * " + ip.ToString());
}
    txtBoxHostName.Text = iphost.HostName;
}
catch (Exception ex)
{
    MessageBox.Show("Unable to process the request because " +
    "the following problem occurred:\n" +
    ex.Message, "Exception occurred");
}
```

请注意，在此代码中，您需要小心捕获任何异常。如果用户键入无效的DNS名称或网络断开，可能会发生异常。

检索IPHostEntry实例后，您使用AddressList属性获取包含IP地址的数组，然后使用foreach循环遍历它。对于每个条目，您使用IPAddress.AddressFamily.ToString()方法将IP地址显示为整数和字符串。

## 低级别协议

本节简要讨论了一些用于在较低级别进行通信的.NET类。

System.Net.Sockets命名空间包含相关类。例如，这些类允许您直接发送TCP网络请求，或在特定端口上监听TCP网络请求。下表说明了主要类：

| 类 | 用途 |
| :--- | :--- |
| Socket | 处理连接管理。WebRequest、TcpClient和UdpClient等类在内部使用此类。 |
| NetworkStream | 派生自Stream。表示来自网络的数据流。 |
| SmtpClient | 使您能够通过简单邮件传输协议发送消息（邮件）。 |
| TcpClient | 使您能够创建和使用TCP连接。 |
| TcpListener | 使您能够监听传入的TCP连接请求。 |
| UdpClient | 使您能够为UDP客户端创建连接。（UDP是TCP的替代协议，但使用范围远不如TCP广泛，主要用于本地网络。） |

网络通信在多个不同级别上运行。您在本章中迄今所见的类工作在最高级别——即处理特定命令的级别。如果您考虑使用FTP进行文件传输，可能最容易理解这一概念。尽管当今的GUI应用程序隐藏了许多FTP细节，但不久以前，您还在命令行提示符下执行FTP。在此环境中，您明确键入命令发送到服务器，用于下载、上传和列出文件。

FTP不是唯一依赖文本命令的高级协议。HTTP、SMTP、POP和其他协议都基于类似的行为。同样，许多现代图形工具向用户隐藏了命令的传输，因此您通常不会意识到它们。例如，当您在Web浏览器中键入URL，Web请求发送到服务器时，浏览器实际上正在向服务器发送（纯文本）GET命令，其目的与FTP get命令类似。它还可以发送POST命令，指示浏览器已将其他数据附加到请求。

然而，这些协议本身不足以实现计算机之间的通信。即使客户端和服务器都理解例如HTTP协议，除非还就如何传输字符达成一致——将使用什么二进制格式？否则它们仍然无法相互理解。此外，深入到最低级别，将使用什么电压来表示二进制数据中的0和1？由于存在许多配置和达成一致的方式，网络领域的开发人员和硬件工程师通常会提及协议栈。当您列出两台主机之间通信所需的所有各种协议和机制时，您就创建了一个协议栈，高级协议在顶部，低级协议在底部。这种方法在实现高效通信方面形成了模块化和分层的方法。

幸运的是，对于大多数开发工作，您不需要深入协议栈或使用电压级别。如果您编写的代码需要计算机之间进行高效通信，那么编写直接在计算机之间发送二进制数据包级别上工作的代码并不罕见。这是TCP等协议的领域，Microsoft提供了许多类，允许您方便地在此级别处理二进制数据。

## 使用SmtpClient

SmtpClient对象允许您通过简单邮件传输协议发送邮件消息。此处说明了使用SmtpClient对象的简单示例：

```
SmtpClient sc = new SmtpClient("mail.mySmtpHost.com");
sc.Send("evjen@yahoo.com", "editor@wrox.com",
    "The latest chapter", "Here is the latest.");
```

在最简单的形式中，您使用SmtpClient对象的实例进行操作。在此情况下，实例化还提供了用于通过Internet发送邮件消息的SMTP服务器主机。您也可以通过使用Host属性完成相同的任务：

```
SmtpClient sc = new SmtpClient();
sc.Host = "mail.mySmtpHost.com";
sc.Send("evjen@yahoo.com", "editor@wrox.com",
    "The latest chapter", "Here is the latest.");
```

设置好SmtpClient后，只需调用Send()方法并提供From地址、To地址和Subject，然后是邮件消息的Body。

在许多情况下，您会有比这更复杂的邮件消息。为了处理这种可能性，您还可以将MailMessage对象传递给Send()方法：

```
SmtpClient sc = new SmtpClient();
sc.Host = "mail.mySmtpHost.com";
MailAddress from = new MailAddress("evjen@yahoo.com", "Bill Evjen");
mm.Sender = new MailAddress("evjen@yahoo.com", "Bill Evjen");
mm.To.Add(new MailAddress("editor@wrox.com", "Paul Reese"));
mm.To.Add(new MailAddress("marketing@wrox.com", "Wrox Marketing"));
mm.CC.Add(new MailAddress("publisher@wrox.com", "Barry Pruett"));
mm.Subject = "The latest chapter";
mm.Body = "<b>Hello</b> You can put a long message</b>";
mm.IsBodyHtml = true;
mm.Priority = MailPriority.High;
sc.Send(mm);
```

使用MailMessage允许您真正精细地调整邮件消息的构建方式。您可以发送HTML消息，添加任意数量的To和CC收件人，更改消息优先级，处理消息编码，并添加附件。附加附件的功能在以下代码片段中定义：

```
SmtpClient sc = new SmtpClient();
sc.Host = "mail.mySmtpHost.com";
MailMessage mm = new MailMessage();
mm.Sender = new MailAddress("evjen@yahoo.com", "Bill Evjen");
```

