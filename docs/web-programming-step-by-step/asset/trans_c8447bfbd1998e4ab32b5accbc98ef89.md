

用于检查您的 HTML 代码是否符合官方 W3C 规范的网站。验证器是运行您创建的文档和样式的绝佳工具，因为它可以让您快速查找并修复网页中的问题。验证器可以检测并提供修复提示的常见错误包括格式错误的元素、未闭合的标签、嵌套错误的元素以及已弃用的元素和属性等。

验证器允许您以三种方式提交代码进行验证：

- 向验证器提供互联网上 HTML 文件的 URL，
- 从硬盘上传 HTML 文件，或
- 复制并粘贴要验证的 HTML 代码。

![](img/b9238616310716971170a44e5b96fc70_62_0.png)

图 2.4 W3C HTML 验证器输出

验证器的输出如图 2.4 所示。关于输出需要注意的一点是，代码中的一个错误通常会在验证器中级联为许多错误的列表。您应该始终先查看第一个错误，修复它，然后重新运行验证器。例如，当我们最初在本章的 HTML 版本上运行验证器时，它列出了 297 个错误！然而，所有这些错误都是由大约十几个总错误引起的，其中大多数是诸如缺少 </p> 或 </li> 标签等小错误。

如果您的页面已发布到互联网，将代码发送到验证器的另一种方法是在您创建的任何页面上添加一个链接，单击该链接将在该页面上运行 W3C 验证器。此链接应指向 URL http://validator.w3.org/check/referer。此类链接如示例 2.38 所示。

```html
<p>
<a href="http://validator.w3.org/check/referer">Validate this page</a>
</p>
```

示例 2.38 W3C HTML 验证器链接

我们在与本教材相关的许多页面上放置此类链接，以表示我们对标准合规网站的支持。（希望我们的页面不包含任何错误！）

验证器比浏览器更挑剔，浏览器可能会正确呈现错误的 HTML。但通过遵循标准，您可以确保页面在任何合规浏览器中都能正确呈现。因此，我们建议您在任何专业或课堂环境中使用的页面上运行验证器。

### 2.3.3 网页元数据

| 元素 | meta |
| :--- | :--- |
| 描述 | 关于您页面的元数据（放置在 head 部分） |
| 语法 | `<meta charset="value" />`<br>`<meta name="name" content="value" />`<br>`<meta http-equiv="name" content="value" />` |

元数据是关于数据的数据。在网页的情况下，有时将一些描述页面本身的信息放在页面内很有用。例如，您可能希望描述页面，以便搜索引擎在索引时更容易了解如何编目您的页面。或者，您可能正在向 Dreamweaver 或 FrontPage 等网页编辑软件提供关于页面的其他信息。或者，您可能希望通知用户的浏览器页面已移动到新位置。所有这些都通过在页面的 head 部分放置 meta 标签来完成。

`<meta name="description" content="UM CSE 154 course web site." />`<br>`<meta name="keywords" content="web programming, HTML, CSS, PHP" />`

meta 标签可以根据其 name 或 http-equiv 属性携带各种不同的信息。meta 标签的另一种常见用法是使用 charset 属性来指示编写页面所使用的字符编码，这有助于页面更好地为国际用户工作。在我们的所有页面上，我们都将 charset 设置为 "utf-8"，这是灵活 Unicode 标准编码的一个变体。以下是属性的最常见值及其含义：

| 名称 | 值 | 描述 |
| :--- | :--- | :--- |
| charset | utf-8, ... | 页面使用的国际字符集 |
| name | author | 页面作者的姓名 |
| | description | 描述页面的内容；用作 Google "snippet" |
| | keywords | 向搜索引擎建议本站点的关键字 |
| | generator | 用于创建此页面的软件 |
| | revised | 页面上次更新的日期 |
| http-equiv | content-type | 页面中保存的数据的 MIME 类型 |
| | expires | 页面内容将过期的日期 |
| | refresh | 浏览器应重定向的时间和/或 URL |

为了使页面成为有效的 HTML，您并不严格需要任何 meta 标签，并且 meta 标签在浏览器中没有外观。但是，在编写专业且 W3C 合规的页面时，它们非常有用。W3C 验证器使用 meta content-type 标签来了解页面的字符编码。如果没有此标签，您可能会从验证器获得 "暂时有效" 警告。

