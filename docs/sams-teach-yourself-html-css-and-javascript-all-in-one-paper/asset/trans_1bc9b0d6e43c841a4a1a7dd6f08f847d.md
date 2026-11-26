

![](img/3870a92c21cd6c467f898ec70773caaf_433_0.png)

图 20.6 这是在 <frame /> 标签中添加了属性后，代码如清单 20.8 所示的页面。

## 使用 JavaScript 对象处理框架

当窗口包含多个框架时，每个框架在 JavaScript 中都由一个框架对象表示。该对象等效于窗口对象，但专门用于处理该框架。框架对象的名称与你在 <frame> 标签中为其指定的 NAME 属性相同。

还记得 window 和 self 关键字吗，它们指代当前窗口？在使用框架时，这些关键字指代当前框架。另一个关键字 parent，使你能够引用主窗口。

窗口中的每个框架对象都是父窗口对象的子对象。假设你使用以下 HTML 定义一组框架：

```
<frameset rows="*, *" cols="*, *">
<frame name="topleft" src="topleft.html">
<frame name="topright" src="topright.html">
<frame name="bottomleft" src="bottomleft.html">
<frame name="bottomright" src="bottomright.html">
</frameset>
```

这只是将窗口分成四个部分。如果你在 topleft.html 文件中有一个 JavaScript 脚本，它将把其他窗口称为 parent.topright、parent.bottomleft 等等。关键字 window 和 self 将引用 topleft 框架。

注意 如果你使用嵌套框架集，事情会稍微复杂一些，window 仍然表示当前框架，parent 表示包含当前框架的框架集，而 top 表示包含所有其他框架的主框架集。

## frames 数组

与按名称引用文档中的框架不同，你可以使用 frames 数组。这个数组存储了文档中每个框架的信息。框架从零开始索引，并从框架集文档中的第一个 <frame> 标签开始。

例如，你可以使用数组引用来引用前面示例中定义的框架：

- parent.frames[0] 等效于左上角框架。
- parent.frames[1] 等效于右上角框架。
- parent.frames[2] 等效于左下角框架。
- parent.frames[3] 等效于右下角框架。

你可以使用任一种方法互换地引用框架，并根据你的应用程序，应使用最方便的方法。例如，包含 10 个框架的文档可能更容易通过编号使用，但如果框架有有意义的名称，简单的两个框架文档则更容易使用。

## 使用内联框架

内联框架没有常规框架那样的可用性问题，但内联框架用于不同的原因。<iframe> 不再是纯粹的布局技巧，而是很像 <object> 标签——用于在现有文档中放置一块内容。在 <object> 标签的情况下，这个“东西”通常是多媒体。你可以使用 <iframe> 来嵌入一个完全独立的 HTML 文档、图像或其他源。清单 20.9 和清单 20.10 显示了生成图 20.7 中所示内联框架的代码。

