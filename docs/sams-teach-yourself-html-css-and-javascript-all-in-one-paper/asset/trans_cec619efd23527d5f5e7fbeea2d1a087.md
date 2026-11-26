

![](img/3870a92c21cd6c467f898ec70773caaf_239_0.png)

**图 11.5** 边距和内边距会更改使用 inside 列表样式位置的项目的显示方式。

在图 11.5 中，第二个和第三个列表项的 list-style-position 值均为 inside。但是，第二个列表项的 margin-left 值为 12 像素，第三个列表项的 padding-left 值为 12 像素。虽然两个内容块（列表指示符加上文本）都显示围绕项目符号换行的文本，并且这些块在定义列表项的灰色区域内的位置相同，但受影响的区域是列表本身中的列表项。

如您所料，margin-left 值为 12 像素的列表项会显示 12 像素的红色，透过列表项周围透明的边距显露出来。同样，padding-left 值为 12 像素的列表项在内容开始前会显示 12 像素的灰色背景（列表项的背景）。内边距在元素内部；外边距在元素外部。

通过了解边距和内边距如何影响列表项及其所在的列表，您应该能够在网站中创建纯 CSS 的导航元素，而不依赖外部图像。本章稍后，您将学习如何创建垂直和水平导航菜单以及下拉菜单。

## 使用列表项和 CSS 创建图像映射

在第 8 章中，您学习了如何在 HTML 中使用 <map>/ 标签创建客户端图像映射。图像映射使您能够定义图像的一个区域并为该区域分配链接（而不必将图像切片成碎片，为单个碎片应用链接，然后在 HTML 中将图像重新拼接在一起）。但是，您也可以仅使用有效的 XHTML 和 CSS 来创建图像映射。

> **注意**
> 
> 有关创建 XHTML 和 CSS 图像映射的多个教程链接，请访问 http://designreviver.com/tutorials/css-image-maps-techniques-and-tutorials/。这些教程中的交互性工具各不相同，有些可能会引入超出本书范围的客户端编码，但解释非常详尽。

清单 11.2 中的代码生成的图像映射与图 11.6 所示的类似。（清单 11.2 中的代码不会生成图中所示的红色边框。）边框是添加到图中以突出显示定义的区域。当代码在 Web 浏览器中呈现时，它看起来只是一个带有放置图像的网页。当鼠标悬停在“热点”区域上时，操作就会发生。

## 清单 11.2 使用 CSS 创建图像映射

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>CSS Image Map Example</title>
<style type="text/css">
#theImg {
width:500px;
height:375px;
background:url(tea_shipment.jpg) no-repeat;
position:relative;
border: 1px solid #000000;
}
#theImg ul {
margin:0px;
padding:0px;
list-style:none;
}
#theImg a {
position:absolute;
text-indent: -1000em;
}
#theImg a:hover {
border: 1px solid #ffffff;
}
#ss a {
top:0px;
left:5px;
width:80px;
height:225px;
}
#gn a {
top:226px;
left:15px;
width:70px;
height:110px;
}
#ib a {
top:225px;
left:85px;
width:60px;
height:90px;
}
#iTEA a {
top:100px;
left:320px;
width:178px;
height:125px;
}
#iTEA2 a {
top:225px;
left:375px;
width:120px;
height:115px;
}
</style>
</head>
<body>
<div id="theImg">
<ul>
<li id="ss"><a href="[some URL]"
title="Sugarshots">Sugarshots</a></li>
<li id="gn"><a href="[some URL]"
title="Golden Needle">Golden Needle</a></li>
<li id="ib"><a href="[some URL]"
title="Irish Breakfast">Irish Breakfast</a></li>
<li id="ITEA"><a href="[some URL]"
title="Irish Breakfast">Irish Breakfast</a></li>
<li id="ITEA2"><a href="[some URL]"
title="IgenuiTEA">IgenuiTEA</a></li>
</ul>
</div>
</body>
</html>
```

如清单 11.2 所示，样式表有不少条目，但实际 HTML 非常简短。列表项用于创建五个不同的可点击区域；这些“区域”是赋予特定高度和宽度并放置在背景图像之上的列表项。如果从围绕列表的 <div> 的背景中移除图像，列表项仍然存在且仍可点击。

让我们逐一讲解样式表，以便您了解构成此 XHTML 和 CSS 图像映射的各个部分，其最基本的层面上只是一个链接列表。

**图 11.6** CSS 使您能够在图像映射中定义热点。

![](img/3870a92c21cd6c467f898ec70773caaf_242_0.png)

链接列表包含在一个名为“theImg”的 `<div>` 中。在样式表中，此 `<div>` 被定义为宽 500 像素、高 375 像素且带有 1 像素实心黑色边框的块级元素。该元素的背景是一张名为 `tea_shipment.jpg` 的图像，位置固定且不重复。您看到的下一段 HTML 是无序列表（`<ul>`）的开始。在样式表中，此无序列表四周的外边距和内边距均为零像素，且 `list-style` 设置为 none——列表项前不会显示任何图标。

列表项文本本身永远不会显示给用户，原因是 `<div>` 内所有 `<a>` 标签的样式表条目中使用了此技巧：

```
text-indent: -1000em;
```

通过将文本负向缩进 1000 em，您可以确保文本永远不会显示。它确实存在，但位于浏览器窗口左侧 1000 em 处的不可视区域。换句话说，如果您抬起左手并将其放在电脑显示器一侧，`text-indent: -1000em` 会将文本放在小指左侧的某个位置。但这正是我们想要的，因为我们不需要看到文本链接。我们只需要将一个区域定义为链接，以便用户的光标在滚过网站上任何链接时都会发生变化。

当用户的光标悬停在包含链接的列表项上时，该列表项会显示一个实心白色的一像素边框，这要归功于样式表中的以下条目：

```
#theImg a:hover {
    border: 1px solid #ffffff;
}
```

然后，根据图像中应为可点击区域的位置来定义和放置列表项本身。例如，带有“ss” id 的列表项（用于“Sugarshots”，即图中所示的项目名称），其左上角距 `<div>` 顶部零像素，距 `<div>` 左边缘五像素。该列表项宽 80 像素，高 225 像素。对“gn”、“ib”、“ITEA”和“ITEA2”列表项也做出了类似的样式声明，以便与这些 ID 关联的链接区域相对于图像出现在特定位置。

## 导航列表与常规列表的区别

当我们谈论使用列表来创建导航元素时，我们的真正意思是使用 CSS 以网站访问者期望的导航外观来显示内容——简而言之，与简单的项目符号或编号列表不同。虽然导航元素本质上是一个链接列表，但这些链接通常以一种方式显示，使用户清楚地知道应该与内容进行交互：

- 用户的鼠标光标将发生变化，以指示该元素可点击。
- 当鼠标悬停在元素上方时，元素周围的区域外观会发生变化。
- 内容区域在视觉上与常规文本分开。

较早的创建导航方法往往依赖于图像——例如带有斜角边缘的图形以及为背景和文本使用对比色——再加上使用 JavaScript 进行客户端编程，以根据鼠标操作处理图像交换。但是，使用纯 CSS 从列表项创建导航可以产生更易用、更灵活且更符合搜索引擎友好的显示，所有使用各种设备的用户都可以访问。

无论您的导航元素布局如何——水平或垂直——本章都讨论了两个级别的导航：主导航和

