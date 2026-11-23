

在此示例中，您将 System.IO 命名空间中的 StreamReader 类连接到网络流。这允许您通过使用更高级别的方法（例如 ReadLine()）以文本形式从流中获取数据。这是第 29 章“操作文件和注册表”中所述观点的绝佳示例，该观点阐述了将数据移动抽象为流概念的好处。图 24-1 显示了运行此示例代码的结果。

![](img/70ec1e507fa16a933b9a183760a019c9_700_0.png)

### 图 24-1

WebClient 类还具有 OpenWrite() 方法。该方法返回一个可写流，用于将数据发送到 URI。您还可以指定用于将数据发送到主机的方法；默认方法为 POST。以下代码片段假设本地计算机上有一个名为 accept 的可写目录。该代码将在目录中创建一个名为 newfile.txt 的新文件，内容为 Hello World：

```csharp
WebClient webClient = new WebClient();
Stream stream = webClient.OpenWrite("http://localhost/accept/newfile.txt", "PUT");
StreamWriter streamWriter = new StreamWriter(stream);
streamWriter.WriteLine("Hello World!");
streamWriter.Close();
```

## 上传文件

WebClient 类还提供 UploadFile() 和 UploadData() 方法。当您需要发布 HTML 表单或上传整个文件时，请使用这些方法。UploadFile() 根据本地文件名将文件上传到指定位置，而 UploadData() 则将作为字节数组提供的二进制数据上传到指定 URI（还有一个 DownloadData() 方法用于从 URI 检索字节数组）：

```csharp
WebClient client = new WebClient();
client.UploadFile("http://www.ourwebsite.com/NewFile.htm",
    "C:\\WebSiteFiles\\WebFile.htm");
byte[] image;
// code to initialize Image so it contains all the binary data for
// some jpg file
client.UploadData("http://www.ourwebsite.com/NewFile.jpg", image);
```

尽管 WebClient 类非常易于使用，但其功能非常有限。特别是，您无法使用它来提供身份验证凭据——上传数据时的一个特殊问题是，许多网站在未进行身份验证的情况下不会接受上传的文件！可以向请求添加标头信息并检查响应中的任何标头，但这仅在非常通用的意义上成立——没有针对任何特定协议的专门支持。这是因为 WebClient 是一个非常通用的类，旨在使用任何协议来发送请求和接收响应（例如 HTTP 或 FTP）。它无法处理特定于任何单一协议的功能，例如特定于 HTTP 的 Cookie。要利用这些功能，您需要使用基于 System.Net 命名空间中另外两个类（WebRequest 和 WebResponse）的一组类。

## WebRequest 和 WebResponse 类

WebRequest 类表示要发送到特定 URL 的信息请求。URI 作为参数传递给 Create() 方法。WebResponse 表示您从服务器检索的数据。通过调用 WebResponse.GetResponse() 方法，您实际上将请求发送到 Web 服务器并创建一个 WebResponse 对象来检查返回数据。与 WebClient 对象一样，您可以获取一个流来表示数据，但在这种情况下，您使用 WebResponse.GetResponseStream() 方法。

本节简要讨论了 WebRequest、WebResponse 和其他相关类支持的其他一些领域。

您首先使用这些类下载一个网页，这与之前的示例相同，但使用的是 WebRequest 和 WebResponse。在此过程中，您将发现涉及的类层次结构，然后了解如何利用此层次结构支持的额外 HTTP 功能。

以下代码显示您需要对 BasicWebClient 示例进行的修改，以使用 WebRequest 和 WebResponse 类：

```csharp
public Form1()
{
    InitializeComponent();

    WebRequest wrq = WebRequest.Create("http://www.reuters.com");
    WebResponse wrs = wrq.GetResponse();
    Stream strm = wrs.GetResponseStream();
    StreamReader sr = new StreamReader(strm);
    string line;

    while ((line = sr.ReadLine()) != null)
    {
        listBox1.Items.Add(line);
    }

    strm.Close();
}
```

在代码示例中，您首先实例化一个表示 Web 请求的对象。您不是使用构造函数来执行此操作，而是调用静态方法 WebRequest.Create()。如您在本章后面部分（参见“Web 类和 Web 响应层次结构”部分）详细了解的那样，WebRequest 类是支持不同网络协议的类层次结构的一部分。为了获取请求类型的正确对象的引用，已实现一个工厂机制。WebRequest.Create() 方法将为给定协议创建相应的对象。

HTTP 协议的一个重要部分是能够随请求和响应流一起发送大量标头信息。此信息可以包括 Cookie 以及发送请求的特定浏览器的详细信息（用户代理）。正如您所料，.NET Framework 为访问最重要的数据提供了完全支持。WebRequest 和 WebResponse 类为读取标头信息提供了一些支持。但是，两个派生类提供了其他特定于 HTTP 的信息：HttpWebRequest 和 HttpWebResponse。

如您将在“WebRequest 和 WebResponse 类层次结构”部分中详细了解的那样，使用 HTTP URI 创建 WebRequest 会生成一个 HttpWebRequest 对象实例。由于 HttpWebRequest 派生自 WebRequest，因此在需要 WebRequest 的任何地方都可以使用新实例。此外，您可以将实例强制转换为 HttpWebRequest 引用，并访问特定于 HTTP 协议的属性。同样，在处理 HTTP 时，GetResponse() 方法调用实际上会将 HttpWebResponse 实例作为 WebResponse 引用返回。同样，您可以执行简单的强制转换来访问特定于 HTTP 的功能。

您可以通过在 GetResponse() 方法调用之前添加以下代码来检查一些标头属性：

```csharp
WebRequest wrq = WebRequest.Create("http://www.reuters.com");
HttpWebRequest hwrq = (HttpWebRequest)wrq;
listBox1.Items.Add("Request TimeOut (ms) = " + wrq.Timeout);
listBox1.Items.Add("Request Keep Alive = " + hwrq.KeepAlive);
listBox1.Items.Add("Request AllowAutoRedirect = " + hwrq.AllowAutoRedirect);
```

Timeout 属性以毫秒为单位指定，默认值为 100,000。您可以设置 Timeout 属性来控制 WebRequest 对象在抛出 WebException 之前等待响应的时间。您可以检查 WebException.Status 属性以查看异常的原因。此枚举包括超时、连接失败、协议错误等状态代码。

KeepAlive 属性是 HTTP 协议的特定扩展，因此您通过 HttpWebRequest 引用访问此属性。KeepAlive 允许多个请求使用同一连接，从而在后续请求中节省关闭和重新打开连接的时间。此属性的默认值为 true。

AllowAutoRedirect 属性也特定于 HttpWebRequest 类。使用此属性来控制 Web 请求是否应自动跟随来自 Web 服务器的重定向响应。同样，默认值为 true。如果您只想允许有限数量的重定向，则将 HttpWebRequest 的 MaximumAutomaticRedirections 属性设置为所需数量。

尽管请求和响应类将大多数重要标头作为属性公开，但您也可以使用 Headers 属性本身来查看整个标头集合。在 GetResponse() 方法调用之后添加以下代码，以将所有标头放入 ListBox 控件中：

```csharp
WebRequest wrq = WebRequest.Create("http://www.reuters.com");
WebResponse wrs = wrq.GetResponse();
WebHeaderCollection whc = wrs.Headers;

for(int i = 0; i < whc.Count; i++)
    listBox1.Items.Add(String.Format("Header {0}: {1}",
        whc.GetKey(i), whc[i]));
}
```

此示例代码生成图 24-2 中所示的标头列表。

![](img/70ec1e507fa16a933b9a183760a019c9_702_0.png)

### 图 24-2

