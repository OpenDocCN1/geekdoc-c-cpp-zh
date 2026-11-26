

## 清单 20.7 续

```
<style type="text/css">
body { background-color:#5F9F9F; }
</style>
</head>
<body>
<h1 style="text-align:center">Sample Framed Site: Home</h1>
<p style="text-align:center">This is an example of the
"home" page.</p>
</body>
</html>
```

## 注意

清单 20.6 和清单 20.7 中的页面分别使用 XHTML 1.0 过渡型和 XHTML 1.1 DTD。XHTML 1.1 DTD 更新且严格得多，但清单 20.6 中使用 target 属性要求使用 XHTML 1.0 过渡型 DTD 才能有效；清单 20.7 中没有任何内容在 XHTML 1.1 中是无效的。

在此示例中，顶部导航框架具有固定高度 50 像素。但由于你无法预测用户查看网页时窗口的大小，因此通常使用百分比而非精确像素值来规定行和列的大小往往更方便。例如，要使左侧框架占据浏览器窗口宽度的 20%，右侧框架占据剩余 80%，你可以键入以下内容：

```
<frameset cols="20%,80%">
```

每当你以像素指定任何框架大小时，最好在同一 frameset 中包含至少一个具有可变（*）宽度的框架，以便文档可以填充任何大小的窗口。

## 添加单独的框架

在 `<frameset>` 和 `</frameset>` 标记内，你应该有一个 `<frame />` 标记，指示在每个框架中显示哪个 HTML 文档。请注意，如果 `<frame />` 标记的数量少于 `<frameset>` 标记中定义的框架数量，则任何剩余框架将保持空白。

在每个 `<frame>` 标记中包含 src 属性，并指定要在该框架中加载的网页地址。如果你只想让框架中包含单个图像，可以放入图像文件的地址，而不是网页。

## 在框架和窗口之间创建链接

当你使用 `<frame />` 标记中的 name 属性为框架赋予唯一名称时，框架的真正威力才开始显现。然后，你可以通过在 `<a>` 标记中使用 target 属性，使页面上的任何链接更改该框架的内容。例如，清单 20.6 包含以下标记：

```
<frame src="home.html" name="main" />
```

> 注意 从技术上讲，name 标记已过时，并被 id 标记取代。但是，当前 Web 浏览器在将框架标识为目标时仍依赖 name 而非 id，且使用 name 仍然是有效的 XHTML。因此，目前在标识框架时，你需要继续使用 name 属性。当然，同时使用两个属性也没有坏处。

此代码在页面加载时在该框架中显示 home.html 页面，并将框架命名为“main”。

在顶部框架的代码中（如清单 20.7 所示），你将看到以下链接：

```
<a href="services.html" target="main">SERVICES</a>
```

当用户单击此链接时，services.html 将在名为 main 的框架（下方框架）中显示。如果省略了 target="main" 属性，services.html 页面将改在当前（顶部）框架中显示。

## 修改框架边框

有一些 HTML 属性可用于你的框架代码，以消除框架分隔线、通过减小边距大小在小框架中腾出更多空间，并强制框架不显示滚动条。清单 20.8 显示了清单 20.4 中代码的修改版本。对代码所做的两处更改是向 `<frame>` 标记添加以下属性：scrolling="no" 和 frameborder="0"。

## 清单 20.8. 图 20.6 所示网站的框架文档

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Frameset//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-frameset.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Sample Framed Site</title>
</head>
<frameset rows="50,*">
<frame src="top.html" name="top" scrolling="no" frameborder="0" />
<frame src="home.html" name="main" scrolling="no" frameborder="0" />
<noframes>
<body>
<h1>Sample Framed Site</h1>
Your browser does not support frames. Sorry!
</body>
</noframes>
</frameset>
</html>
```

![](img/dc3540d1870e97001a88e6a215b15714_433_0.png)

图 20.6 这是在向 `<frame>` 标记添加属性后，清单 20.8 中所示代码的页面。

## 将 JavaScript 对象用于框架

当窗口包含多个框架时，每个框架在 JavaScript 中都由一个框架对象表示。此对象等效于窗口对象，但专门用于处理该框架。框架对象的名称与你在 `<frame>` 标记中赋予它的 NAME 属性相同。

还记得 window 和 self 关键字吗，它们指当前窗口？在使用框架时，这些关键字改为指当前框架。另一个关键字 parent 使你能够引用主窗口。

窗口中的每个框架对象都是父窗口对象的子项。假设你使用以下 HTML 定义一组框架：

```
<frameset rows="*, *" cols="*, *">
<frame name="topleft" src="topleft.html">
<frame name="topright" src="topright.html">
<frame name="bottomleft" src="botleft.html">
<frame name="bottomright" src="botright.html">
</frameset>
```

这只是将窗口分为四个部分。如果你在 topleft.html 文件中有一个 JavaScript 脚本，它会将其他窗口称为 parent.topright、parent.bottomleft 等等。关键字 window 和 self 将引用 topleft 框架。

> 注意 如果你使用嵌套 frameset，情况会稍微复杂一些。window 仍然表示当前框架，parent 表示包含当前框架的 frameset，而 top 表示包含所有其他框架的主 frameset。

## frames 数组

与按名称引用文档中的框架不同，你可以使用 frames 数组。此数组存储文档中每个框架的信息。框架从零开始索引，并从 frameset 文档中的第一个 `<frame>` 标记开始。

例如，你可以使用数组引用来引用前一个示例中定义的框架：

- parent.frames[0] 等效于 topleft 框架。
- parent.frames[1] 等效于 topright 框架。
- parent.frames[2] 等效于 bottomleft 框架。
- parent.frames[3] 等效于 bottomright 框架。

你可以互换使用任一方法来引用框架，具体取决于你的应用程序，应使用最方便的方法。例如，包含 10 个框架的文档可能按编号使用更容易，但如果框架有有意义的名称，简单的双框架文档按名称使用更容易。

## 使用内联框架

内联框架没有常规框架相同的可用性问题，但内联框架用于不同的原因。内联框架不是纯粹的布局技巧，<iframe> 更多地类似于 <object> 标记——用于在现有文档中放置一段内容。在 <object> 标记的情况下，该“内容”通常是多媒体。你可以使用 <iframe> 嵌入完全独立的 HTML 文档、图像或其他源。清单 20.9 和清单 20.10 显示了生成图 20-7 中所示内联框架的代码。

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
iframe {
    width:500px;
    height:100px;
    border:1px solid black;
    background-color:#FFFFFF;
}
</style>
</head>
<body style="background:#CCCCCC">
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
p {
color: #FF0000;
font-weight: bold;
}
</style>
</head>
<body>
<p>I AM A SOURCE DOCUMENT...inside an iframe.</p>
</body>
</html>
```

你在清单 20.9 中尚未遇到的唯一 XHTML 代码是 <iframe> 本身。你可以看到，它需要 src 属性的值——即源——并且你可以使用样式来定义宽度、高度、边框类型和背景颜色（以及其他内容）。清单 20.10 显示了 <iframe> 的源，它只是一个包含一些文本和样式的常规文件。

