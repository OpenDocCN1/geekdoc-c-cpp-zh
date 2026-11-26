

**注意**

float 样式属性实际上比这里描述的更强大，而且实际上不仅适用于图像。您可以创造性地使用 float 样式属性来实现一些有趣的页面布局，您将在本书后面部分了解。

**注意**

请注意在清单 8.3 中使用的两个 `<img />` 标签的 style 属性中添加了 padding。这个 padding 在图像和文本之间提供了一些呼吸空间——图像四周各 6 像素。您将在第 9 章“使用边距、填充、对齐和浮动”中了解更多关于 padding 的内容。

您也可以通过在 `<img />` 标签内直接使用 float 样式属性来让文本环绕图像。

在清单 8.3 中，`<img style="float:left;" />` 将第一个图像左对齐并让文本环绕其右侧，如您所料。同样，`<img style="float:right;" />` 将第二个图像右对齐并让文本环绕其左侧。图 8.14 显示了这些图像在网页上的对齐方式。没有将图像居中浮动的概念，因为无法确定如何在其两侧环绕文本。

## 清单 8.3 使用 text-align 样式在网页上对齐图像

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>More Spectacular Yosemite Views</title>
</head>
<body>
<h1>More Spectacular Yosemite Views</h1>
<p><img src="elcap_sm.jpg" alt="El Capitan" width="100"
height="75" style="float:left; padding: 6px;" /><strong>Caption</strong> is a 3,000-foot (910 m) vertical rock formation
in Yosemite National Park, located on the north side of Yosemite
Valley, near its western end. The granite monolith is one of the
world’s favorite challenges for rock climbers. The formation was
named “El Capitan” by the Mariposa Battalion when it explored the
valley in 1851.</p>
<p><img src="tunnelview_sm.jpg" alt="Tunnel View" width="100"
height="80" style="float:right; padding: 6px;" />Tunnel View is a viewpoint on State Route 41 located directly
east of the Wawona Tunnel as one enters Yosemite Valley from the south.
The view looks east into Yosemite Valley including the southwest face
of El Capitan, Half Dome, and Bridalveil Falls. This is, to many, the
first view of the popular attractions in Yosemite.</p>
</body>
</html>
```

![](img/dc3540d1870e97001a88e6a215b15714_175_0.png)

图 8.14 显示清单 8.3 中的图像对齐效果。

## 垂直图像对齐

有时，您可能希望在文本行中间插入一张小图片；或者您可能希望将一行文本作为说明放在图片旁边。无论哪种情况，能够控制文本和图像的垂直对齐方式都很有用。图像底部应与字母底部对齐，还是应将文本和图像全部排列使其中间对齐？您可以在这几种选项及其他几种选项之间进行选择：

- 要使图像顶部与同一行中最高的图像或字母顶部对齐，请使用 `<img style="vertical-align:text-top" />`。
- 要使图像底部与文本底部对齐，请使用 `<img style="vertical-align:text-bottom" />`。
- 要使图像中间与同一行中所有内容的整体垂直中心对齐，请使用 `<img style="vertical-align:middle" />`。
- 要使图像底部与文本基线对齐，请使用 `<img style="vertical-align:baseline" />`。

这四个选项都在清单 8.4 中使用，并在图 8.15 中显示。现在页面上垂直列出了四个缩略图，每个图像旁都有描述性文本。vertical-align 样式属性的各种设置用于对齐每个图像及其相关文本。

> > **注意**
> > vertical-align 样式属性还支持 top 和 bottom 值，可用于将图像与元素行的整体顶部或底部对齐，而不考虑行中的任何文本。

**提示**

如果在 `<img />` 标签中不包含任何对齐属性，图像底部将与旁边任何文本的基线对齐。这意味着您实际上永远不需要键入 style="vertical-align: baseline;"，因为默认情况下会假定此设置。但是，如果您为图像指定了边距，并希望与文本的对齐更精确一些，则可能希望将 vertical-align 属性显式设置为 text-bottom。请查看图 8.15 中显示的最后一张图片，看看由于图像边距导致文本出现在图像稍下方的示例——这是 vertical-align 的基线设置的结果。

## 清单 8.4 使用 vertical-align 样式将文本与图像对齐

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Small But Mighty Spectacular Yosemite Views</title>
</head>
<body>
<h1>Small But Mighty Yosemite Views</h1>
<p><img src="elcap_sm.jpg" alt="El Capitan" width="100"
height="75" style="vertical-align:text-top;" /><strong>El Capitan</strong> is a 3,000-foot (910 m) vertical rock formation
in Yosemite National Park.</p>
<p><img src="tunnel_sm.jpg" alt="Tunnel View" width="100"
height="80" style="vertical-align:text-bottom;" /><strong>Tunnel View</strong> looks east into Yosemite Valley.</p>
<p><img src="upperyose_sm.jpg" alt="Upper Yosemite Falls"
width="87" height="100" style="vertical-align:middle;" /><strong>Upper Yosemite Falls</strong> are 1,430 feet and are among the twenty highest
waterfalls in the world.</p>
<p><img src="hangingrock_sm.jpg" alt="Hanging Rock" width="100"
height="75" style="vertical-align:baseline;" /><strong>Hanging Rock</strong>, off Glacier Point, used to be a popular spot for people
to, well, hang from. Crazy people.</p>
</body>
</html>
```

