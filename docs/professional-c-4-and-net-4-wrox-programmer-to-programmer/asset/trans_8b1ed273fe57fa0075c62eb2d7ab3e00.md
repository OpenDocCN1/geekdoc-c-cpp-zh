

```csharp
// rss -> http://localhost:8732/Design_Time_Addresses/SyndicationService/
// Feed
// atom -> http://localhost:8732/Design_Time_Addresses/SyndicationService/
// Feed?format=atom
string query = WebOperationContext.Current.IncomingRequest.
    UriTemplateMatch.QueryParameters["format"];
SyndicationFeedFormatter formatter = null;
if (query == "atom")
{
    formatter = new Atom10FeedFormatter(feed);
}
else
{
    formatter = new Rss20FeedFormatter(feed);
}
return formatter;
}
}
```

代码片段 SyndicationService/Formula1Feed.cs

当你在 Visual Studio 2010 内启动服务时，WCF 服务主机将启动以托管服务，你可以使用 URL 参数 ?from=1970/1/1&to=1971/1/1 在 Internet Explorer 中查看馈送结果，如图 47-4 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1454_0.png)

图 47-4

使用对服务的默认请求时，将返回 RSS 馈送。以下是带有 rss 根元素的 RSS 馈送摘录。使用 RSS 时，Title 属性被翻译为 title 元素，Description 属性对应 description 元素。包含 SyndicationPerson 的 SyndicationFeed 的 Authors 属性使用电子邮件地址创建 managingEditor 元素。使用 RSS 时，item 的 description 元素的内容被编码：

```
<?xml version="1.0" encoding="utf-8"?>
<rss version="2.0" xmlns:a10="http://www.w3.org/2005/Atom">
<channel>
<title>Formula Formula results</title>
<description>Sample Formula i:</description>
<language>en-us</language>
<managingEditor>web@christiannagel.com</managingEditor>
<lastBuildDate>Sat, 25 Jul 2009 11:25:31 0200</lastBuildDate>
<category>Formula</category>
<generator>Pro 4.0 Sample Feed Generator</generator>
<item>
<title>G. South Africa</title>
<description>a10:ptg;a4x; a11:h3gt;South Africa, 07.03.1970alt;/h3gt;
&a4x;a11:bgt;Winner: Jack Brahamalt;/bgt;&a4x;a11:pgt;
</description>
</item>
</channel>
</rss>
```

使用查询 ?from=1970/1/1&to=1971/1&format=atom 将返回 Atom 格式的馈送，结果如所示。根元素现在是 feed 元素；Description 属性变为 subtitle 元素，Author 属性的值与之前显示的 RSS 馈送完全不同。Atom 允许内容未编码。你可以轻松找到 XHTML 元素：

```
<feed xml:lang="en-us" xmlns="http://www.w3.org/2005/Atom">
<title type="text">Formula results</title>
<subtitle type="html">Sample Formula Feed</subtitle>
<id>tag:925e47-a4a0-d2c9-9be8-f1c5900d74e7</id>
<updated>2009-07-25T11:44:01Z-02:00</updated>
<category term="Formula"/>
<author>
<name>Christian Nagel</name>
<uri>http://www.christiannagel.com</uri>
<email>web@christiannagel.com</email>
</author>
<generator>Pro 4.0 Sample Feed Generator</generator>
<entry>
<id>uid:c1928e7-a4a0-d2c9-9be8-f196d0bf747e</id>
<title type="text">G. South Africa</title>
<updated>2009-07-25T09:44.05Z</updated>
<content type="xhtml">
<div xmlns="http://www.w3.org/1999/xhtml"><h3>07.03.1970</h3><p><b>Winner: Jack Braham</b></p>
</content>
</entry>
</feed>
```

## 摘要

在本章中，你已了解如何使用 System.ServiceModel.Syndication 命名空间中的类来创建接收馈送的应用程序以及提供馈送的应用程序。馈送 API 支持 RSS 2.0 和 Atom 1.0。随着馈送标准的出现，将提供新格式。你已了解 SyndicationXXX 类独立于生成的格式。

抽象类 SyndicationFeedFormatter 的具体实现定义了使用哪些属性以及它们如何转换为特定格式。

本章结束了本书的通信部分。你已阅读关于直接使用套接字的通信技术以及所提供的抽象层。Windows Communication Foundation 是在多个章节中讨论过的技术。借助消息队列（第 46 章，“消息队列”），WCF 提供断开连接的通信模型。

还有更多内容可读。附录涵盖 Windows API 代码包、面向 Windows 7 和 Windows Server 2008 R2 的 .NET 扩展，以及在这些平台上开发应用程序的指南。

## Windows 7 和 Windows Server 2008 R2 指南

### 本附录包含什么？

