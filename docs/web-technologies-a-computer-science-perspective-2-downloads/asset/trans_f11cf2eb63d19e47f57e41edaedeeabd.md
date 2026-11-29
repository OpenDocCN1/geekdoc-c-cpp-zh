

![](img/c6d57da9075e1512a2e36abf96b9b0f2_63_0.png)

图 1.12 左侧有条目、右侧有链接的示例博客页面。

例如，如果博客可以通过访问 URL http://www.example.com/blog/read 来阅读，我们可能会猜测“秘密”URL 是 http://www.example.com/blog/add。要求博主在添加条目之前登录，可以在一定程度上提高安全性。如前一节所指出的，这种方法的一个弱点是，窃听者可能能够获取登录信息（窃听也可用于获取“秘密”URL）。可以通过使用安全服务器，并且在登录和向博客添加条目时仅访问 https 方案 URL 来克服这一弱点。即使是这种级别的安全性，如果登录信息可以被猜测，也可能被攻破，因此为了更高的安全性，我们将强制所有密码符合某些约定（例如，包含至少八个字符，包括小写字母和大写字母以及至少一个数字）。

我们开发的应用程序将要求博主在添加条目之前登录，但我们不会要求安全服务器或密码约定。这可能是该应用程序适当的安全级别：我们希望阻止他人冒充博主，但如果有人这样做，造成的损害可能不大到需要额外的开发工作（以及对用户的潜在问题）来实施额外的安全措施。

## 1.9 参考文献

与本教材中的大多数主题不同，关于互联网历史没有一份权威的参考文献。此处呈现的简要历史摘自多个来源。进一步阅读的一个良好起点是互联网协会（Internet Society）的在线互联网历史链接列表（http://www.isoc.org/internet/history/）。更全面的历史之一是 Hobbes' Internet Timeline（http://www.zakon.org/robert/internet/timeline/）。一部卓越的互联网历史（截至 1992 年）可在计算机历史博物馆（Computer History Museum）找到（http://www.computerhistory.org/exhibits/internet_history/）。最后，早期万维网历史的一个良好起点是万维网联盟（World Wide Web Consortium）的《万维网简史》（A Little History of the World Wide Web），网址为 http://www.w3.org/History.html。

互联网一个特别好的特点是，从 ARPANET 的早期开始，电子通信就被用于支持关于网络标准的技术讨论和文档编写。这些文档大多以 RFC（请求评论）的形式存在，基本上是由互联网技术社区编写并面向该社区的带编号备忘录。RFC 集合由一个恰如其分地被称为 RFC Editor 的组织维护（http://rfc-editor.org）。

互联网的大部分关键标准均通过一个或多个 RFC 进行文档化。一个名为互联网工程指导组（Internet Engineering Steering Group，IESG）的组织负责决定哪些 RFC 成为标准。描述所有当前互联网标准的 RFC 列表维护在 http://www.rfc-editor.org/rfcxx00.html，此信息的定期快照以文档形式发布为 [STD-1]。本文档第 1 节概述了标准化流程。

RFC 本身一经发表便从不更改。但是，RFC Editor 确实在 http://www.rfc-editor.org/errata.html 维护一个勘误列表。此外，后来的 RFC 更新甚至废止早期 RFC 的情况并不罕见。使用 RFC Editor 的 RFC-Search 功能搜索 RFC 编号，将提供一份更新或废止给定 RFC 的 RFC 列表。

本章所依据的许多 RFC 和 STD（互联网标准）在表 1.14 中列出，以便参考。参考文献提供了每个 STD（如果没有 STD 则为 RFC）的标题和 URL。

| 主题 | RFC |
| :--- | :--- |
| IP | STD 5/RFC 791 |
| TCP | STD 7/RFC 793 |
| UDP | STD 6/RFC 768 |
| DNS | STD 13/RFCs 1034, 1035 |
| HTTP 1.1 | RFC 2616 |
| URI/URL | STD 66/RFC 3986 |
| URN | RFC 2141 |
| hashes | RFC 2818 |
| MIME | RFCs 2045-2047, 2049, 2077, 4288, 4289 |
| UTF-8 | STD 63/RFC 3629 |
| TLS | RFC 2246 |

Mozilla 浏览器的大部分最终用户参考资料包含在其内置帮助文件中。为 Mozilla 编写软件的 Web 开发者的主页目前位于 http://www.mozilla.org/docs/web-developer/。这在一定程度上是各种标准文档链接列表，因为 Mozilla 是目前可用的更符合标准的浏览器之一。随着我们学习相关技术，对这些标准的引用将在后续章节中介绍。Tomcat 5 服务器的各种组件——Server、Connector、Host 等——记录在 Tomcat 5 服务器配置参考（APACHE-TOMCAT-5-CONFIG）中。《Java Web Services 教程》[SUN-JWS-TUTORIAL-1.3] 附录 A 对第 1.7.3 节简要介绍的 Tomcat Web 服务器管理工具提供了完整定义。Tomcat 5 用户指南 [APACHE-TOMCAT-5-UG] 概述了许多 Tomcat 概念，包括第 12 章中的 SSL。SSL 还在 JWSDP 教程 [SUN-JWS-TUTORIAL-1.3] 第 24 章中介绍。

## 练习

