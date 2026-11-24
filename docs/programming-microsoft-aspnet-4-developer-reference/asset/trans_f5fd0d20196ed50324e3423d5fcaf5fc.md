

| 方法 | 描述 |
| :--- | :--- |
| Write | 将内容写入基础输出流。该方法可以写入字符串、单个字符或字符数组，以及对象。不过，在这种情况下，写入的是对象 `ToString` 方法的输出。 |
| WriteFile | 将指定文件（或其部分）直接写入输出流。文件可以通过其路径或 Win32 句柄（一个 `IntPtr` 对象）来标识。在处理非常大的文件时，该方法可能会失败。（有关此方法的引用，请参见本章后面。） |
| WriteSubstitution | 允许页面片段被替换并发送到输出缓存。（我们将在第 18 章中更详细地介绍此方法。） |

## Output Caching Features

`HttpResponse` 类拥有多个方法，可使其表示的页面响应依赖于文件或缓存项的更改。方法 `AddFileDependency` 和 `AddCacheItemDependency`（及其处理多个依赖项的版本）会在当指定文件（或多个文件）或缓存项（或多个缓存项）被修改时使页面响应失效。

这是一种简单的编程式页面输出缓存形式，不如我们将在第 18 章中考察的 API 强大，但仍值得一看。第 18 章中讨论的 API 更为优越，因为它允许你控制页面响应的缓存方式，同时为缓存输出指定持续时间，或许还包括位置。

方法 `AddCacheDependency` 完善了该功能，因为它使你能够将页面响应依赖于应用程序可用的任何依赖项对象，包括自定义依赖项对象。有关自定义依赖项对象的更多详细信息，请参见第 18 章。

## Large File Transmission

如你所见，有三种方法可以将潜在的大块数据写入输出流：`BinaryWrite`、`WriteFile` 和 `TransmitFile`。在这三种方法中，`TransmitFile` 是最稳定、最可靠的，尽管对于大多数文件，你不会注意到任何显著差异。

`WriteFile` 和 `BinaryWrite` 方法都似乎非常适合将二进制数据流式传输到客户端。但是，如果用于处理非常大的文件，两者都可能给 Web 服务器内存带来压力。为什么？因为这两种方法都会将整个数据块（文件内容或字节数组）加载到 Web 服务器内存中。对于大文件，这可能会导致严重问题，最终可能导致 ASP.NET 进程回收。`TransmitFile` 方法旨在优雅地绕过该问题。它将输出直接从文件发送到 ASP.NET ISAPI 扩展，然后再发送到客户端，而无需向 ISAPI 扩展传递一个巨大的字符串。

> > 注意 虽然 TransmitFile 使大文件下载比以往任何时候都更稳定并修复了回收问题，但它远非解决跟踪和恢复大文件下载问题的完整方案。例如，如果下载失败，无论出于何种原因，TransmitFile 只能从头开始重新启动。以下网站上的文章讨论了解决该问题的更好方法：http://www.devx.com/dotnet/Article/22533.

## The HttpRequest Object

`HttpRequest` 对象将代表传入 Web 请求的 HTTP 数据包中包含的所有信息分组。各种 HTTP 标头、查询字符串或表单输入字段、路径和 URL 信息的内容被组织在一系列集合和其他临时对象中，以便轻松有效地进行编程访问。`HttpRequest` 对象在 ASP.NET 开始处理 Web 请求时即被填充，并通过 `HttpContext` 的 `Request` 属性提供。

`HttpRequest` 公开了相当数量的属性，是从 ASP 到 ASP.NET 过渡过程中得到显著丰富的对象之一。

### HttpRequest 类的属性

类属性可以根据其包含的信息类型分为三组：请求类型、客户端数据和连接。

### 关于请求的信息

表 16-12 列出了定义所发出请求类型的属性。

| 属性 | 描述 |
|---|---|
| AcceptTypes | 获取一个字符串数组，表示客户端为指定请求支持的 MIME 类型列表。 |
| AnonymousID | 指示匿名用户的 ID（如果有）。该标识指的是由 AnonymousIdentification 模块生成的字符串，与 IIS 匿名用户的标识无关。 |
| Browser | 获取一个 `HttpBrowserCapabilities` 对象，该对象包含有关客户端浏览器功能的信息。 |
| ContentEncoding | 获取或设置表示客户端字符集的 `Encoding` 对象。如果指定，此属性将替代 ASP.NET 默认编码。 |
| ContentLength | 获取客户端发送的内容长度（以字节为单位）。 |
| ContentType | 获取或设置传入请求的 MIME 内容类型。 |
| CurrentExecutionFilePath | 获取请求的当前虚拟路径，即使客户端通过 Execute 或 Transfer 被重定向到另一页。另一方面，`FilePath` 属性始终返回最初请求页面的路径。 |
| FilePath | 获取当前请求的虚拟路径。在服务器端页面重定向的情况下，该路径不会更改。 |
| HttpMethod | 获取表示请求所用 HTTP 方法的字符串。值为 GET、POST 或 HEAD。 |
| RequestType | 获取或设置表示用于发出请求的 HTTP 命令的字符串。可以是 GET 或 POST。 |
| TotalBytes | 获取输入流中的总字节数。此属性与 `ContentLength` 不同，因为它还包括标头。 |
| UserAgent | 获取标识浏览器的字符串。此属性获取用户代理标头的原始内容。 |

