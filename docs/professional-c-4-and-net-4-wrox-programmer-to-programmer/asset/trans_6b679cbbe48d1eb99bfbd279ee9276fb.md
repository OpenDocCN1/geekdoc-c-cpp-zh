

Ajax 并非新技术。相反，它是一组标准的组合，使得能够实现当前 Web 浏览器丰富的潜在功能。

也许 Ajax 启用的 Web 应用程序的关键定义特征是 Web 浏览器能够在带外操作中与 Web 服务器通信；这被称为异步或局部页面回发。在实践中，这意味着用户无需完全刷新页面即可与服务器端功能和数据进行交互。例如，当单击链接以移动到表格中第二页数据时，Ajax 使得只刷新表格的内容而不是整个 Web 页面成为可能。这意味着通过 Internet 需要的流量更少，从而构建出更灵敏的 Web 应用程序。

你将在代码中使用 Microsoft 的 Ajax 实现，即 ASP.NET AJAX。该实现采用 Ajax 模型并将其应用于 ASP.NET Framework。ASP.NET AJAX 提供了一系列专门针对 ASP.NET 开发人员的服务器控件和客户端技术，使你能够以惊人的小努力将 Ajax 功能添加到 Web 应用程序中。

本节将向你介绍：

- Ajax 及其使 Ajax 成为可能的技术。
- ASP.NET AJAX 及其组件部分，以及 ASP.NET AJAX 提供的功能。
- 如何在 Web 应用程序中使用 ASP.NET AJAX，通过使用服务器端和客户端代码。

本节涵盖的内容构成了本节的最大部分。

## 什么是 AJAX？

Ajax 允许你通过异步回发和动态客户端 Web 页面操作来增强 Web 应用程序的用户界面。Ajax 术语由 Jesse James Garrett 发明，是 Asynchronous JavaScript and XML 的缩写。

> 请注意，Ajax 不是首字母缩写词，因此不大写为 AJAX。但是，在产品名称 ASP.NET AJAX 中它是大写的，这是 Microsoft 对 Ajax 的实现，如你将在本章下一节中看到。

按定义，Ajax 涉及 JavaScript 和 XML。但是，Ajax 编程还需要使用其他技术，如下表所示。

| 技术 | 描述 |
| :--- | :--- |
| HTML/XHTML | HTML（超文本标记语言）是 Web 浏览器用于在图形用户界面中呈现信息的表示和布局语言。你已经了解 HTML 如何实现此功能以及 ASP.NET 如何生成 HTML 代码。可扩展 HTML（XHTML）是使用 XML 结构的 HTML 的更严格定义。 |
| CSS | CSS（层叠样式表）是一种手段，可根据在单独样式表中定义的规则对 HTML 元素进行样式设置。这使你能够同时将样式应用于多个 HTML 元素，并交换样式以更改 Web 页面的外观，而无需修改 HTML。CSS 包含布局和样式信息，因此你也可以使用 CSS 在页面上定位 HTML 元素。 |
| DOM | DOM（文档对象模型）是一种以层次结构表示和操作 (X)HTML 代码的手段。这使你能够访问 Web 页面中的“表 x 中第三行的第二列”等内容，而无需使用更原始的文本处理来定位该元素。 |
| JavaScript | JavaScript 是一种客户端脚本技术，可让你在 Web 浏览器内执行代码。JavaScript 的语法与其他基于 C 的语言（包括 C#）相似，并提供变量、函数、分支代码、循环语句和其他熟悉的编程元素。但是，与 C# 不同，JavaScript 不是强类型的，并且不支持诸如完整形式的 Ajax 编程等编程构造。JavaScript 是一种关键技术，因为它允许通过 DOM 操作（以及其他功能）对 Web 页面进行动态修改。 |
| XML | 正如你在本书中所见，XML 是一种平台中立的数据标记方式，对 Ajax 至关重要，既是一种操作数据的方式，也是客户端与服务器之间通信的语言。 |
| XMLHttpRequest | 从 Internet Explorer 5 开始，浏览器就支持 XMLHttpRequest API 作为客户端与服务器之间执行异步通信的手段。这最初由 Microsoft 引入，作为一种通过 Internet 访问存储在 Exchange 服务器上的电子邮件的技术，产品名为 Outlook Web Access。从那以后，它已成为 Web 应用程序中执行异步通信的标准方式，是 Ajax 启用的 Web 应用程序的核心技术。Microsoft 对此 API 的实现称为 XMLHttp，它通过通常称为 XMLHttp 协议的方式进行通信。 |