- 1.1. 使用 nslookup（或其他机制），确定讲师分配的三个互联网主机的 IP 地址。

- 1.2. 使用 telnet（或其他机制）发送 HTTP 请求，以确定讲师分配的三个互联网主机的 Server 头字段值。您可能希望在请求中包含头字段“Connection: close”，以告诉服务器立即关闭 TCP 连接，而不是保持连接打开（大多数服务器不会保持连接打开一分钟左右，从而不必要地占用资源）。还要注意，某些系统在执行 telnet 时可能不允许 telnet 应用程序类型。（提示：不要忘记 HTTP 请求以空行结束。）

- 1.3. 对于讲师分配的三个互联网主机，列出每个主机对根文档（Request-URI 为 /）的 HEAD 请求返回的头字段名称。与前一个问题一样，您可能希望在请求中使用“Connection: close”头。

- 1.4. 对于讲师分配的每个主机，列出主机允许的 HTTP 方法。（提示：您可能希望尝试使用 OPTIONS HTTP 请求，尽管并非所有 Web 服务器都支持此方法。）

- 1.5. 给定头字段
```
accept: text/xml,application/xml,application/xhtml+xml,
text/html;q=0.9,text/plain;q=0.8,video/x-mng,image/png,
image/jpeg,image/gif;q=0.2,*/*;q=0.1
```
请按从高到低的优先级排列以下 MIME 类型：image/png, application/pdf, text/plain, application/xhtml+xml。

- 1.6. 解释网站如何从浏览器发送到该站点的 HTTP 请求中了解您在其站点之外的浏览习惯。假设请求仅包含表 1.5 中列出的头字段。

- 1.7. 在 Java 2SE™ 版本 1.5 中，字符使用 UTF-16 编码表示。具体来说，每个 char 值由 16 位组成，表示一个 UTF-16 字符代码单元。Unicode 标准中的每个字符都可以由一个或两个 UTF-16 代码单元表示，几乎所有广泛使用的字符只需要一个代码单元。请分别给出支持和反对这种在 Java 中表示字符的设计（而非使用 8 位 char 和 UTF-8 编码）的论点。

- 1.8. 如果 DNS 无法运行，Web 浏览器能否从运行在不同主机上的 Web 服务器加载 HTML 文档？请解释。

- 1.9. 给出与 URL 对应的完整最小 HTTP GET 请求。http://www.ThisIsATest.net:2012/him/oh/well?itsThis=right#now

- 1.10. 修改浏览器首选项，指定一种不同于您通常使用的首选语言的语言（例如，如果您通常使用英语，可以将德语指定为首选语言）。然后访问 www.google.com 或另一个根据 Accept-Language HTTP 请求头字段设置返回不同文档的网站。打印网页以验证您已成功修改语言首选项。

- 1.11. HTTP 请求的 Host 字段可以包含端口号以及主机名。根据第 1.7.1 节的讨论，解释 Web 服务器如何确定请求的端口号，即使它未包含在 Host 字段中，只要 HTTP 请求通过 TCP 传输。

以下问题假设您已安装 JWSDP 1.3 或以其他方式设置了 Tomcat Web 服务器。

- 1.12. 您的服务器 JWSDP Service 的 8080 Connector 的连接超时时间是多少秒？

- 1.13. 将 8080 Connector 的连接超时更改为 10 秒，并测试您的更改（例如，使用 Telnet 连接到服务器，然后验证服务器在 10 秒后关闭连接）。将服务器的主机名和端口号提交给讲师，以便可以独立验证更改。

- 1.14. 将名为 www.example.org 的虚拟主机添加到 Tomcat 服务器的 JWSDP Service 中，Application Base 为 virtualHost。然后在此虚拟主机中创建一个 Context，Document Base 为 docs，Path 为 /。（提示：不要忘记在保存 Context 对象之前创建目录。）提交更改后，在 docs 目录中创建一个名为 test.txt 的短文本文件（该目录中不应有其他文件）。最后，通过使用 Telnet 访问它，使用 Request-URI /test.txt 和适当的 Host 字段值，测试您是否正确创建了虚拟主机。您应该能看到 test.txt 文件的内容。将服务器的主机名和端口号提交给讲师，以便验证您的工作。

- 1.15. 解释为什么在上一个问题中，您需要使用 Telnet 而不是标准浏览器导航来测试虚拟主机是否设置正确。

- 1.16. 缓存过期的启发式估计。（a）确定 Tomcat 服务器在请求根（/）文档时是否返回 Expires 头字段。如果返回此头字段，请给出返回的值。对 Last-Modified 头字段重复此操作。（b）假设您使用 Mozilla 1.4 作为浏览器，选择 View/Page Info 菜单项。在弹出窗口的 General 选项卡下，Modified 和 Expires 字段的值是什么？（c）HTTP/1.1 规范（RFC 2616）规定，如果 Web 服务器在响应资源请求时未提供 Expires 头字段（或类似信息），则浏览器可以使用启发式方法来确定在验证资源缓存副本之前等待多长时间。它还规定，如果服务器提供 Last-Modified 时间，则此等待期不应超过资源上次修改以来时间的某个分数，以及 Last-Modified 时间。根据本问题前两部分收集的信息，请合理解释浏览器如何生成 View/Page Info 弹出窗口中显示的 Modified 和 Expires 字段值。[提示：请注意

