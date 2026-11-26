

它们会向下级联。但是，第一个 <p> 标签会覆盖颜色样式并将其更改为蓝色。最终结果是，第一行（未被段落标签包围）是绿色的，第一个正式段落是蓝色的，第二个正式段落保留了级联的绿色颜色。

如果你独自读懂了上面的描述，恭喜你。如果你是在我的文字解释后才理解的，也恭喜你。理解 CSS 并不像理解火箭科学那么难，尽管许多人会试图让你相信它很难（很可能是为了收取高额咨询费！）。

与许多 Web 技术一样，CSS 多年来不断发展。CSS 的原始版本，即层叠样式表第 1 级（CSS1），创建于 1996 年。后来的 CSS 2 标准创建于 1998 年，CSS 2 至今仍在使用。所有现代 Web 浏览器都支持 CSS 2，您可以放心使用 CSS 2 样式表，无需过多担心。因此，当我在本书中提到 CSS 时，指的是 CSS 2。

您可以在 http://www.w3.org/Style/CSS/ 找到完整的 CSS 参考指南。本章剩余部分将解释如何充分利用 CSS。

## 基本样式表

尽管功能强大，样式表也可以简单创建。请考虑图 3.1 和图 3.2 中所示的网页。这些页面共享多个可放入公共样式表的可视属性：

- 它们为标题使用大号加粗 Verdana 字体，为正文使用常规大小和粗细的 Verdana 字体
- 它们使用名为 logo.gif 的图像，浮动在内容中和页面右侧。
- 所有文本均为黑色，子标题除外，子标题为紫色。
- 它们在左侧和顶部设有边距。
- 文本行之间有垂直间距。
- 脚注居中且使用小号字体。

图 3.1 本页面使用样式表来微调文本和图像的外观和间距。

![](img/3870a92c21cd6c467f898ec70773caaf_56_0.png)

图 3.2 本页面使用与图 3.1 中所示相同的样式表，从而保持一致的外观和感觉。

![](img/3870a92c21cd6c467f898ec70773caaf_56_1.png)

清单 3.1 显示了指定这些属性的样式表代码。

## 清单 3.1 单个外部样式表

```
body {
    font-size: 10pt;
    font-family: Verdana, Geneva, Arial, Helvetica, sans-serif;
    color: black;
    line-height: 14pt;
    padding-left: 5pt;
    padding-right: 5pt;
    padding-top: 5pt;
}

h1 {
    font: 14pt Verdana, Geneva, Arial, Helvetica, sans-serif;
    font-weight: bold;
    line-height: 20pt;
}

p.subheader {
    font-weight: bold;
    color: #595367;
}

img {
    padding: 3pt;
    float: right;
}

a {
    text-decoration: none;
}

a:link, a:visited {
    color: #809466;
}

a:hover, a:active {
    color: #FF9933;
}

div.footer {
    font-size: 9pt;
    font-style: italic;
    line-height: 12pt;
    text-align: center;
    padding-top: 30pt;
}
```

乍看之下，这可能似乎是大量代码，但如果仔细观察，你会发现每行代码并没有太多信息。将单个样式规则放在各自的行上是一种相当标准的做法，有助于使样式表更易读，但这只是个人偏好；只要继续使用分号分隔每条规则，你也可以将所有规则放在同一行上（稍后将详细介绍）。说到代码可读性，你可能首先注意到的关于这个样式表代码的一点是，它看起来一点也不像普通的 HTML 代码。CSS 使用一种完全自有的语言来指定样式表。

当然，清单中包含了一些熟悉的 HTML 标签。你可能会猜到，样式表中的 body、h1、p、img、a 和 div 指的是将应用该样式表的 HTML 文档中的相应标签。每个标签名称后面的花括号包含了该标签内所有内容应如何显示的规范。

