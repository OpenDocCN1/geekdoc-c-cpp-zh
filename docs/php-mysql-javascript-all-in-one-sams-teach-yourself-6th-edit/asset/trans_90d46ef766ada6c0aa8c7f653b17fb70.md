

## 在页面内使用锚点进行链接

<a> 标签——负责 Web 上超链接的标签——得名于单词 anchor，因为链接充当网页中某个位置的指示。<a> 标签可用于将页面上的某个位置标记为锚点，从而让你创建指向该精确位置的链接。例如，页面顶部可以标记为：

```
<a name="top"></a>
```

<a> 标签通常使用 href 属性来指定超链接目标。<a href> 是你点击的内容，<a id> 是你点击后跳转到的位置。在此示例中，<a> 标签仍在指定目标，但不会创建你可见的实际链接。相反，<a> 标签为标签出现的页面特定点赋予一个名称。必须包含 </a> 标签，并且必须为 id 属性分配一个唯一名称，但 <a> 和 </a> 之间不需要文本。

要链接到此位置，请使用以下内容：

```
<a href="#top">Go to Top of Page</a>
```

## 链接到外部 Web 内容

在自己站点内链接页面与链接到外部 Web 内容之间的唯一区别在于，当链接到站点外部时，需要包含该内容的完整地址。完整地址包括域名前的 http://，然后是文件的完整路径/名称（例如 HTML 文件、图像文件或多媒体文件）。

例如，要在自己的网页中包含指向 Google 的链接，需要在 <a> 链接中使用这种绝对寻址方式：

```
<a href="http://www.google.com/">Go to Google</a>
```

> **注意**
> 
> 如你所知，在大多数 Web 浏览器中输入地址时，可以省略地址前面的 `http://`。但是，当在网页上的 `<a href>` 链接中输入 Internet 地址时，*不能* 省略该部分。

你可以运用之前章节所学的内容，创建指向其他页面中命名锚点的链接。链接的锚点不仅限于同一页面。你可以通过包含地址或文件名，后跟 # 和锚点名称，来链接到另一页面上的命名锚点。例如，以下链接将带你进入 (虚构) 域 www.takeme2thezoo.com 上 elephants 目录中 african.html 页面内名为 photos 的锚点：

```
<a href="http://www.takeme2thezoo.com/elephants/african.html#photos"> Check out the African Elephant Photos!</a>
```

如果你是从 www.takeme2thezoo.com 域上的另一页面进行链接（因为你实际上是站点维护者），你的链接可能简单如下：

```
<a href="/elephants/african.html#photos">Check out the African Elephant Photos!</a>
```

在这种情况下，不需要 http:// 和域名，就像你已经学到的那样。

> 注意
> 
> 请务必仅在 `<a href>` 链接标签中包含 # 符号。不要将 # 符号放在 `<a id>` 标签中；否则，指向该名称的链接将无法工作。

## 链接到电子邮件地址

除了在页面之间和单个页面各部分之间创建链接外，<a> 标签还允许你链接到电子邮件地址。这是让网页访问者与你交流的最简单方式。当然，你可以直接向访问者提供你的电子邮件地址，并信任他们将其输入到所使用的任何电子邮件程序中，但这会增加出错的可能性。通过提供指向你电子邮件地址的可点击链接，你可以让他们几乎毫不费力地给你发送消息，并消除拼写错误的可能性。

指向电子邮件地址的 HTML 链接如下所示：

```
<a href="mailto:yourusername@yourdomain.com">Send me an email message.</a>
```

文字“给我发送一封电子邮件”将如同任何其他 <a> 链接一样显示。

简要探索超链接世界之后，让我们回到内容组织与显示。

## 使用段落和行断组织页面

当 Web 浏览器显示 HTML 页面时，它不会关注底层文本文件本身中的行尾或单词之间的空格数量。例如，图 2.2 中诗歌的顶部版本在所有单词之间只显示一个空格，尽管清单 2.2 中的显示并非如此。这是因为 Web 浏览器渲染时，HTML 代码中的多余空格会自动减少为一个空格。此外，当文本到达浏览器窗口边缘时，它会自动换行到下一行，无论原始 HTML 文件中的行断位在哪里。

