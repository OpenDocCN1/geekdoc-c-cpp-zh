

## 1.2.2 URLs and DNS

### DNS

全球范围内，人类可读名称与 Web 服务器 IP 地址之间的映射。

虽然 TCP/IP 使用的 IP 地址能够唯一标识 Internet 上的计算机，但人们不容易记住。为了解决这个问题，创建了一个称为 **域名系统（Domain Name System，DNS）** 的层。DNS 允许用户输入 Web 服务器的纯文本名称，系统会查找该 Web 服务器的 IP 地址并连接到它。

这种用于 Web 服务器的纯文本名称称为 **主机名（host name）**。（多个主机名，例如 images.google.com 和 mail.google.com，可以存在于一个总体域名中，例如 google.com。）企业和其他用户可以为自己的网站购买域名，因此 Internet 上的用户可以在浏览器中输入主机名并连接到公司的网站。一组已知的主服务器充当 **根 DNS 服务器（root DNS servers）**，为 Internet 的其余部分提供名称 / IP 地址映射。

DNS 允许用户输入 Web 服务器的纯文本名称，系统会查找该 Web 服务器的 IP 地址并连接到它。

主机名成为用户在 Web 浏览器中输入以请求特定网站或文档的较长文本字符串的一部分。这个较长的字符串称为统一资源定位符或 **URL**。URL 包含 Web 上特定文档的完整描述。例如：

```
http://www.aw-bc.com/info/regesstepp/index.html
```

协议 主机 路径

URL 以 **http**、**ftp** 或 **mailto**（电子邮件）等协议开头。URL 还包含主机名，后跟该 Web 服务器上文件或文档的路径。

许多主机名以 **www** 开头，但这仅仅是惯例，既不是必需的，也不是任何技术标准的一部分。域名末尾的后缀，例如 **.com** 或 **.org**，称为 **顶级域（top-level domain）**。顶级域大致按地理位置、组织类型和内容组织网站，例如 **.com**（商业）、** .edu**（教育）、** .gov**（政府网站）、** .fr**（法国）、** .cn**（中国）、** .au**（澳大利亚）等等。

顶级域的一个问题是 **.com** 后缀可能变得过于流行，反而适得其反。许多 Web 用户认为每个网站的名称都必须以 **.com** 结尾。这与 20 世纪 90 年代末 Web 迅速普及有关，通常被称为 **dot-com 热潮**。在热潮期间，许多网站购买了 **.com** 域名，尽管它们并非用于商业目的。大多数人正是在那时发现并开始使用 Web，因此大多数人认为 **.com** 是唯一合法的后缀。

URL 可选地包含其他信息。例如，URL 可以以 **锚点（anchor）** 结尾，指定跳转到文档中的特定位置。URL 还可以指定用于连接到服务器的 TCP 端口。（如果省略端口，浏览器使用标准 Web 端口 80。）以下 URL 演示了这些功能：

```
http://www.textpad.com/download/index.html#downloads
```

锚点

```
http://www.cs.washington.edu:8080/secret/money.txt
```

端口

URL 可能比这更复杂，包括传递称为查询字符串参数的信息，但我们将在后面的章节中讨论这一点。

## 1.2.3 超文本传输协议（HTTP）

TCP 是一种强大的协议，但万维网在 TCP 之上又添加了一层，以帮助获取和查看网页。超文本传输协议（简称 HTTP）是计算机可以发送到服务器以请求文件的一组命令。HTTP 命令包括：

- GET：从服务器请求特定文件或资源。
- POST：向服务器提交信息。
- PUT：将文件上传到服务器。
- HEAD：从服务器请求有关文件的信息，但不包括文件的全部内容。

当你在 Web 浏览器中请求页面时，浏览器会向相应的 Web 服务器发送 GET 消息。服务器返回页面，你的浏览器显示它。为了说明 Web 浏览器并没有那么神奇，我们可以从哑终端模拟 Web 浏览器的行为。如果你打开命令提示符（Windows）或终端（Mac 或 Linux），可以输入类似示例 1.1 中所示的命令来获取网页；终端提示符由 $ 表示；用户输入的命令以粗体显示。

```
$ telnet www.cs.washington.edu 80
Trying 128.208.3.88...
Connected to 128.208.3.88 (128.208.3.88).
Escape character is '^]'.
GET /index.html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 ...">
<html><title>University of Washington Computer Science</title>
...
</body></html>
Connection closed by foreign host.
```

### 示例 1.1 获取网页的 Telnet 会话

