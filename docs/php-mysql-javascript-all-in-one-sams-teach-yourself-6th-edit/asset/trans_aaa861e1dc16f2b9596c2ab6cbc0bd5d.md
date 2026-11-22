
在脚本中先确定有多少个链接，然后再执行其他任务，例如动态更改特定数量链接的显示，等等。

每个链接对象（或 links 数组的成员）都有一组属性，用于定义最终存储在对象中的 URL。href 属性包含完整的 URL，其他属性定义其较小的部分。链接对象使用与本章后面定义的 location 对象相同的属性名称，因此记忆一组后，你也就会知道另一组。

你可以通过指定链接编号（即数组中的位置）和属性名称来引用属性。例如，以下语句将数组中第一个链接的完整 URL 赋值给变量 link1：
`var link1 = links[0].href;`

锚对象也是 document 对象的子对象。每个锚对象表示当前文档中的一个锚——即可以直接跳转到的特定位置。

与链接类似，你可以使用数组来访问锚；这个数组称为 anchors。该数组的每个元素都是一个锚对象。document.anchors.length 属性可让你获取 anchors 数组中的元素个数。利用 anchors 数组的一个示例是使用 JavaScript 遍历给定页面上的所有锚，以便在页面顶部动态生成目录。

## 访问浏览器历史记录

history 对象是 window 对象的另一个子属性。该对象保存有关当前位置之前和之后访问过的位置（URL）的信息，并包含用于转到前一个或下一个位置的方法。

history 对象有一个可访问的属性：

- history.length 用于跟踪历史记录列表的长度，换句话说，就是用户访问过的不同位置的数量。

history 对象有三个可用于浏览历史记录列表的方法：

- history.go() 从历史记录列表中打开一个 URL。要使用此方法，请在括号中指定正数或负数。例如，history.go(-2) 相当于单击两次“后退”按钮。
- history.back() 加载历史记录列表中的前一个 URL——相当于 history.go(-1) 或单击“后退”按钮。
- history.forward() 加载历史记录列表中的下一个 URL（如果可用）。这相当于 history.go(1) 或单击“前进”按钮。

你可以使用 history 对象的 back 和 forward 方法，在 Web 文档中添加自己的“后退”和“前进”按钮。当然，浏览器本身已有“后退”和“前进”按钮，但有时包含起到相同作用的自定义链接很有用（或能提供更好的用户体验）。

假设你想创建一个显示“后退”和“前进”按钮并使用这些方法来导航浏览器的脚本。以下是创建“后退”按钮的代码：

`<button type="button" onclick="history.back();">Go Back</button>`

在上述代码片段中，`<button>` 元素定义了一个标记为“Go Back”的按钮。`onclick` 事件处理程序使用 `history.back()` 方法转到浏览器历史记录中的前一页。“Go Forward”按钮的代码类似：

`<button type="button" onclick="history.forward();">Go Forward</button>`

让我们在完整的网页上下文中查看这些内容。清单 6.3 显示了一个完整的 HTML 文档，图 6.4 显示了浏览器中该文档的显示效果。将此文档加载到浏览器后，访问其他 URL，并确保“后退”和“前进”按钮按预期工作。

### 清单 6.3 使用 JavaScript 添加“后退”和“前进”按钮的网页

```html
<!DOCTYPE html>
<html lang="en">
<head>
<title>Using Custom Go Back and Go Forward Buttons</title>
</head>
<body>
<h1>Using Custom Go Back and Go Forward Buttons</h1>
<p>Buttons on this page allow you to go back or forward in your history list.</p>
<p>These buttons should be the equivalent of the back and forward arrow buttons in your browser's toolbar.</p>
<div>
<button type="button" onclick="history.back();">Go Back</button>
<button type="button" onclick="history.forward();">Go Forward</button>
</div>
</body>
</html>
```

### 使用自定义“后退”和“前进”按钮

此页面上的按钮允许你在历史记录列表中后退或前进。

这些按钮应相当于浏览器工具栏中的“后退”和“前进”箭头按钮。

- 后退
- 前进

图 6.4 显示自定义“后退”和“前进”按钮。

## 使用 location 对象

window 对象的另一个子对象是 location 对象。该对象存储有关浏览器窗口中当前加载的 URL 的信息。例如，以下 JavaScript 语句通过向该对象的 href 属性赋值，将 URL 加载到当前窗口中：

`window.location.href="http://www.google.com";`

href 属性包含窗口当前位置的完整 URL。使用 JavaScript，你可以通过 location 对象的各种属性访问 URL 的各个部分。为更好地理解这些属性，请考虑以下 URL：

`http://www.google.com:80/search?q=javascript`

以下属性表示 URL 的各个部分：

- location.protocol 是 URL 的协议部分（示例中的 http）。
- location.hostname 是 URL 的主机名（示例中的 www.google.com）。
- location.port 是 URL 的端口号（示例中的 80）。
- location.pathname 是 URL 的文件名部分（示例中的 search）。
- location.search 是 URL 的查询部分（如果有）（示例中的 q=javascript）。

本示例中未使用但也可访问的属性如下：

- location.host 是 URL 的主机名加上端口号（示例中的 www.google.com:80）。
- location.hash 是 URL 中使用的锚名称（如果有）。

本章前面介绍的 link 对象也使用此属性列表来访问 link 对象中找到的 URL 的各个部分。

### 注意

> 虽然 location.href 属性通常包含与本章前面描述的 document.URL 属性相同的 URL，但你不能更改 document.URL 属性。始终使用 location.href 在给定窗口中加载新页面。

location 对象有三个方法：

- location.assign() 使用如下方式加载新文档：
  `location.assign("http://www.google.com")`
- location.reload() 重新加载当前文档。这与使用浏览器工具栏上的“重新加载”按钮相同。如果在调用此方法时可选地包含 true 参数，则无论文档是否更改，它都将忽略浏览器缓存并强制重新加载。
- location.replace() 用新位置替换当前位置。这类似于自行设置 location 对象的属性。区别在于 replace 方法不影响浏览器历史记录。换句话说，无法使用“后退”按钮转到前一个位置。这对于欢迎屏幕或无需返回的临时页面很有用。

## 关于 DOM 结构的更多内容

在本章前面，你了解了一些最重要的 DOM 对象的组织方式：window 对象是 document 对象的父对象，等等。多年前，在最初的 DOM 构想中，这些对象是唯一可用的对象，而现代 DOM 则在 document 对象下为页面的每个元素添加了对象。

为更好地理解每个元素都有一个 document 对象的概念，让我们来看看清单 6.4 中的简单 HTML 文档。该文档包含通常的 <head> 和 <body> 部分，以及一个标题和一段文本。

### 清单 6.4 简单的 HTML 文档

```html
<!DOCTYPE html>

<html lang="en">
<head>
<title>A Simple HTML Document</title>
</head>
<body>
<h1>This is a Level-1 Heading.</h1>
<p>This is a simple paragraph.</p>
</body>
</html>
```

与所有 HTML 文档一样，这个文档由各种 *容器* 及其内容组成。`<html>` 标签形成一个包含整个文档的容器，`<body>` 标签包含页面主体，等等。

在 DOM 中，页面中的每个容器及其内容都由一个对象表示。这些对象被组织成树状结构，`document` 对象本身位于树的根部，而标题和文本段落等单个元素位于树的叶节点。图 6.5 显示了这些关系的图示。

在以下部分中，你将更仔细地检查 DOM 的结构。

![](img/fd1a045802321d7c8ab685a617971216_169_0.png)

图 6.5 DOM 如何表示 HTML 文档。