- Windows API 代码包
- 重启管理器
- 用户帐户控制
- Windows 7 目录结构
- 命令链接和任务对话框
- 任务栏和跳转列表

本附录为你提供开发面向 Windows 7 和 Windows Server 2008 R2 的应用程序所需了解的信息，以及如何从 .NET 应用程序使用新的 Windows 功能。

> 本附录面向开发者重要的功能。它不涵盖对 Windows 7 用户或 Windows Server 2008 管理员有用的功能。

如果你的应用程序不面向 Windows Vista 或更高版本，你应该注意，虽然 WPF、WCF、WF 和 LINQ 也可用于 Windows XP，但此处涵盖的主题并非如此。此外，某些功能仅适用于 Windows 7。如果你仍面向 Windows XP，你应该注意在 Windows 7 上运行应用程序时的问题，并应特别关注用户帐户控制和目录更改。

### 概述

Windows API 拥有许多公开 Windows 7 和 Windows Server 2008 R2 中可用新功能的新调用；但是，截至 .NET 4 版本，其中许多调用不再从 .NET Framework 提供。Windows API 代码包在此提供帮助，因为它包含封装本机 API 调用的 .NET 类，以便从 .NET 库使用它们。你可以在 .NET 应用程序中使用此库。你可以从 `http://code.msdn.microsoft.com/WindowsAPICodePack` 下载 Windows API 代码包。本附录中的大多数示例都使用此工具包。你可以使用随此工具包提供的库，或将源代码复制到你的应用程序中。通常，此工具包中的类是围绕 Windows API 的薄型封装。

另一个可用于面向 Windows 平台开发应用程序的工具包是 *Windows 软件徽标工具包*。在 Microsoft 下载页面上，你可以找到 Windows 7 客户端软件徽标计划文档和工具包，其中包含有关应用程序获得 Windows 7 软件徽标所需条件的信息。即使你不感兴趣为应用程序获取徽标，此文档和工具包仍然很有趣，因为它解释了应用程序在 Windows 操作系统上被视为行为良好所需的条件。

应用程序获得徽标的要求是什么？以下是要求的简短列表；你可以在 Windows 7 客户端软件徽标文档中获取更多详细信息。

- 应用程序不得包含间谍软件或恶意软件。当然，这是每个应用程序都应满足的要求。有趣的是，这会针对徽标合规性进行验证。
- 不得替换 Windows 资源受保护文件。
- 必须使用 Windows 错误报告 (WER) 报告错误。
- 应用程序必须干净地安装和卸载。有关创建安装程序的信息，请阅读第 17 章，“部署”。安装时应用程序不应强制重新启动。
- 应用程序应安装到正确的文件夹。用户数据不应写入应用程序文件夹。在本附录的“目录结构”部分中，你可以阅读如何查找应用程序和用户数据的正确文件夹。
- 文件和驱动程序必须数字签名。有关如何对应用程序签名的信息，请阅读第 21 章，“安全”。
- 必须支持 64 位系统。这意味着不允许使用 16 位代码。在 64 位系统上运行 32 位应用程序是可以的。对于 .NET 应用程序，你可以将平台配置设置为 Any CPU、x86、x64 或 Itanium。Any CPU 允许你的应用程序在 32 位平台上以 32 位运行，在 64 位平台上以 64 位运行。当你将配置设置为 Any CPU 时，不能在程序集中直接使用平台调用封装本机代码。使用本机代码会将你限制在所使用的本机代码本机 API 调用中，因此 Any CPU 不会在两个版本上都工作。
- 安装时必须进行版本检查，以检查操作系统是否具有所需的最低版本，但不允许检查特定版本。
- 必须遵循用户帐户控制指南。本附录将详细讨论此问题。
- 应用程序不得阻止关机。你可以使用重启管理器在重新启动或故障后将应用程序返回到工作状态。这在“应用程序恢复”部分中讨论。
- 必须支持多用户会话。同一系统上的不同用户应能够使用该应用程序。此要求是由于 Windows 的快速用户切换功能。

### 应用程序恢复

你可能已经看到，某些应用程序在崩溃或系统重新启动后会恢复到先前状态。此类应用程序（例如 Microsoft Office 和 Visual Studio）使用 *应用程序恢复和重启* (ARR) API，该 API 自 Windows Vista 起即为 Windows API 的一部分。

应用程序可以向重启管理器注册，如果应用程序崩溃或无响应（运行至少 60 秒后），Windows 错误报告 (WER) 将重新启动应用程序。应用程序还可以注册恢复，以便在应用程序挂起时将其恢复。

要查看此操作，此示例展示了创建一个简单的 WPF 编辑器。此应用程序在失败时注册重启和恢复。对于读取和写入文件，类 `CurrentFile` 定义 `IsDirty`