## 清单 20.9 调用 <iframe> 的 XHTML 代码

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Using an iframe</title>
<style type="text/css">
body { background-color:#CCCCCC; }
```

## 清单 20.9 续

```
iframe {
    width:500px;
    height:100px;
    border:1px solid black;
    background-color:#FFFFFF;
}
</style>
</head>
<body style="background:#00CCCC">
<h1 style="text-align:center">Inline Frame Example</h1>
<div style="text-align:center">
    <iframe src="iframe_src.html">
    <p>Uh oh...your browser does not support iframes.</p>
    </iframe>
</div>
</body>
</html>
```

## 清单 20.10 清单 20.9 中调用的 <iframe> 的源

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
    "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
    <title>iframe source</title>
    <style type="text/css">
    body { background-color:#FFFFFF; }
    p    { color: #FF0000;
           font-weight: bold;
         }
    </style>
</head>
<body>
    <p>I AM A SOURCE DOCUMENT...inside an iframe.</p>
</body>
</html>
```

在清单 20.9 中，你尚未遇到的唯一 XHTML 代码就是 <iframe> 本身。你可以看到，它需要 src 属性的值——即源——并且你可以使用样式来定义宽度、高度、边框类型和背景颜色（以及其他内容）。清单 20.10 显示了 <iframe> 的源，它只是一个包含一些文本和样式的常规文件。

图 20.7 清单 20.9 调用的内联框架，其代码如清单 20.10 所示。

![](img/3870a92c21cd6c467f898ec70773caaf_436_0.png)

内联框架常用于从其他网站获取内容。常见用途包括从第三方广告服务向用户投放广告，以及使用 Google 的网站搜索向用户显示搜索结果（利用 Google 的搜索技术）。图 20.8 显示了一个使用 `<iframe>` 将搜索结果拉入自定义网站模板的实例。

图 20.8 使用 `<iframe>` 显示 Google 自定义搜索结果。

![](img/3870a92c21cd6c467f898ec70773caaf_436_1.png)

在图 20.8 中，白色区域中的所有内容实际上是 <iframe> 中的内容，其源是 Google 网站上的一个脚本，该脚本运行并在 Digital Inspiration 网站的模板中显示内容。如果你仔细观察图 20.8——而且我不相信你能在图中看到它——你可以看到实际 <iframe> 本身周围有一个淡灰色边框。与你在本章前面学到的 <frame /> 不同，<iframe> 将长期存在，并且仍然是 HTML5 的一部分。

## 总结

在本章中，你学习了如何使用 window 对象处理浏览器窗口，并使用其属性和方法设置超时和显示对话框。你还学习了 JavaScript 如何处理框架文档。

至于框架文档本身，你学习了如何通过将 Web 浏览器窗口分割为框架来同时显示多个页面。你学习了如何使用框架集文档定义框架的大小和布局，以及哪些 Web 内容将加载到每个框架中。你学习了如何创建链接，这些链接会更改你选择的任何框架的内容，而其他框架保持不变。你还了解了一些可选设置，这些设置控制框架中可调整大小的边框和滚动条的外观。最后，你学习了如何使用内联框架来显示来自你的网站或其他网站的内容。

表 20.1 总结了本章中涵盖的标签和属性。

| 标签/属性 | 功能 |
| :--- | :--- |
| `<frame />` | 在 `<frameset>` 中定义单个框架。 |
| 属性 | |
| `src="url"` | 要在此框架中显示的文档的 URL。 |
| `id="name"` | 用于在 `<a href>` 链接的 target 属性中定位此框架的名称；符合 XHTML 标准。 |
| `name="name"` | 用于在 `<a href>` 链接的 target 属性中定位此框架的名称。最终将被 `id` 取代，但目前仍然有用，因为它在当前 Web 浏览器中有效。 |
| `scrolling="yes/no/auto"` | 确定框架是否有滚动条。可能的值为 yes、no 和 auto。 |
| `noresize="noresize"` | 防止用户使用鼠标调整此框架（以及可能相邻的框架）的大小。 |
| `<frameset>...</frameset>` | 将主窗口分割为一组框架，每个框架可以显示单独的文档。 |
| `rows="numrows"` | 将窗口或框架集垂直分割为由数字（例如 7）、总窗口宽度的百分比（例如 25%）或星号（*）指定的若干行，星号表示框架应占用所有剩余空间或在框架之间均匀分配空间（如果指定了多个 * 框架）。 |
| `cols="numcols"` | 工作方式类似于 rows，只不过窗口或框架集水平分割为列。 |
| `frameborder="1/0"` | 指定是否为框架显示边框。选项为 1（是）和 0（否）。 |
| `<noframes>...</noframes>` | 为不支持框架的浏览器提供 `<frameset>` 文档中的替代文档主体（通常包含 `<body>...</body>`）。 |
| `<iframe>...</iframe>` | 创建内联框架；接受与 `<frame />` 相同的所有属性，并可以使用 CSS 进行样式设置。 |