在这种情况下，样式表规定所有正文应以 10 点的大小渲染，使用 Verdana 字体（如果可能），颜色为黑色，行间距为 14 点。如果用户未安装 Verdana 字体，样式表中的字体列表表示浏览器应查找可用字体的顺序：首先是 Geneva，然后是 Arial，接着是 Helvetica。如果用户都没有这些字体，浏览器将使用可用的默认无衬线字体。此外，页面的左、右和上边距各应为 5 点。

<h1> 标签内的任何文本都应以 14 点的加粗 Verdana 字体渲染。接下来，仅使用 <p> 标签的任何段落都将继承 body 元素指示的所有样式。但是，如果 <p> 标签使用名为 subheader 的特殊类，文本将显示为加粗且颜色为 #593d87（一种紫色）。

> 注释 你可以使用样式表指定任意大小的字体，尽管某些显示设备和打印机可能无法正确处理大于 200 点的字体。

清单 3.1 中每个度量值后面的 pt 表示点（1 英寸等于 72 点）。如果您愿意，可以使用英寸（in）、厘米（cm）、像素（px）或字母 m 的宽度（称为 em，em）来指定任何样式表度量值。

你可能已经注意到，清单中的每个样式规则都以分号（;）结尾。分号用于分隔样式规则。因此，惯例是每个样式规则都以分号结尾，这样你可以轻松地在其后添加另一个样式规则。

要将此样式表链接到 HTML 文档，请在每个文档的 <head> 部分中包含一个 <link /> 标签。清单 3.2 显示了图 3.1 中页面的 HTML 代码。它包含以下 <link /> 标签：

```
<link rel="stylesheet" type="text/css" href="styles.css" />
```

这假设样式表存储为与 HTML 文档同一文件夹中的 styles.css 文件。只要 Web 浏览器支持样式表——所有现代浏览器都支持样式表——样式表中指定的属性就会应用到页面内容中，而无需任何特殊的 HTML 格式代码。这证实了 XHTML 的最终目标，即在网页内容与显示该内容所需的特定格式之间提供分离。

## 清单 3.2 图 3.1 中页面的 HTML 代码

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>About BAWSI </title>
<link rel="stylesheet" type="text/css" href="styles.css" />
</head>
<body>
<h1>About BAWSI</h1>
<p><img src="logo.gif" alt="BAWSI logo" />The Bay Area Women’s Sports Initiative (BAWSI) is a public benefit, nonprofit corporation with a mission to create programs and partnerships which bring athletes bring health, hope and wholeness to our community. Founded in 2005 by Olympic and World Cup soccer stars Brandi Chastain and Julie Foudy and Marlene Bjornsrud, former general manager of the San Jose CyberRays women’s professional soccer team, BAWSI provides a meaningful path for women athletes to become a more visible and valued part of the Bay Area sports culture.</p>
<p class="subhead">BAWSI’s History</p>
<p>In just a few years, BAWSI’s inspired by one of the most spectacular achievements in women’s sports history and born out of one its biggest disappointments... </p>
<p><a href="re:seconddate.html">continue reading</a></p>
<div class="footer">Copyright &copy; 2005-2009 BAWSI (www.bawsi.org). All rights reserved. Used with permission.</div>
</body>
</html>
```

清单 3.2 中的代码很有趣，因为它不包含任何格式。换句话说，HTML 代码中没有任何内容规定文本和图像的显示方式——没有颜色，没有字体，什么都没有。然而，由于链接到外部样式表 styles.css，页面仍被仔细格式化并渲染到屏幕上。这样做的真正好处在于

### 提示

在大多数 Web 浏览器中，你可以通过打开 .css 文件并选择记事本或其他文本编辑器作为辅助应用程序来查看样式表中的样式规则。（要确定 .css 文件的名称，请查看链接到它的任何网页的 HTML 源代码。）要编辑自己的样式表，只需使用文本编辑器即可。

### 注释

尽管 CSS 在所有现代 Web 浏览器中都得到广泛支持，但并非总是享有如此广泛的支持。此外，并非每个浏览器对 CSS 的支持都完美无缺。要了解各浏览器在 CSS 支持方面的对比情况，请访问此网站：http://www.quirksmode.org/css/contents.html。

