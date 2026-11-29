

您从系统内存写入到实际 TCP/IP 连接的消息。刷新输出流后，您可以在 Socket 实例上调用 getInputStream() 以获取一个流，服务器将通过该流发送 HTTP 响应。如果在请求中包含“Connection: close”头字段，那么您应该能够通过简单地从输入流读取直到流结束来获取完整响应（请注意，此流包含完整响应，包括头部和主体，而 HttpURLConnection 的输入流仅提供主体）。

## 1.36. 编写一个简单的 Web 服务器。具体来说，编写一个满足以下一项或多项要求的 Java 程序，具体要求由您的指导教师指定：

- (a) 编写一个服务器，在端口 8080（或指导教师指定的其他端口）上监听 HTTP 请求，并且一次只接受一个请求。使用 Java API 中 java.net 包的类可以相对容易地实现这一点。特别是，代码的第一行

```
ServerSocket mySocket = new ServerSocket(8080);
Socket yourSocket = mySocket.accept();
```

在运行此代码的机器上创建一个监听端口 8080 的套接字。第二行则导致程序监听到此端口的连接。在建立到该端口的连接之前，程序不会执行 accept() 调用后面的代码行。建立连接后，yourSocket 将提供与连接程序的通信。具体来说，此对象上的 getInputStream() 方法将返回一个可读取的流，以获取正在发送的 HTTP 请求，而 getOutputStream() 将返回一个流，服务器程序可以向其写入响应。如果从浏览器接收到有效的 HTTP/1.1 请求（如 RFC 2616 中指定）文档，您的服务器应返回带有短文本文档（如“Success”）的“200 (OK)”响应。否则，发送带有状态码 404 (Not Found) 和提供进一步信息的短文本文档（如“Failure ...”）的响应。在任一情况下，响应应至少包含头字段 Date、Content-Type（值为“text/plain”）和 Content-Length。在写入完整响应后，不要忘记刷新输出。然后，您可以在 yourSocket 上调用 close()，随后调用 accept() 以等待下一个连接。您的服务器可以以这种方式继续迭代，直到被终止。通过启动程序（首先确保没有其他使用端口 8080 的程序，例如 Tomcat，正在运行）然后浏览到 http://localhost:8080/ 和 http://localhost:8080/fail 来测试您的程序。访问第一个 URL 应该显示您的成功响应；第二个应该失败。（提示：HTTP/1.1 规范 [RFC2616] 的第 3.3.1 节要求 Web 服务器生成的 Date 头字段值遵循特定格式。您可以使用以下代码生成一个表示当前日期和时间的 String dateTime，并采用适当的格式化：

```
import java.util.Date;
import java.util.Locale;
import java.util.TimeZone;
import java.text.SimpleDateFormat;
import java.text.DateFormatSymbols;
...
```

```
SimpleDateFormat formatter =
new SimpleDateFormat("E, dd MMM yyyy HH:mm:ss zzz",
new DateFormatSymbols(Locale.US));
formatter.setTimeZone(TimeZone.getTimeZone("GMT"));
String dateTime = formatter.format(new Date());
```

- (b) 修改 (a) 中描述的服务器程序，使得如果 HTTP 请求的 Request-URI 对应于服务器文件系统中的某个文件，则服务器将返回该文件。否则，服务器应像以前一样返回 404 响应。特别是，如果 Request-URI 为 /filename.ext 的形式，并且服务器运行目录中存在名为 filename.ext 的文件，则应在响应中返回该文件。为简单起见，您可以假设每个请求的文件都是面向字符的（而不是将文件视为字节流的更一般情况）。响应中应适当设置 Date、Content-Type 和 Content-Length 头字段。java.net.URLConnection 类的静态方法 getFileNameMap() 可用于获取 java.net.FileNameMap，后者又提供 getContentTypeFor() 方法，该方法将文件名映射到相应的 MIME 类型。Content-Type 头字段的值。MIME 类型适合用作 Content-Type 头字段的值。可以通过在服务器运行目录中创建名为 test1.txt 和 test2.txt 的小文本文件，然后使用 http://localhost:8080/test1.txt 等 URL 浏览这些文件来生成文本文件。Mozilla 的 View/Page Info 弹出窗口中的文件字段将显示文档的 MIME 类型。

