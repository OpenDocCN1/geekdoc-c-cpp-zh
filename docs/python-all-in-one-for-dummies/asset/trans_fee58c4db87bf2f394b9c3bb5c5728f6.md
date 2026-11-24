

| Code | Meaning | Reason |
| :--- | :--- | :--- |
| 200 | 正常 | 不存在问题。 |
| 400 | 错误请求 | 服务器可用，但无法理解您的请求，通常是因为您的 URL 有问题。 |
| 403 | 禁止 | 网站已检测到您以编程方式访问，而这不被允许。 |
| 404 | 未找到 | URL 不正确，或者 URL 正确但内容已不再存在。 |
| 406 | 不可接受 | 由于兼容性问题，请求无法完成。此问题通常可以通过使用 urllib.request.add_header() 解决。在网上或向 AI 搜索 "fix urllib error 406" 以获取可能的解决方案。 |

我们在此告诉您的所有内容都很重要，因为它与使用 Python 以编程方式访问网络有关，您将在接下来的内容中看到。

## 从 Python 打开 URL

要从 Python 程序访问网络，您需要使用 urllib（即 URL 库）包的相关功能。这个库由多个模块组成，每个模块提供针对以编程方式访问互联网不同方面的功能。表 3-2 汇总了这些包。

| Package | Purpose |
| :--- | :--- |
| request | 打开 URL |
| response | 处理到达的响应；您无需直接与其交互 |
| error | 处理请求异常 |
| parse | 将 URL 分解为较小的块 |
| robotparser | 分析网站的 robots.txt 文件，该文件授予尝试以编程方式访问网站的机器人权限 |

大多数时候，您可能会使用 request 模块，因为它使您能够打开来自互联网的资源。从库中访问单个包的语法是

```
from library import module
```

其中 library 是较大库名称，module 是模块名称。要访问 urllib 中 response 模块的功能，请在代码顶部使用以下语法（注释行可选）：

```
# Import the request module from urllib library.
from urllib import request
```

要打开网页，请使用以下语法：

```
variablename = request.urlopen(url)
```

将 variablename 替换为您自己选择的变量名。将 url 替换为您要访问的资源的 URL，并用单引号或双引号括起来（除非它存储在变量中）。如果 URL 已经存储在变量中，则只需使用不带引号的变量名即可。

运行代码时，结果将是一个 HTTPResponse 对象。

例如，您可以在 Jupyter 笔记本或任何 .py 文件中运行以下代码，以访问 Alan 为此目的添加到其网站上的示例 HTML 页面：

```
# Import the request module from urllib library.
from urllib import request

# URL (address) of the desired page.
sample_url = 'https://freeasy.ai/sample.html'

# Request the page and put it in a variable named the_page.
the_page = request.urlopen(sample_url)

# Put the response code in a variable named status.
status = the_page.code

# What is the data type of the page?
print(type(the_page))

# What is the status code?
print(status)
```

运行此代码会显示以下输出：

```
<class 'http.client.HTTPResponse'>
200
```

名为 the_page 的变量包含一个 http.client.HTTPResponse 对象，即服务器响应请求而发回的所有内容。200 是状态码，表示一切正常。

## 使用 Python 向网页发布数据

并非所有访问 Web 资源的尝试都会像前面的示例那样顺利。例如，在浏览器地址栏中输入以下 URL，然后按 Enter：

```
https://www.google.com/search?q=python web scraping tutorial
```

Google 会返回许多包含 "python web scraping tutorial" 字样的页面和视频的搜索结果。如果您查看地址栏，可能会注意到您输入的 URL 略有变化。所有空格都已替换为 %20，如下面的代码行所示：

```
https://www.google.com/search?q=python%20web%20scraping%20tutorial
```

%20 是空格的十六进制 ASCII 代码。熟悉 Web 的人可能认识 %20，因为 HTTP 不支持在 URL 中使用空格。如果需要，传输完成后可以将 %20 转换回空格。

现在看看如果使用 Google URL 而不是原始 URL 运行相同代码会发生什么。以下是该代码：

```
from urllib import request
# URL (address) of the desired page.
sample_url = \
    'https://www.google.com/search?q=python%20web%20scraping%20tutorial'
# Request the page and put it in a variable named the_page.
the_page = request.urlopen(sample_url)
# Put the response code in a variable named status.
status = the_page.code
# What is the data type of the page?
print(type(the_page))
# What is the status code?
print(status)
```