Ajax 还需要服务器端代码来处理局部页面回发和完全页面回发。这可以包括服务器控件事件的事件处理程序和 Web 服务。图 41-13 显示了这些技术在 Ajax Web 浏览器模型中如何结合在一起，与“传统”Web 浏览器模型形成对比。

在 Ajax 出现之前，前面表格中列出的前四种技术（HTML、CSS、DOM 和 JavaScript）被用于创建所谓的动态 HTML（DHTML）Web 应用程序。这些应用程序之所以引人注目，有两个原因：它们提供了更好的用户界面，并且通常只适用于一种 Web 浏览器。

![](img/70ec1e507fa16a933b9a183760a019c9_1281_0.png)

![](img/70ec1e507fa16a933b9a183760a019c9_1281_1.png)

图 41-13

自 DHTML 以来，标准有所改进，Web 浏览器对标准的遵守程度也有所提高。但是，仍然存在差异，Ajax 解决方案必须考虑这些差异。这意味着大多数开发人员实现 Ajax 解决方案的速度相当缓慢。只有在更抽象的 Ajax 框架（如 ASP.NET AJAX）出现后，Ajax 启用的网站创建才真正成为企业级开发的可行选项。

## 什么是 ASP.NET AJAX？

ASP.NET AJAX 是 Microsoft 对 Ajax 框架的实现，专门针对 ASP.NET 开发人员。它是核心 ASP.NET 功能的一部分。它也可用于从网站 http://ajax.asp.net 使用的早期版本的 ASP.NET。该网站还拥有文档、论坛和示例代码，无论你使用哪个版本的 ASP.NET，都可能会发现这些内容很有用。

ASP.NET AJAX 提供以下功能：

- 使 ASP.NET Web 页面能够响应局部页面回发操作的服务器端框架
- 使实现 Ajax 功能变得容易的 ASP.NET 服务器控件
- 使 ASP.NET Web 服务能够在局部页面回发操作中使用 JavaScript 对象表示法 (JSON) 序列化与客户端代码通信的 HTTP 处理程序
- 使客户端代码能够访问 ASP.NET 应用程序服务（包括身份验证和个性化服务）的 Web 服务
- 用于创建 ASP.NET AJAX 启用的 Web 应用程序的网站模板
- 提供多种 JavaScript 语法增强以及简化 Ajax 功能实现的代码的客户端 JavaScript 库

这些服务器控件以及使它们成为可能的服务器端框架统称为 ASP.NET Extensions。ASP.NET AJAX 的客户端部分称为 AJAX Library。

你可以从 http://ajax.asp.net 获取几个额外的下载，包括以下重要内容：

- ASP.NET AJAX 控件工具包 — 此下载包含由开发者社区创建的其他服务器控件。这些控件是共享源控件，你可以根据需要检查和修改。
- Microsoft AJAX Library 3.5 — 此下载包含 ASP.NET AJAX 用于实现 Ajax 功能的 JavaScript 客户端框架。如果你正在开发 ASP.NET AJAX 应用程序，则不需要此下载。相反，此下载旨在与其他语言（例如 PHP）一起使用，以使用与 ASP.NET AJAX 相同的代码库实现 Ajax 功能。这超出了本章的范围。

> 该网站还提供下一版 ASP.NET AJAX 的预览下载。本章不涵盖此下载。

这些下载共同为你提供了一个功能丰富的框架，你可以使用它将 Ajax 功能添加到 ASP.NET Web 应用程序中。在以下各节中，你将了解 ASP.NET AJAX 各个组件部分所包含的内容。

## 核心功能

ASP.NET AJAX 的核心功能分为两部分：AJAX Extensions 和 AJAX Library。

