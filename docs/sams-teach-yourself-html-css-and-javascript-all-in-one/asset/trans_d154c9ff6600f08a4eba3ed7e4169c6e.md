

## 清单 20.4（续）

```
</div>    "This is the default."); />
</form>
</body>
</html>
```

本文档显示三个按钮，每个按钮都使用事件处理程序显示一个对话框。

图 20.3 展示了清单 20.4 中脚本的实际运行效果。当前显示的是提示对话框，并显示默认值。

图 20.3 对话框示例的输出，包括一个提示对话框。

![](img/dc3540d1870e97001a88e6a215b15714_426_0.png)

## 使用框架

浏览器还支持框架，可让您将浏览器窗口划分为多个窗格。每个框架可以包含一个独立的 URL 或脚本的输出。

您可能访问过这样的网站：浏览器窗口看似允许您在几个不同的页面之间移动。事实是，浏览器确实允许您一次查看多个页面，方法是将浏览器窗口分隔为包含独立网页的区域；每个区域称为一个框架。当然，从用户的角度来看，一切汇聚在一起形成一个单一的网页内容窗口，但背后运行着独立的页面。

框架是浏览器窗口内的一个矩形区域，与其他框架中的其他页面一起显示一个网页。乍一看，图 20.4 可能看起来像一个普通的网页，但实际上是两个独立的 HTML 页面，都显示在同一个浏览器窗口中。每个页面都在自己的框架中显示，水平排列，并由水平栏分隔。

![](img/dc3540d1870e97001a88e6a215b15714_427_0.png)

图 20.4 框架允许一次显示多个网页。

如果使用框架，通常是用来创建利用一组静态导航链接的框架站点；您可以在图 20.4 的顶部框架中看到这些链接。当单击此示例中的某个链接时，顶部框架不会改变；新页面将加载并在底部框架中显示（参见图 20.5）。

![](img/dc3540d1870e97001a88e6a215b15714_427_1.png)

图 20.5 单击“Products”会打开一个新的底部页面，但保持顶部框架不变。

您应该知道，框架在网页设计中长期以来一直是一个棘手的问题。其优势从未真正超过劣势，但由于浏览器对 HTML 和 CSS 标准的支持存在差异，尽管有缺陷，框架仍被视为实现某些目标的一种方式。作为一名 Web 开发人员，我不建议出于以下原因使用框架：

- 框架违背了 Web 的基本概念，即通过单个 Web 地址（URL）访问的单个 Web 内容实例之间的超文本连接。
- 打印框架站点的部分内容非常困难；除非您单击要打印的特定框架，并从上下文菜单（如果可用）中选择“打印此框架”，否则打印的将只是框架集本身，其中没有任何内容。
- 如果框架缺乏适当的编码，或者代码虽正确但被用于恶意目的，用户可能会被困在框架站点内，无法查看框架外部的外部内容。
- 历史上，框架曾被用作替代标准、专业、可访问的 Web 开发和设计方法的手段。当 CSS 布局这一更好的选择可用时，没有理由选择次选方案。
- 出于这些（以及其他）原因，框架已从 HTML5 标准中删除。过时的 `<frame />`、`<frameset>` 和 `<noframes>` 标签将在未来不再可用。

尽管存在这些缺陷，在接下来的几个部分中，您将学习如何创建一个非常简单的框架站点。您很可能仍会遇到框架站点，并且可能需要知道如何在不使用框架的情况下重现站点的外观和感觉。在这种情况下，了解框架的构建方式非常重要，以便您可以成功地将其解构。

此外，您将了解一种框架——`<iframe>`——它确实服务于重要目的，并且仍将存在于 HTML5 中。

## 构建框架集

本节将向您展示如何创建图 20.4 和 20.5 中所示的简单框架站点。每个框架的内容都作为普通 HTML 页面创建。这些页面是 top.html（用于导航）、home.html、products.html、services.html 和 contact.html。这些页面不包含您在其他章节中未见过的任何标签。使用一种称为框架文档的特殊页面将页面组合在一起；在此情况下，该文档是 index.html。

## 创建框架文档

_框架文档_ 是一个 HTML 页面，它指示 Web 浏览器将其窗口拆分为多个框架，并指定每个框架中应显示哪个网页。

框架文档实际上没有内容。它只告诉浏览器加载哪些其他页面以及如何在浏览器窗口中排列它们。清单 20.5 显示了图 20.4 和 20.5 中所示示例框架站点的框架文档。

## 清单 20.5 图 20.4 和 20.5 所示站点的框架文档

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Frameset//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Sample Framed Site</title>
</head>

<frameset rows="50,*">
<frame src="top.html" name="top" />
<frame src="home.html" name="main" />
<noframes>
<body>
<h1>Sample Framed Site</h1>
Your browser does not support frames. Sorry!
</body>
</noframes>
</frameset>
</html>
```

清单 20.4 使用 <frameset> 标签而不是 <body> 标签。通常包含在 <body> 标签中的任何标签都不能位于 <frameset> 标签内。本示例中的 <frameset> 标签包含一个 rows 属性，这意味着框架应像表格的水平行一样上下排列。如果您希望框架并排排列，请使用 cols 属性（而不是 rows 属性）。

您必须指定 rows 或 cols 的大小，可以是精确的像素值，也可以是浏览器窗口总大小的百分比。您还可以使用星号 (*) 来指示框架应填充窗口中可用的任何空间。如果多个框架具有 * 值，则剩余空间将在它们之间平均分配。

在清单 20.5 中，<frameset rows="50,*"> 将窗口垂直分割为两个框架。顶部框架将正好 50 像素高，底部框架将占据窗口中所有剩余空间。顶部框架包含文档 top.html（参见清单 20.6），底部框架包含 home.html（参见清单 20.7）。

> 注意
> 重要的是要注意，本示例页面中使用的 DTD
> 并非您在本书中一直使用的熟悉的 XHTML 1.1
> DTD。这是因为
> 标准 XHTML
> 1.1 DTD 不支持
> 框架。因此，要验证
> 带有框架的页面，您必须
> 改用 XHTML 1.0
> 框架 DTD，这是一种专门为
> 使用框架的页面设计的特殊 DTD。

提示 在清单 20.6 的框架集之后，<body> 和 </body> 标签之间有一个完整的网页。请注意，此页面的内容在图 20.4 或图 20.5 中完全不显示。所有支持框架的 Web 浏览器都会忽略 <noframes> 和 </noframes> 标签之间的任何内容。当今所有主要浏览器都支持框架，因此框架兼容性问题现在比过去不那么重要了。即便如此，包含 <noframes> 标签也足够简单，可以覆盖少数可能仍在使用古老浏览器的用户——当然，前提是您确实使用框架。

## 清单 20.6 示例框架站点的 top.html 导航栏

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Sample Framed Site</title>
<style type="text/css">
body {background-color:#5F9F9F; }
a { color: #FFFFFF; }
.main {
text-align:center;
color:#FFFFFF;
font-weight:bold;
font-size:16pt;
}
</style>
</head>
<body>
<div class="main">
<a href="home.html" target="main">HOME</a> ::
<a href="products.html" target="main">PRODUCTS</a> ::
<a href="services.html" target="main">SERVICES</a> ::
<a href="contact.html" target="main">CONTACT</a> ::
</div>
</body>
</html>
```

## 清单 20.7 示例框架站点中的 home.html 单内容框架

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Sample Framed Site</title>
```