像 Google 这样的搜索引擎还会使用您的 meta description 标签的内容作为搜索结果中显示的短 "snippet" 文本，并将页面标题作为主搜索链接文本。如果您想要更多点击量，能够影响搜索引擎显示您的页面的方式非常强大！本教材的一位作者之前出版过一本 Java 书，示例 2.39 显示了他 Java 书网站的实际页面标题。图 2.5 显示了 meta 标签如何出现在实际的 Google 搜索结果中。

```html
<!DOCTYPE html>
<html>
<head>
<title>Building Java Programs: A Back to Basics Approach,
by Stuart Reges and Marty Stepp</title>
<meta charset="utf-8" />
<meta name="description" content="Authors' web site for Building Java
Programs, a textbook designed for use in a first course in computer science." />
<meta name="keywords" content="web programming, HTML, CSS, PHP" />
</head>
<body>
...
</body>
</html>
```

示例 2.39 带有 meta 标签的网页

![](img/b9238616310716971170a44e5b96fc70_64_0.png)

图 2.5 使用元数据作为 "snippet" 的 Google 搜索结果

meta 标签的另一个实用用途是在页面移动时重定向浏览器。为此，请使用一个 name 为 refresh、content 为刷新前延迟秒数的 meta 标签，后跟分号，后跟 url= 和浏览器应重定向到的新 URL。您可以使用 0 秒的延迟进行立即重定向。例如，如果您的页面已移动到 URL http://www.example.com/foo.html，您将使用以下标签：

```html
<meta http-equiv="refresh" content="5;url=http://www.example.com/foo.html" />
```

## 自我检查

- 9. 什么是 Web 标准？为什么应该遵循它们？
- 10. Google 的首页使用合规的 HTML 吗？如果不使用，它有多少个错误？
- 11. 选择三个网站，使用 HTML 验证器查看它们是否符合 W3C 标准。
- 12. meta 标签的三种用途是什么？哪个 meta 标签用于搜索引擎 "snippet"？
- 13. 许多 HTML 编辑程序（如 Dreamweaver 或 Microsoft FrontPage）会在您使用它们创建的文档中插入 meta generator 标签，例如：
  `<meta name="generator" content="Microsoft FrontPage 6.0" />`

  您认为他们为什么要这样做，尽管 meta 标签在页面上不可见？

## 章节摘要

- 超文本标记语言（HTML）是描述网页内容的语言。HTML5 是 HTML 的较新版本，为现代 Web 提供了更多功能。
- HTML 由元素组成。元素由文本、描述文本的标签和属性组成。一些常见的 HTML 元素用于段落、标题、链接、图像和列表。
- 元素分为块级或行内。块级元素在浏览器中显示不同；每个元素在页面上都有自己的水平和垂直空间。
- HTML 元素应根据内容而非在浏览器中的外观来选择。
- W3C HTML 验证器检查代码的语法。

## 参考文献

- 所有 HTML 标签列表: http://www.w3schools.com/tags/default.asp
- 哪些元素可以嵌套在其他元素内: http://www.cs.tut.fi/~jkorpela/html/nesting.html
- HTML 字符实体列表: http://www.w3schools.com/tags/ref_entities.asp
- W3C HTML 5 规范: http://www.w3.org/TR/html5/
- W3C HTML 5 元素参考: http://www.w3.org/wiki/HTML5/Elements
- HTML5/HTML 之间的差异: http://www.w3.org/TR/html5-diff/
- HTML 4.01 规范: http://www.w3.org/TR/html401
- 原始 HTML 提案: http://www.w3.org/MarkUp/draft-ietf-iiir-html-01.txt
- W3C HTML 验证器: http://validator.w3.org/
- 维基百科 - HTML5: http://en.wikipedia.org/wiki/HTML5
- HTML5 音频现状: www.phoboslab.org/log/2011/03/the-state-of-html5-audio
- HTML5 视频现状: http://www.longtailvideo.com/html5/
- 维基百科 - Web 标准: http://en.wikipedia.org/wiki/Web_standards

