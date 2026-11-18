

受影响！示例 3.7 使用了示例 3.5 中的自描述元素技巧来说明这一点。

### 示例 3.7：使用关键字字体属性值

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.7</title>
<style type="text/css">
body { padding: 24px; }
p:before { content: attr(style); }
</style>
</head>
<body>
<p style="font: bold x-small sans-serif;"><br/>
<span style="font: caption;"><br/>
<span style="font: small-caption;"><br/>
<span style="font: icon;"><br/>
<span style="font: menu;"><br/>
<span style="font: message-box;"></span>
</p>
<p style="font: bold x-large sans-serif;"><br/>
<span style="font: caption;"><br/>
<span style="font: small-caption;"><br/>
<span style="font: icon;"><br/>
<span style="font: menu;"><br/>
<span style="font: message-box;"></span>
</p>
</body>
</html>
```

图 3.7 显示了示例 3.7 中的关键字字体属性在浏览器中的显示效果。请注意，第二段的行高有所扩大，但显示的字体大小与第一段相同。

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_148_0.png)

图 3.7：关键字字体属性及其与字体大小和行高的关系

## 颜色

与排版同样重要，颜色能够添加信息，并为页面的基调和氛围设定预期。color 属性接受颜色值或 inherit 关键字，用于设置元素的前景色。这包括任何文本的颜色、任何列表项目符号的颜色，以及元素可能具有的任何边框的颜色，前提是这些颜色未由 border 或 border-color 属性以其他方式设置。

颜色值可以采用五种格式之一指定：颜色名称、RGB 值、RGB 百分比以及短十六进制值和长十六进制值。颜色名称最为简单，涵盖了基础蜡笔盒中的大多数颜色：

| 红色 | 橙色 | 黄色 | 绿色 |
| --- | --- | --- | --- |
| 蓝色 | 蓝绿色 | 青色 | 品红 |
| 酸橙绿 | 栗色 | 军蓝 | 橄榄色 |
| 紫色 | 黑色 | 灰色 | 银色 |
| 白色 | | | |

这 17 种颜色源自 CSS2.1 规范。CSS3 规范将名称数量扩展到 140 种颜色，与 X11 窗口标准中的颜色名称集合一致，包括棕色、粉色、浅褐色、青色、品红、金色，以及广受欢迎的黄绿色。例如：

```
p.crazy { color: chartreuse; }
```

通常，建议作者使用这 17 个名称中的颜色，以确保其颜色在最广泛的设备上都能正确显示。颜色值可以通过为红色、绿色和蓝色（RGB）分量颜色提供一组三值来精确定义。每个分量颜色由 0 到 255 之间的数字，或 0% 到 100% 之间的百分比表示，指示该颜色的贡献程度——从无到显示器的最大亮度。如果所有分量颜色的值相同，则生成的颜色将位于灰度上。以下是几个示例：

```
.nav li a { color: rgb(0,0,51); } /* very dark blue */
address { color: rgb(255,255,255); } /* white */
```

颜色也可以使用十六进制（基数 16）表示法指定。长格式十六进制表示法是井号（#）后跟六个十六进制数字。十六进制数字是 0 到 9 之间的数字，或 a 到 f 之间的字母，分别代表 10 到 15。数字分为成对分组。前两个数字代表红色分量，中间两个数字代表绿色分量，最后两个数字代表蓝色分量。表 3.2 显示了 17 种 CSS2.1 颜色及其对应的十进制、百分比和十六进制值。

### 表 3.2：CSS2.1 颜色

| 颜色名称 | RGB 十进制 | RGB 百分比 | 十六进制 |
| :--- | :--- | :--- | :--- |
| 黑色 | rgb(0,0,0) | rgb(0%,0%,0%) | #000000 |
| 白色 | rgb(255,255,255) | rgb(100%,100%,100%) | #ffffff |
| 红色 | rgb(255,0,0) | rgb(100%,0%,0%) | #ff0000 |
| 黄色 | rgb(255,255,0) | rgb(100%,100%,0%) | #ffff00 |
| 绿色 | rgb(0,128,0) | rgb(0%,50%,0%) | #008000 |
| 青色 | rgb(0,255,255) | rgb(0%,100%,100%) | #00ffff |

### 表 3.2：CSS2.1 颜色（续）

| 颜色名称 | RGB 十进制 | RGB 百分比 | 十六进制 |
| :--- | :--- | :--- | :--- |
| 蓝色 | rgb(0,0,255) | rgb(0%,0%,100%) | #0000ff |
| 品红 | rgb(255,0,255) | rgb(100%,0%,100%) | #ff00ff |
| 灰色 | rgb(128,128,128) | rgb(50%,50%,50%) | #808080 |
| 银色 | rgb(192,192,192) | rgb(75%,75%,75%) | #c0c0c0 |
| 橙色 | rgb(255,170,0) | rgb(100%,67%,0%) | #ffaa00 |
| 橄榄色 | rgb(128,128,0) | rgb(50%,50%,0%) | #808000 |
| 酸橙绿 | rgb(0,255,0) | rgb(0%,100%,0%) | #00ff00 |
| 蓝绿色 | rgb(0,128,128) | rgb(0%,50%,50%) | #008080 |
| 紫色 | rgb(128,0,128) | rgb(50%,0%,50%) | #800080 |
| 军蓝 | rgb(0,0,128) | rgb(0%,0%,50%) | #000080 |
| 栗色 | rgb(128,0,0) | rgb(50%,0%,0%) | #800000 |

多年前，计算机显示器只能显示 256 种颜色（包括黑色和白色）。在这 256 种颜色中，只有 216 种能在 Windows 和 Macintosh 计算机上可靠地显示相同的效果。这组颜色被称为“Web 安全”颜色集。这些 Web 安全颜色均匀分布在整个颜色集中，当所有分量都是 20% 的偶数倍时就会出现，这等同于十进制的 51 的倍数。转换为十六进制后，当所有分量都具有以下值之一时，就会出现 Web 安全颜色：00、33、66、99、cc 或 ff。例如 #3366ff。

如今，包括移动设备在内的大多数设备都可以显示数千或数百万种颜色。坚持使用 Web 安全颜色不再像以前那么重要。尽管如此，许多网页设计师仍然使用 Web 安全颜色，因为它们更容易记住，并有助于保持页面之间的颜色一致性。

CSS 还接受一种简写十六进制表示法，由井号后跟三个十六进制数字组成。其理念是每个数字都会被重复，例如 #f00 等于 #ff0000（红色），或者 #666 等于 #666666（深灰色）。

## 背景属性

如果没有指定背景颜色的方法，控制文本的前景色就没什么意义。background-color 属性正好做到了这一点，它使用与前景色属性相同的颜色值表示法。例如：

```
body { background-color: #eee; } /* very light gray */
ul.hilite { background-color: yellow; }
div.tip { background-color: rgb(204,204,255); } /* light blue */
```

背景色填充元素占据的整个区域，包括内边距，并延伸到边框的外边缘。示例 3.8 的 HTML 代码包含一个带有粗点状边框的区块。结果如图 3.8 所示。

### 示例 3.8：背景颜色的 HTML 和 CSS

```
<!DOCTYPE html>
<html>
<head>
<title>Example 3.8</title>
<style type="text/css">
body { background-color: #aaa; } /* Light gray page */
div { color: white; } /* white text and border */
div {
width: 100px;
height: 160px;
margin: 36px;
font-size: 4em;
border: 10px dotted; /* not a solid border */
background-color: #333; /* dark gray background */
}
</style>
</head>
<body>
<div align="center">l&cent;</div>
</body>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_152_0.png)

图 3.8：背景颜色和元素边框

background-color 属性还可以将 transparent 和 inherit 作为关键字值。inherit 表示使用与元素父元素相同的背景色，而 transparent 表示取消元素的任何背景色，让父元素的背景显示出来。

除了颜色之外，元素的背景还可以使用 background-image 属性和 URL 值填充图像。CSS 提供了三个额外的背景属性来管理背景图像的位置。以下是一个展示所有背景属性的示例：

```
div.cute {
background-color: pink;
background-image: url(images/cute.png);
background-repeat: no-repeat;
background-attachment: fixed;
background-position: top center;
}
```

请注意，CSS 中的 URL 不带引号，并且在样式表文件中，URL 相对于样式表的位置，而不是 HTML 文件的位置。除了 URL 之外，background-image 属性还可以使用关键字值 none 来移除之前设置的任何背景图像。

背景图像优先于背景色。如果背景图像完全填充元素，除非图像本身具有透明区域，否则背景色将不会显示。background-repeat 属性控制当图像小于元素时如何填充元素