![](img/fd1a045802321d7c8ab685a617971216_50_0.png)

**图 2.2**
当将清单 2.2 中的 HTML 作为网页查看时，行和段落断仅出现在有 `<br>` 和 `<p>` 标签的位置。

### 清单 2.2 包含段落和行断的 HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
<title>The Advertising Agency Song</title>
</head>
<body>
<p>
When your client's hopping mad,
put his picture in the ad.
If he still should prove refractory,
add a picture of his factory.
</p>
<hr>
<p>
When your client's hopping mad,<br>
put his picture in the ad.
</p>
<p>
If he still should prove refractory,<br>
add a picture of his factory.
</p>
</body>
</html>
```

如果你想控制行和段落断实际出现的位置，必须使用 HTML 标签。当文本包含在 `<p></p>` 容器标签内时，假设在闭合标签后有一个行断。在后续章节中，你将学习使用 CSS 控制行断的高度。`<br>` 标签强制在段落内换行。与你迄今看到的其他标签不同，`<br>` 不需要闭合 `</br>` 标签——这是之前讨论过的空元素之一。

清单 2.2 和图 2.2 中的诗歌展示了用于分隔广告公司歌曲行和诗节的 `<br>` 和 `<p>` 标签。你可能还注意到了清单中的 `<hr>` 标签，它会在页面上显示一条水平线（参见图 2.2）。使用 `<hr>` 标签插入水平线也会导致行断，即使你没有同时包含 `<br>` 标签。与 `<br>` 类似，`<hr>` 水平线标签是一个空元素，因此永远不会有闭合 `</hr>` 标签。

## 在 HTML 中格式化文本

尝试将一段文本格式化为合适的 HTML：

- 1. 在文本开头添加 `<html><head><title>My Title</title></head><body>`（使用你自己的页面标题代替 My Title）。还要在页面顶部包含处理满足标准 HTML 要求的样板代码。
- 2. 在文本的最末尾添加 `</body></html>`。
- 3. 在每个段落开头添加 `<p>` 标签，在每个段落末尾添加 `</p>` 标签。
- 4. 在任何需要单倍行距换行的地方使用 `<br>` 标签。
- 5. 使用 `<hr>` 绘制分隔主要文本部分的水平线，或在页面上希望出现横线的任何位置使用。
- 6. 将文件保存为 `mypage.html`（使用你自己的文件名代替 `mypage`）。

**注意**

如果你使用文字处理器创建网页，请务必将 HTML 文件保存为纯文本或 ASCII 格式。

- 7. 在 Web 浏览器中打开文件以查看你的 Web 内容。（如果你有 Web 托管帐户，请通过 FTP 发送文件。）
- 8. 如果有什么看起来不正确，请返回文本编辑器进行更正并再次保存文件（如果适用，则将其发送到你的 Web 托管帐户）。然后，你需要在浏览器中点击“重新加载/刷新”以查看你所做的更改。

## 使用标题组织内容

当你在互联网上浏览网页时，会注意到许多网页顶部都有一个标题，其显示效果比其余文本更大、更粗。清单 2.3 是包含标题示例（与普通段落文本相比）的简单网页的示例代码和文本。`<h1>` 和 `</h1>` 标签之间的任何文本都将显示为大标题。此外，`<h2>` 和 `<h3>` 会生成依次更小的标题，一直到 `<h6>`。

### 清单 2.3 使用标题标签

```html
<!DOCTYPE html>

<html lang="en">
<head>
<title>My Widgets</title>
</head>
<body>
<h1>My Widgets</h1>
<p>My widgets are the best in the land. Continue reading to
learn more about my widgets.</p>
<h2>Widget Features</h2>
<p>If I had any features to discuss, you can bet I'd do
it here.</p>
<h3>Pricing</h3>
<p>Here, I would talk about my widget pricing.</p>
```