运行此代码时，情况并不那么顺利。您可能会看到几条错误消息，但最重要的消息是

```
HTTPError: HTTP Error 403: Forbidden
```

错误不在于您的代码。相反，这是一个 HTTP 错误。具体来说，这是针对 Forbidden 的错误编号 403。URL 已发送到 Google，但它回答说：“抱歉，您可以从浏览器搜索我们的网站，但不能像这样从 Python 代码搜索。” Google 像许多其他大型网站一样，拒绝以编程方式访问其内容的尝试，部分是为了保护其内容权利，部分是为了对传入流量有一定控制。

好消息是，不允许您直接使用 Python 或其他编程语言发布内容的网站，通常允许您通过其 API（应用程序编程接口）发布内容。您仍然可以使用 Python 作为编程语言。您只需遵守他们的规则。

查找网站是否有此类 API 的简便方法是直接在网上搜索或询问 AI。例如，使用 Google 搜索，或向 ChatGPT 询问类似 "use API with Facebook" 或 "use API with Twitter" 或 "use API with ChatGPT" 的内容，以查看可用的内容。我们不在此提供此类操作示例，因为 Facebook 和其他网站经常更改规则，因此我们所说的任何内容在您阅读时可能已过时。但网络搜索或 AI 应该能为您提供所需信息。如果您获得大量结果，请关注最近发布的结果。

## 使用 Python 抓取网页

每当您从网络请求页面时，它通常作为由 HTML 和内容组成的网页发送给您。HTML 是标记代码，与另一种称为 CSS 的语言一起，告诉浏览器如何以大小、位置、字体、图片以及所有其他此类视觉和样式方面来显示内容。在 Web 浏览器中，您看不到该 HTML 或 CSS 代码。您只能看到内容，这些内容通常包含在页面的 HTML 代码块中。

尽管您在网页上看到的大部分数据来自数据库，但您无权直接访问数据库。但是，您可以使用一种称为 Web 抓取的技术，从网页中提取数据以供其他用途。Python 具有出色的 Web 抓取功能，这是大多数人想要学习的热门话题。因此，我们将使用图 3-5 中的示例页面作为工作示例，开始学习 Web 抓取。

告诉浏览器如何显示该页面内容的代码在浏览器中不可见，除非您查看源代码。在大多数浏览器中，您可以按 F12 键，或右键单击页面上的空白处并选择“查看源代码”或“检查”或其他类似选项来完成此操作。在大多数网页上，真正的内容——您在浏览器中看到的内容——位于 <body> ... </body> 标签之间。在页面主体中，可能有标题、导航栏、页脚、广告等部分。在该特定页面中，内容的核心部分位于 `<article> ... </article>` 标签之间。您在图 3-5 的网页上看到的每个方块称为一个 *卡片*，每个卡片都定义为 `<a> ... </a>` 标签中的链接。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_344_0.png)

图 3-5：用于网页抓取的示例页面。

图 3-6 显示了图 3-5 页面的一些 HTML 代码。我们只显示页面中前两个链接的代码，但所有链接都遵循相同的结构，并且都包含在由一对 `<article> ... </article>` 标签表示的部分中。

```
60 <body>
61 <h1>Python 3 Cheat Sheets</h1>
62 <article class="card256">
63 <a href="https://realpython.com/python-3-reference-cheat-sheet-for-beginners/"
64 <img src="images/literals256.jpg" alt="Python Basics Cheat Sheet">
65 <span class="caption">Python 3 Cheat Sheet</span>
66 </a>
67 </article>
68 <article class="card256">
69 <a href="https://alisonsimeon.me/datascience/python/beginner/"
70 <img src="images/beginner256.jpg" alt="Python Beginner Cheat Sheet"
71 <span class="caption">Python Beginner Cheat Sheet</span>
72 </a>
73 </article>
74 <article class="card256">
75 <a href="https://alisonsimeon.me/datascience/python/cheatography/"
76 <img src="images/cheatography256.jpg" alt="Python Cheatography Cheat Sheet"
77 <span class="caption">Python Cheatography Cheat Sheet</span>
78 </a>
79 </article>
80 <article class="card256">
81 <a href="https://alisonsimeon.me/datascience/python/datquest/"
82 <img src="images/datquest256.jpg" alt="Datquest Python Cheat Sheet"
83 <span class="caption">Datquest Python Cheat Sheet</span>
84 </a>
85 </article>
```

图 3-6：网页抓取示例页面中的部分代码。