匿名 ID 通常通过 cookie 传输（其默认名称为 ASPXANONYMOUS），用于为未经身份验证的用户提供标识，主要用于用户配置文件功能。匿名 ID 是一个 GUID，以明文形式传输。它与身份验证和安全无关；它只是一种跟踪未注册用户在站点中移动的方式。（有关配置文件，请参见第 7 章；有关用户身份验证，请参见第 19 章“ASP.NET 安全”。）

最初，`CurrentExecutionFilePath` 和 `FilePath` 共享相同的内容——所请求的 URL。但是，在服务器端重定向的情况下，`CurrentExecutionFilePath` 的值会自动更新。你应该检查 `CurrentExecutionFilePath` 以获取有关目标 URL 的最新信息。

`HttpBrowserCapabilities` 对象在一个位置分组了标识许多浏览器功能的值，包括对 ActiveX 控件、脚本语言、框架、cookie 等的支持。当请求到达时，会使用用户代理信息来识别请求的浏览器，并创建 `HttpBrowserCapabilities` 类的实例，用特定于浏览器的信息填充它。这些信息绝不是由浏览器动态设置的；相反，它是从脱机服务器端存储库中检索的。

### 来自客户端的信息

表 16-13 列出了 `HttpRequest` 属性，这些属性公开了 ASP.NET 页面可能希望用于服务器端处理的客户端数据。下表包括例如 cookie、表单和查询字符串集合。

### **表 16-13 描述客户端数据的属性**

| 属性 | 描述 |
|---|---|
| ClientCertificate | 获取一个 `HttpClientCertificate` 对象，其中包含有关客户端安全证书设置的信息（如果有）。证书对象封装了诸如证书编号、有效期和颁发者等信息。 |
| Cookies | 获取表示客户端发送的所有 cookie 的集合。cookie 由 `HttpCookie` 对象标识。 |
| Files | 获取客户端上传文件的集合。该属性要求 HTTP Content-Type 标头设置为 multipart/form-data。 |
| Filter | 获取或设置一个基于 Stream 的对象，所有接收到的 HTTP 输入都通过该对象传递。过滤后的输入是通过 `InputStream` 读取的任何内容。 |
| Form | 获取一个名称-值集合，其中包含所发布表单中输入字段的值。当 Content-Type 标头为 application/x-www-form-urlencoded 或 multipart/form-data 时，会填充该集合。 |
| Headers | 获取一个名称-值集合，其中包含请求中的所有标头值。 |
| InputStream | 获取一个 `Stream` 对象，表示传入 HTTP 内容正文的内容。 |
| Params | 获取一个名称-值集合，它是四个其他类似集合的并集：`QueryString`、`Form`、`ServerVariables` 和 `Cookies`。 |
| QueryString | 获取一个名称-值集合，包含客户端发送的所有查询字符串变量。 |
| ServerVariables | 获取一个名称-值集合，其中包含 Web 服务器定义的变量集合。 |
| UserHostAddress | 获取远程客户端的 Internet Protocol (IP) 地址。 |
| UserHostName | 获取远程客户端的 Domain Name System (DNS) 名称。 |
| UserLanguages | 获取一个字符串数组，表示客户端为指定请求接受的语言列表。语言从 Accept-Language 标头读取。 |

`Params` 集合合并了四个不同但同质的集合——`QueryString`、`Form`、`ServerVariables` 和 `Cookies`——它复制了每个集合中包含的信息。集合的添加顺序如下：`QueryString`、`Form`、`Cookies`，最后是 `ServerVariables`。

### 关于连接的信息

**表 16-14 描述连接的属性**

| 属性 | 描述 |
|---|---|
| ApplicationPath | 获取当前应用程序的虚拟路径。 |
| IsAuthenticated | 指示用户是否已通过身份验证。 |
| IsLocal | 指示是否为本地请求。 |
| IsSecureConnection | 指示连接是否正在通过使用 HTTPS 的安全套接字层 (SSL) 进行。 |
| LogonUserIdentity | 获取一个对象，表示当前用户在 IIS 网关处登录时的 Windows 标识。 |
| Path | 获取当前请求的虚拟路径。 |
| PathInfo | 获取所请求资源的其他路径信息（如果有）。该属性返回 URL 后面的任何文本。 |
| PhysicalApplicationPath | 获取当前应用程序根目录的文件系统路径。 |

