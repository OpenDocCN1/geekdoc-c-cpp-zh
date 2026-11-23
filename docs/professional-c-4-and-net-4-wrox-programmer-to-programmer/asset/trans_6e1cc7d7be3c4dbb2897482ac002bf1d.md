

## 身份验证

`WebRequest` 类的另一个属性是 `Credentials` 属性。如果你需要身份验证凭据来随请求一起发送，那么你可以使用用户名和密码创建 `NetworkCredential` 类的实例（也来自 `System.Net` 命名空间）。你可以在调用 `GetResponse()` 之前放置以下代码：

```csharp
NetworkCredential myCred = new NetworkCredential("myusername", "mypassword");
wrq.Credentials = myCred;
```

## 使用代理

你会发现在企业中，许多公司必须处理代理服务器才能发出任何类型的 HTTP 或 FTP 请求。很多时候，代理服务器（路由组织所有请求和响应）使用某种形式的安全性（通常是用户名和密码）。对于使用 `WebClient` 或 `WebRequest` 对象的应用程序，你可能需要考虑这些代理服务器。与前面的 `NetworkCredential` 对象一样，你将想要在进行实际请求调用 _之前_ 使用 `WebProxy` 对象：

```csharp
WebProxy wp = new WebProxy("192.168.1.100", true);
wp.Credentials = new NetworkCredential("user1", "user1Password");
WebRequest wrq = WebRequest.Create("http://www.reuters.com");
wrq.Proxy = wp;
WebResponse wrs = wrq.GetResponse();
```

如果你还需要指定用户的域，除了其凭据之外，那么你将在 `NetworkCredential` 实例化上使用不同的签名：

```csharp
WebProxy wp = new WebProxy("192.168.1.100", true);
wp.Credentials = new NetworkCredential("user1", "user1Password", "myDomain");
WebRequest wrq = WebRequest.Create("http://www.reuters.com");
wrq.Proxy = wp;
WebResponse wrs = wrq.GetResponse();
```

## 异步页面请求

`WebRequest` 类的另一个功能是能够异步请求页面。此功能很重要，因为在向主机发送请求和接收响应之间可能会有相当长的延迟。诸如 `WebClient.DownloadData()` 和 `WebRequest.GetResponse()` 之类的方法在服务器响应完成之前不会返回。你可能不希望应用程序因长时间无响应而冻结，在这种情况下，最好使用 `BeginGetResponse()` 和 `EndGetResponse()` 方法。`BeginGetResponse()` 异步工作并几乎立即返回给调用者。然后你可以在等待从服务器检索响应的同时执行其他工作。`BeginGetResponse()` 不返回 `WebResponse` 对象，而是返回实现 `IAsyncResult` 接口的对象。使用此接口，你可以轮询或等待响应可用，然后调用 `EndGetResponse()` 来收集结果。

你还可以将回调委托传递给 `BeginGetResponse()` 方法。回调委托的目标是返回 `void` 并接受 `IAsyncResult` 引用作为参数的方法。当工作线程完成收集响应时，运行时会调用回调委托来通知你已完成的工作。如下面的代码所示，在回调方法中调用 `EndGetResponse()` 允许你检索 `WebResponse` 对象：

```csharp
public Form1()
{
    InitializeComponent();
    WebRequest wrq = WebRequest.Create("http://www.reuters.com");
    wrq.BeginGetResponse(new AsyncCallback(OnResponse), wrq);
}
protected static void OnResponse(IAsyncResult ar)
{
    WebRequest wreq = (WebRequest)ar.AsyncState;
    WebResponse wrs = wreq.EndGetResponse(ar);
    // read the response...
}
```

请注意，你可以通过将对象作为第二个参数传递给 `BeginGetResponse()` 来检索原始 `WebRequest` 对象。第二个参数是一个对象引用，称为状态参数。在回调方法期间，你可以使用 `IAsyncResult` 的 `AsyncState` 属性检索相同的状态对象。

## 将输出显示为 HTML 页面

本章迄今所示的示例表明，.NET 基类使从 Internet 下载和处理数据变得非常容易。然而，迄今为止你只能以纯文本显示文件。很多时候，你会希望以 Internet Explorer 样式的界面查看 HTML 文件，在该界面中呈现的 HTML 允许你看到 Web 文档实际的样子。不幸的是，没有 .NET 版本的 Microsoft Internet Explorer，但这并不意味着你不能轻松完成此任务。