图 8.15 显示清单 8.4 中使用的垂直图像对齐选项。

![](img/dc3540d1870e97001a88e6a215b15714_176_0.png)

## 将图像转换为链接

您可能在图 8.12 中注意到，页面上的图像相当大，在这个特定示例中没问题，但在您试图展示多张图像时并不理想。在这种情况下，创建链接到每张图像较大版本的较小图像缩略图更有意义。然后，您可以在页面上排列缩略图，以便访问者可以轻松查看所有内容，即使他们只看到实际（较大）图像的较小版本。缩略图是您可以使用图像链接来丰富页面的许多方式之一。

要将任何图像转换为指向另一页或另一张图像的可点击链接，可以使用之前用于创建文本链接的 `<a href>` 标签。清单 8.5 包含对清单 8.3 的修改代码（后者已使用了缩略图），以提供指向图像较大版本的链接。为确保用户知道要点击缩略图，图像和一些辅助文本被包含在一个 `<div>` 中，如图 8.16 所示。

## 清单 8.5 使用缩略图创建有效的图像链接

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>More Spectacular Yosemite Views</title>
<style type="text/css">
div.imageleft {
float:left;
clear: all;
text-align:center;
font-size:9px;
font-style:italic;
}
div.imageright {
float:right;
clear: all;
text-align:center;
font-size:9px;
font-style:italic;
}
img {
padding: 6px;
border: none;
}
</style>
</head>
<body>
<h1>More Spectacular Yosemite Views</h1>
<p><div class="imageleft">
<a href="http://www.flickr.com/photos/nofancyname/61425439/"><img
src="elcap_sm.jpg" alt="El Capitan" width="100" height="75"/></a>
<br/>click image to enlarge</div></p>
<p>El Capitan is a 3,000-foot (910 m) vertical rock formation in Yosemite
National Park, located on the north side of Yosemite Valley, near its western
end. The granite monolith is one of the world's favorite challenges
for rock climbers. The formation was named "El Capitan" by
the Mariposa Battalion when it explored the valley in 1851.</p>
<p><div class="imageright">
<a href="http://www.flickr.com/photos/nofancyname/614287355/"><img
src="tunnelview_sm.jpg" alt="Tunnel View" width="100" height="80"/></a>
<br/>click image to enlarge</div></p>
<p>The Viewpoint on State Route 41 located directly east of the Wawona Tunnel
as one enters Yosemite Valley has some of the most famous views of
Yosemite Valley including the southwest face of El Capitan, Half Dome,
and Bridalveil Falls. This is, to many, the first views of the popular
attractions in Yosemite.</p>
</body>
</html>
```

图 8.16 将缩略图用作链接可改善使用大图像的页面布局。

![](img/dc3540d1870e97001a88e6a215b15714_178_0.png)

清单 8.5 中的代码使用了将在后续章节中更详细解释的其他样式，但您应该能够弄清楚基本知识：

- `<a>` 标签将这些特定图像链接到较大版本，在此情况下，这些版本存储在外部服务器上（在 Flickr 上）。
- `<div>` 标签及其样式用于对齐这些图形集和说明文本（还包含一些填充）。