第一个命令运行原始终端程序 telnet，并指示它连接到 URL www.cs.washington.edu 上 TCP 端口 80 的 Web 服务器。连接建立后，我们输入 HTTP GET 命令以检索名为 /index.html 的文档。上面的文档文本（由 ... 缩短）会发送回我们的终端，然后服务器断开与我们的连接。

HTTP 被称为无状态协议，计算机和 Web 服务器之间没有持久连接。计算机请求文档，服务器将其发送回来。如果计算机和服务器希望进行更长期的通信（例如登录电子商务网站并购买商品），这必须通过本书后面将学习的其他高级 Web 技术来模拟。

当你从 Web 服务器请求文档时，它会将该文档发送回给你（如果存在），并附带一个称为 HTTP 状态码的数字。HTTP 状态码指示你的请求是否成功。你在浏览 Web 时可能已经见过其中一些状态码。表 1.2 显示了几种常见的 HTTP 状态码。

### 表 1.2 常见 HTTP 状态码

| 代码 | 含义 |
| --- | --- |
| 200 | OK |
| 301-303 | 页面已移动（临时或永久） |
| 403 | 你被禁止访问此页面 |
| 404 | 页面未找到 |
| 500 | 服务器遇到内部错误 |

在上面的 Telnet 示例中，错误代码不会显示在屏幕上，但如果返回的错误代码不是 200（OK），你的浏览器会显示错误消息，如图 1.3 所示。

![](img/b9238616310716971170a44e5b96fc70_27_0.png)

### 图 1.3 浏览器中的 HTTP 错误 404

有些网站在 404 未找到错误上会显示精巧或有趣的错误消息，例如 homestarrunner.com。尝试访问该网站并输入一个虚假的页面 URL，看看会发生什么。

### MIME 类型

Internet 上传输的数据有多种类型，包括文本、图像、音频、视频等。许多 Web 协议使用称为 MIME 类型（或 Internet 媒体类型）的两部分标识符来对每种数据类型进行分类。每个 MIME 类型由斜杠 / 分隔的广义类型和子类型组成。例如，MIME 类型 image/jpeg 表示 JPEG 图像，通常存储在 .jpg 文件中。

表 1.3 列出了几种常见的 MIME 类型。更完整的 MIME 类型列表可以在本章的参考资料部分找到。你不需要知道 MIME 类型即可进行基本的 Web 编程，但偶尔你需要指定资源的 MIME 类型才能访问它。例如，当我们将网页链接到样式信息和脚本代码时，我们将指定 CSS 和 JavaScript 语言的 MIME 类型。

### 表 1.3 常见 MIME 类型

| MIME 类型 | 文件扩展名 | 描述 |
|---|---|---|
| application/octet-stream | .exe | 可执行程序 |
| audio/mpeg | .mp3, .mpg | MPEG 或 MP3 音乐 |
| image/gif | .gif | GIF 图像 |
| image/jpeg | .jpg | JPEG 图像 |
| image/png | .png | PNG 图像 |
| multipart/form-data | | Web 表单数据 |
| text/css | .css | 样式表 |
| text/html | .html, .htm, .php | 网页 |
| text/javascript | .js | JavaScript 程序 |
| text/plain | .txt | 纯文本数据 |
| text/xml | .xml | XML 格式数据 |
| video/quicktime | .qt, .mov | Apple QuickTime 电影 |

## 1.2.4 Web 语言

用于描述和格式化 Web 上内容的编程和文档描述语言有很多。其中包括：

- 超文本标记语言（HTML）：用于编写网页
- 层叠样式表（CSS）：为网页提供样式信息
- PHP 超文本处理器（PHP）：允许 Web 服务器动态生成页面（许多服务器端语言之一，包括 Java、Ruby on Rails、ASP.NET、Python 等）
- JavaScript（JS）：允许交互式和可编程的网页
- 可扩展标记语言（XML）：允许组织和格式化数据
- 结构化查询语言（SQL）：允许与数据库交互

本教程的其余部分将致力于在入门级别学习上述语言，以便我们可以创建丰富且交互式的网站和应用程序。

## 自我检查

- 7. 列举当今使用的三种主要 Web 浏览器和一种主要 Web 服务器程序。为什么网站设计师需要关心网站访问者使用的不同浏览器？
- 8. 从服务器 www.coralcdn.org.nvd.net 的文件夹 /bin/bookmark/ 下载文件 coralize.js 的正确 URL 是什么（端口为 8080）？
- 9. HTTP GET 请求和 POST 请求有什么区别？
- 10. HTTP 错误 403 是什么意思？为什么你可能会看到 HTTP 错误 500？