- (c) 修改您的服务器以生成通用日志格式的访问日志。输出客户端的 IP 地址而不是主机名，并为用户名字段输出连字符 (-)。日期和时间可以使用以下格式化程序生成：

```
SimpleDateFormat formatter =
new SimpleDateFormat("dd/MM/yyyy:HH:mm:ss Z",
new DateFormatSymbols(Locale.US));
```

将日志写入名为 access.log 的文件。确保在每次向日志文件输出后刷新缓冲区，以便每次访问都立即在文件中可见。

## 标记语言

### XHTML 1.0

上一章介绍了计算机如何通过 Internet 通信，特别是作为万维网的一部分。它还讨论了 Web 浏览器和服务器的功能。虽然许多类型的信息可以在浏览器和服务器之间通信，但大多数文档都是使用超文本标记语言 (HTML) 编写的，这是本章的主要重点。

实际上，HTML 并非单一语言，而是多年来不断发展的一组相关语言的统称。我们将介绍这个家族中较新的成员之一，XHTML 1.0。为了充分理解 XHTML，您需要对另一种语言——可扩展标记语言 (XML) 有一定了解。因此，我们还将介绍足够的 XML 内容，以便您能够理解 XHTML 1.0 的正式定义。XML 在其他上下文中也很重要；后续章节（尤其是第 7 章）将介绍更多 XML 细节。

本章将首先通过一个简单的 HTML 示例入手。接着，您将了解 HTML 的历史、HTML 标准为何重要，以及为何我们要学习 XHTML 1.0 而非其他版本的 HTML。之后，将介绍 XHTML 1.0 的许多基本特性。随后，将介绍 XML 及其与 XHTML 的关系。博客案例研究以及 XHTML、XML 和浏览器对 HTML 处理的一些关键在线参考资料收录在本章末尾。

完成本章后，您应该能够：

- 使用各种 HTML 元素创建符合标准的静态 HTML 文档。
- 知道在哪里可以找到 HTML 和 XML 的参考定义，并能够理解（至少大部分）这些定义。
- 通过查阅 XML 文档类型定义，判断 XHTML 文档在语法上是否正确。
- 描述 HTML 的部分历史以及 HTML、XML 和 XHTML 之间的关系。
- 讨论在 Web 开发中遵循标准的利弊。

### 2.1 HTML 简介

在进一步介绍超文本标记语言之前，让我们先简要查看一个小示例文件，以便更具体地理解 HTML 的语法和语义。

图 2.1 展示了一个 HTML “Hello World！”文档。图 2.2 显示了如果使用前一章讨论的 Mozilla 浏览器打开此文档时的外观（该图可能看起来不太像浏览器窗口，因为工具栏和菜单

```
<!DOCTYPE html
PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
HelloWorld.html
</title>
</head>
<body>
<p>
Hello World!
</p>
</body>
</html>
```

图 2.1 “Hello World！”HTML 文件。

此文档（如同每个 HTML 文档一样）包含两类信息：

- 由尖括号标记分隔符（< 和 >）以及这些分隔符之间的文本组成的标记及其包含的信息。
- 文档的字符数据，即标记标签之外的所有内容，通常是浏览器打算显示的信息。在此示例中，字符数据包括字符串 HelloWorld.html 和 Hello World！以及一些空白字符。

“Hello World！”文档中出现的第一个标签（以 <!DOCTYPE 开头的标签）是一种称为文档类型声明的特殊标记信息。我们稍后将详细介绍此声明。目前，只需注意，此标签的主要功能之一是标识用于编写文件其余部分的特定 HTML 版本。在此示例中，该文件使用 XHTML 1.0 Strict 版本编写。此版本与其他 HTML 版本的关系将在第 2.2.2 节中讨论。

“Hello World！”文档中文档类型声明之后的所有内容——即从 <html 开始的文本——称为文档实例。每个标签

![](img/c6d57da9075e1512a2e36abf96b9b0f2_73_0.png)

图 2.2 由 Web 浏览器打开时“Hello World！”文档的外观。

