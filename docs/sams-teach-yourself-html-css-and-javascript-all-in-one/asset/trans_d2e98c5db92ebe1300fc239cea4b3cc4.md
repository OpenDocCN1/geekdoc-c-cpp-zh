

图 8.2 展示了一个色彩使用示例，这个示例很容易入选网页设计耻辱堂。我无法想象在严肃的网站中使用这些颜色和样式组合，但这里将其作为示例，说明颜色样式如何应用于各种元素。

![](img/dc3540d1870e97001a88e6a215b15714_155_0.png)

图 8.2
背景、文本和边框颜色都可以使用 CSS 设置。

清单 8.1 显示了用于生成图 8.2 的 XHTML 和 CSS 样式。

```
LISTING 8.1 Using Styles to Produce Background, Text, and Border Colors

<%@ page version="1.0" encoding="UTF-8"%>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Background, Text, and Border Colors</title>
</head>
<body>
<h1>Background, Text, and Border Colors</h1>
<p style="background-color:#CCCCCC;"
border:1px solid #000000; color:#FF0000">
Grey paragraph, black border, red text with a
<span style="color:#FFA500">orange </span>.</p>
<div style="width:300px; height:75px; margin-bottom: 12px;
background-color:#000000; border:2px dashed #FF0000;">
color: #FFFFFF;}
Black div, red border, white text. </div>
<table border="1">
<tr>
<td style="background-color: #00FF00">Green Table Cell</td>
<td style="background-color: #FF0000">Red Table Cell</td>
</tr>
<tr>
<td style="background-color: #FFFFFF">Blue Table Cell</td>
<td style="background-color: #0000FF">Yellow Table Cell</td>
</tr>
</table>
<blockquote style="background-color:#0000FF;
border:4px dotted #FFFFFF; color:#FFFFFF">Blue blockquote,
yellow border, white text.</p></blockquote>
</body>
</html>
```

查看清单 8.1 中使用的样式，你应该能够弄清楚几乎所有内容，但边框样式除外。在 CSS 中，边框不能仅指定颜色，还必须具有宽度和类型；在清单 8.1 中显示的第一个示例中，边框宽度为 1px，边框类型为 solid。在清单 8.1 中显示的第二个示例中，边框宽度为 2px，边框类型为 dashed。在清单 8.1 中显示的第四个示例中，边框宽度为 4px，边框类型为 dotted。

为网站选择颜色时，请记住少量即可发挥大作用——如果你真的喜欢某种明亮醒目的颜色，请将其作为强调色使用，而不是贯穿于主要设计元素。为了可读性，请记住浅色背景配深色文本比深色背景配浅色文本更易于阅读。

> 注意
> 说到图像编辑程序，Adobe 毫无疑问是佼佼者。但是，如果你没有使用计算机图形的经验，它既昂贵又相当复杂。有关 Adobe 产品的更多信息，请访问 Adobe 网站 http://www.adobe.com/。如果你打算购买他们的产品之一，可以从其网站下载免费评估版。

最后，请考虑可能色盲的观众所占的不小比例。为了无障碍访问，你可以考虑使用 http://colorfilter.wickline.org/ 上的 Colorblind Web Page Filter 工具，查看你的网站在色盲人士眼中的样子。

## 选择图形软件

为网站选择整体配色方案是一回事；创建或编辑放入这些模板中的图片则是另一回事——而且这超出了本书（甚至任何一本书）的范围。然而，在接下来的章节中，你将学习任何维护网站的人都应尽快掌握的几个基本操作。

你可以使用几乎任何图形程序来创建和编辑网站图片，从通常随计算机操作系统免费提供的简单画图程序，到昂贵的专业程序（如 Adobe Photoshop）。同样，如果你的计算机上连接了数码相机或扫描仪，它可能附带了一些能够创建网页图形的图形软件。还有几个免费的图像编辑器可供下载——甚至可以作为 Web 应用程序在线使用——它们专门处理摄影元素的操作。

如果你已经有自己认为适合创建网页图形的软件，请尝试使用它来完成接下来章节中描述的所有操作。如果你的软件无法完成这里涵盖的某些任务，那么它可能不是网页图形的好工具。在这种情况下，请从 http://www.gimp.org 下载并安装 GIMP。这个功能齐全的图形程序完全免费，并用于执行本章中显示的操作。

