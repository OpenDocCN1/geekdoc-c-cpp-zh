

```csharp
ViewMode = PickerViewMode.Thumbnail,
SuggestedStartLocation = PickerLocationId.DocumentsLibrary
});
picker.FileTypeFilter.Add(".txt");
picker.FileTypeFilter.Add(".md");
StorageFile file = await picker.PickSingleFileAsync();
if (file != null)
{
    IRandomAccessStream streamWithContentType = await
    file.OpenAsync(FileAccessMode.ReadWrite);
    Stream stream = await streamWithContentType.AsStreamForRead();
    using (var reader = new StreamReader(stream))
    {
        text1.Text = await reader.ReadToEndAsync();
    }
}
catch (Exception ex)
{
    var dig = new MessageDialog(ex.Message, "Error");
    await dig.ShowAsync();
}
```

所有 Windows 运行时流类型都可以轻松转换为 .NET 流，反之亦然。下表列出了所需的方法：

| CONVERT FROM | CONVERT TO | METHOD |
| :--- | :--- | :--- |
| IRandomAccessStream | Stream | AsStream |
| IInputStream | Stream | AsStreamForRead |
| IOutputStream | Stream | AsStreamForWrite |
| Stream | IInputStream | AsInputStream |
| Stream | IOutputStream | AsOutputStream |
| Stream | IRandomAccessStream | AsRandomAccessStream |

同时保存对文件的更改。写入流使用扩展方法 AsStreamForWrite 进行转换。现在，可以使用 StreamWriter 类将此流写入。代码片段还将 UTF-8 编码的前导字节写入文件：

```csharp
public async void OnSaveDotnet()
{
    try
    {
        var picker = new FileSavePicker()
        {
            SuggestedStartLocation = PickerLocationId.DocumentsLibrary,
            SuggestedFileName = "New Document"
        };
        picker.FileTypeChoices.Add("Plain Text", new List<string>() { ".txt" });
        StorageFile file = await picker.PickSaveFileAsync();
        if (file != null)
        {
            StorageTransaction tx = await file.OpenTransactedWriteAsync();
            using (var writer = new StreamWriter(tx.Stream.AsStreamForWrite()))
            {
                byte[] preamble = Encoding.UTF8.GetPreamble();
                await stream.WriteAsync(preamble, 0, preamble.Length);
                await writer.WriteAsync(text.Text);
                await writer.FlushAsync();
                tx.Stream.Size = (ulong)stream.Length;
                await tx.CommitAsync();
            }
        }
    }
    catch (Exception ex)
    {
        var dlg = new MessageDialog(ex.Message, "Error");
        await dlg.ShowAsync();
    }
}
```

## 摘要

在本章中，你学习了如何使用 .NET 类从 C# 代码访问文件系统。你已经看到，在这两种情况下，基类都公开了简单但强大的对象模型，使得在这些领域执行几乎任何类型的操作都非常容易。对于文件系统，这些操作包括复制文件；移动、创建和删除文件及文件夹；以及读写二进制文件和文本文件。

你已经了解了如何使用 deflate 算法和 ZIP 文件压缩文件。`FileSystemWatcher` 用于在文件更改时获取信息。你还了解了如何借助共享内存以及命名管道和匿名管道进行通信。最后，你了解了如何将 .NET 流映射到 Windows 运行时流，以便在 Windows 应用中利用 .NET 功能。

在本书的其他一些章节中，你可以看到流的实际应用。例如，第 23 章“网络”使用流在网络上发送数据。读写 XML 文件和流式传输大型 XML 文件在附加章节 2/JSON”中有所示，你可以在线找到。

下一章将介绍网络基础知识以及在网络上发送流。

## 网络

### 本章内容

- 使用 HttpClient
- 操作 IP 地址并执行 DNS 查找
- 使用 WebListener 创建服务器
- 使用 TCP、UDP 和 socket 类进行 socket 编程

### 本章 Wrox.com 代码下载

本章的 Wrox.com 代码下载位于 http://www.wrox.com 的“下载代码”选项卡中。源代码也可在 https://github.com/ProfessionalCSharp/ProfessionalCSharp7 的 Networking 目录中找到。

本章代码分为以下主要示例：

- HttpClientSample
- WinAppHttpClient
- HttpServer
- Utilities
- DnsLookup
- HttpClientUsingTcp
- TcpServer
- WinAppTcpClient
- UdpReceiver
- UdpSender
- SocketServer
- SocketClient

## 网络