在 .NET Framework 2.0 发布之前，你可以引用一个封装了 Internet Explorer 的组件对象模型 (COM) 对象，并使用 .NET 互操作功能使你的应用程序的某些方面像浏览器一样工作。现在，自 .NET Framework 2.0 发布以来，你可以使用适用于 Windows Forms 应用程序的内置 WebBrowser 控件。

WebBrowser 控件进一步封装了 COM 对象，并使曾经更复杂的任务变得更加容易。除了 WebBrowser 控件之外，另一个选择是使用从代码中调用 Internet Explorer 实例的编程能力。

当不使用新的 WebBrowser 控件时，你可以使用 `System.Diagnostics` 命名空间中的 `Process` 类以编程方式启动 Internet Explorer 进程并导航到网页：

```csharp
Process myStart = new Process();
myStart.StartInfo.FileName = "iexplore.exe";
myStart.StartInfo.Arguments = "http://www.wrox.com";
myStart.Start();
```

然而，前面的代码以单独窗口启动 Internet Explorer。你的应用程序与新窗口没有连接，因此无法控制浏览器。

然而，使用新的 WebBrowser 控件允许你将浏览器作为应用程序的集成部分进行显示和控制。新的 WebBrowser 控件非常复杂，具有大量的方法、属性和事件。

## 允许从应用程序进行简单的 Web 浏览

为简单起见，首先创建一个仅包含 TextBox 控件和 WebBrowser 控件的 Windows Forms 应用程序。你将构建该应用程序，以便最终用户只需在文本框中输入 URL 并按 Enter，WebBrowser 控件将负责获取网页并显示结果文档的所有工作。

在 Visual Studio 2010 设计器中，你的应用程序应如图 24-3 所示。

使用此应用程序，当最终用户键入 URL 并按 Enter 时，此按键将注册到应用程序中。然后 WebBrowser 将去检索请求的页面，随后在控件本身中显示它。

![](img/70ec1e507fa16a933b9a183760a019c9_705_0.png)

图 24-3

此应用程序背后的代码如下所示：

```csharp
using System;
using System.Windows.Forms;

namespace Browser
{
    partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void textBox1_KeyPress(object sender, KeyPressEventArgs e)
        {
            if (e.KeyChar == (char)13)
            {
                webBrowser1.Navigate(textBox1.Text);
            }
        }
    }
}
```

代码下载 Browser.sln

从此示例中，你可以看到最终用户在文本框中按的每个键都由 textBox1_KeyPress 事件捕获。如果输入的字符是回车符（按 Enter 键，即 (char)13），则你采取 WebBrowser 控件的操作。使用 WebBrowser 控件的 Navigate 方法，你使用 textBox1.Text 属性指定 URL（作为字符串）。最终结果如图 24-4 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_706_0.png)

图 24-4

## 启动 Internet Explorer 实例

你可能不感兴趣在应用程序中托管浏览器，如上一节所示，而是只感兴趣允许用户在典型浏览器中找到你的网站（例如，通过单击应用程序中的链接）。为此任务的示例，创建一个带有 LinkLabel 控件的 Windows Forms 应用程序。例如，你可以有一个带有 LinkLabel 控件的窗体，上面写着“访问我们的公司网站”。

当你放置好此控件后，使用以下代码在独立浏览器中启动你公司的网站，而不是直接在应用程序窗体中：

```csharp
private void linkLabel1_LinkClicked(object sender, LinkLabelLinkClickedEventArgs e)
{
    WebBrowser wb = new WebBrowser();
    wb.Navigate("http://www.wrox.com", true);
}
```

在此示例中，当用户单击 LinkLabel 控件时，将创建 WebBrowser 类的新实例。然后，使用 WebBrowser 类的 Navigate() 方法，代码指定网页的位置以及一个布尔值，该值指定此终点应在 Windows Forms 应用程序中打开（false 值）还是从独立浏览器中打开（使用 true 值）。默认情况下，此值设置为 false。使用前面的结构，当最终用户单击 Windows 应用程序中找到的链接时，将实例化一个浏览器实例，并启动 www.wrox.com 上的 Wrox 网站。

## 为应用程序添加更多 IE 类型功能

在前一个示例中，你直接在 Windows Forms 应用程序中使用了 WebBrowser 控件，你可能会注意到，当你单击页面中包含的链接时，TextBox 控件中的文本不会更新以显示你在浏览过程中所在的精确位置的 URL。你可以通过监听来自 WebBrowser 控件的事件并向控件添加处理程序来修复此问题。