如果 GIMP 不适合你，可以考虑下载 Adobe Photoshop 或 Corel DRAW 的评估版。如果仅用于照片处理，有许多免费选项，都具有有用的功能。Google 的 Picasa 是其中之一，可免费在 http://picasa.google.com/ 获得。Picnik (http://www.picnik.com/) 是另一个选择。这两个程序都更适合编辑图片，而不是从头开始创建图片，而且 Picasa 还面向组织你的数码照片集。因此，这类程序不一定能帮助你为网站设计横幅或按钮图片。但是，这些程序可以帮助你处理一些补充图片，而且功能足够强大，值得一试。

## 关于图形你需要知道的最少内容

在互联网上发布图形和多媒体时，总有两种力量相互对立。用户的眼睛和耳朵希望你的所有内容尽可能详细准确，并且希望这些信息立即显示。精细多彩的图形意味着大文件大小，即使在快速连接下也会增加传输时间。如何在最大限度提高演示质量的同时最大限度减小文件大小？做出这些选择时，你需要了解颜色和分辨率如何协同工作以创造主观的质量感。

## 使用其他网站的素材

节省网页图形和媒体文件创建时间的最佳方法之一，当然是完全避免创建它们。从任何网页抓取图形就像右键单击它（或在 Macintosh 鼠标上单击并按住按钮），然后选择“另存为图像”或“另存为图片”（取决于你的浏览器）一样简单。从页面提取背景图片也同样容易：右键单击它，然后选择“另存为背景”。

但是，你绝不应该在未获得所有者明确许可的情况下使用图片，无论是通过询问他们还是通过查找 Creative Commons 许可证。未经明确许可而获取图片属于版权侵权（而且也很不雅）。要了解有关版权的更多信息，请访问 http://www.copyright.gov/fls/fl102.html 和 http://www.copyright.gov/fls/fl122.html。IntellectualProperty/circulars/index.html。

你还可以考虑使用免版税剪贴画，这不需要获得版权许可。网上一个很好的剪贴画来源是 Microsoft 的 Office Online 剪贴画和媒体网站，位于 http://office.microsoft.com/clipart/。Barry's Clipart Server 是另一个流行的剪贴画目的地，位于 http://www.barrysclipart.com/。

> **注意**
> 图像分辨率有几种类型，包括像素、空间、光谱、时域和辐射分辨率。你可能要花几个小时来了解每种类型；如果你正在上图形设计课程，可能就会这么做。但是，目前你只需要记住，大图像下载时间更长，并且在显示中占用大量空间。显示大小和存储或传输大小是在设计网站时应考虑的因素。

图像的分辨率是构成图像的单独点（或像素）的数量。大型高分辨率图像通常比小型低分辨率图像花费更长的传输和显示时间。分辨率通常以图像的宽度乘以高度来指定，单位为像素：例如，300x200 的图像宽 300 像素，高 200 像素。

你可能会惊讶地发现，分辨率并不是决定图像文件存储大小（以及传输时间）的最重要因素。这是因为网页上使用的图像始终以压缩形式存储和传输。图像压缩是图像经过的数学操作，用于消除重复模式。图像压缩的数学原理很复杂，但基本思想是，当图像存储在磁盘上时，可以消除重复模式或大面积相同颜色。这使得图像文件小得多，并允许它在互联网上更快地传输。然后，Web 浏览器在显示图像时恢复其原始外观。

在接下来的章节中，你将学习如何创建视觉冲击力强但文件大小小的图形。你用来实现这一目标的技术取决于每个图像的内容和用途。网页图形的用途与网页一样多，但四种图形是最常见的：

- 人物、产品或地点的照片
- 图形横幅和徽标
- 按钮或图标，用于指示操作并提供链接
- 容器元素的背景纹理

> **提示**
> 如果你没有扫描仪或数码相机，几乎所有胶片冲洗店都提供一项服务，以适度的费用将 35 毫米胶片上的照片转移到 CD-ROM 或 DVD-ROM 上。然后，你可以将文件从 CD-ROM 或 DVD-ROM 复制到硬盘，并使用图形程序打开和修改图像文件。

## 准备摄影图像

要将照片放在网页上，你需要将打印照片转换为数字图像，或使用数码相机以数字方式创建照片。你可能需要使用随扫描仪或相机提供的定制软件将图片保存到硬盘，也可以直接将相机的文件拖放到硬盘。如果你使用扫描仪创建打印照片的数字版本，可以直接从你选择的图形程序控制几乎任何扫描仪——有关详细信息，请参阅软件文档。