本章采用实用的方法介绍网络，结合示例和相关理论及网络概念的讨论。本章不是计算机网络指南，而是 .NET 网络通信使用入门。

本章将向你展示如何使用网络协议创建客户端和服务器。它从最简单的情况开始：向服务器发送 HTTP 请求，并将响应中返回的信息存储起来。

接着，你将了解如何创建 HTTP 服务器，使用实用程序类拆分和创建 URI，并将主机名解析为 IP 地址。你还将了解通过 TCP 和 UDP 发送和接收数据，并学习如何使用 Socket 类。

网络中最感兴趣的两个命名空间是 System.Net 和 System.Net.Sockets。System.Net 命名空间通常涉及更高级别的操作，例如下载和上传文件，以及使用 HTTP 和其他协议发出 Web 请求，而 System.Net.Sockets 包含用于执行较低级别操作的类。当你需要直接使用套接字或协议（如 TCP/IP）时，会发现这些类非常有用。这些类中的方法紧密模仿源自 Berkeley 套接字接口的 Windows 套接字（Winsock）API 函数。你还会发现，本章使用的一些对象位于 System.IO 命名空间中。

### HttpClient 类

HttpClient 类用于发送 HTTP 请求并接收请求的响应。它位于 System.Net.Http 命名空间中。System.Net.Http 命名空间中的类有助于轻松为客户端和服务器使用 Web 服务。

HttpClient 类派生自 HttpMessageInvoker 类。此基类实现了 SendAsync 方法。SendAsync 方法是 HttpClient 类的主力方法。如本节后面所示，此方法有几个派生形式可供使用。顾名思义，SendAsync 方法调用是异步的。这使你能够编写完全异步的系统来调用 Web 服务。

> 警告 HttpClient 类实现了 IDisposable 接口。作为一般准则，实现 IDisposable 的对象应在使用后释放。这对 HttpClient 类也适用。但是，HttpClient 的 Dispose 方法不会立即释放关联的套接字；它会在超时后释放。此超时可能需要 20 秒。由于此超时，使用许多 HttpClient 对象实例可能导致程序耗尽套接字。解决方案：HttpClient 类是为重复使用而构建的。你可以将此类用于许多请求，而无需每次都创建新实例。

#### 发出异步 GET 请求

本章下载代码示例中包含 HttpClientSample。它以不同的方式异步调用 Web 服务。要使用示例中演示的不同方式进行调用，你需要使用命令行参数。

示例代码使用了以下命名空间：

- System
- System.Linq
- System.Net
- System.Net.Http
- System.Net.Http.Headers
- System.Threading
- System.Threading.Tasks

第一个代码片段实例化一个 HttpClient 对象，并将其分配给私有字段 _httpClient 以供重复使用。HttpClient 对象是线程安全的，因此单个 HttpClient 对象可用于处理多个请求。每个 HttpClient 实例维护自己的线程池，因此 HttpClient 实例之间的请求是隔离的。

调用 GetAsync 会向服务器发出 HTTP GET 请求。你传入要调用的方法的地址。GetAsync 调用被重载为接受字符串或 URI 对象。示例调用 Microsoft 的 OData 示例站点 http://services.odata.org，但你可以更改该地址以调用任意数量的 REST Web 服务。

GetAsync 调用返回一个 HttpResponseMessage 对象。HttpResponseMessage 类表示包括标头、状态和内容的响应。检查响应的 IsSuccessfulStatusCode 属性可告知你请求是否成功。成功调用后，返回的内容将使用 ReadAsStringAsync 方法作为字符串检索（代码文件 HttpClientSample/HttpClientSamples.cs）：

```csharp
private const string NorthwindUrl =
    "http://services.data.org/Northwind/Northwind.svc/Regions*";
private const string IncorrectUrl =
    "http://services.data.org/Northwind/Northwind.svc/Regions*";

private HttpClient _httpClient;
public HttpClient HttpClient
{
    _httpClient ?? (_httpClient = new HttpClient());
}

private async Task GetDataSimpleAsync()
{
    HttpResponseMessage response = await HttpClient.GetAsync(NorthwindUrl);
    if (response.IsSuccessStatusCode)
    {
        Console.WriteLine($"Response Status Code: {(int)response.StatusCode} " +
            $"{response.ReasonPhrase}");
        string responseBodyAsText = await response.Content.ReadAsStringAsync();
        Console.WriteLine($"[Received payload of {responseBodyAsText.Length} characters]");
        Console.WriteLine();
        Console.WriteLine(responseBodyAsText);
    }
}
```

