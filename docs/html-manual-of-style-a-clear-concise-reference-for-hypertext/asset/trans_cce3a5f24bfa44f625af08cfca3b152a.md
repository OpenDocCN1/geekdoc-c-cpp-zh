

### 示例 3.2：first-child 伪类（续）

```html
<li><a href="home.html">Home</a></li>
<li><a href="about.html">About</a></li>
<li><a href="contact.html">Contact Us</a></li>
</ul>
</body>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_136_0.png)

### 图 3.2：使用 first-child 伪类设置样式的水平菜单

CSS3 通过增加额外的结构类，大大扩展了伪类列表，这些类（如 :first-child）允许根据元素在 DOM 中与其他元素的关系来选择任何元素。这些包括以下内容：

| 选择器 | 描述 |
| :--- | :--- |
| :root | 文档的根元素 |
| :nth-child(n) | 其父元素的第 n 个子元素 |
| :nth-last-child(n) | 其父元素的第 n 个子元素，从最后一个开始计数 |
| :nth-of-type(n) | 其类型的第 n 个同级元素 |
| :nth-last-of-type(n) | 其类型的第 n 个同级元素，从最后一个开始计数 |
| :first-child | 其父元素的第一个子元素 |
| :last-child | 其父元素的最后一个子元素 |
| :first-of-type | 其类型的第一个同级元素 |
| :last-of-type | 其类型的最后一个同级元素 |
| :only-child | 其父元素的唯一子元素 |
| :only-of-type | 其类型的唯一同级元素 |
| :empty | 没有子元素或文本的元素 |

伪元素与伪类类似，但选择元素内容的一部分而不是整个元素。first-line 和 first-letter 伪元素是最常用的。示例 3.3 展示了如何将 first-letter 伪元素应用于 first-child 伪类来创建“首字下沉”效果。每个分区中第一个段落的第一个字符将放大到正常大小的 300%。图 3.3 展示了浏览器显示此代码的方式。

### 示例 3.3：使用 first-letter 伪元素创建“首字下沉”效果

```html
<!DOCTYPE html>
<html>
<head>
<title>Example 3.3</title>
<style type="text/css">
body { padding: 0 36px; font-family: cursive; }
h3 { text-align: center; }
div p:first-child:first-letter { font-size: 300%; color: #999; }
</style>
</head>
<body>
<h3>The Raven</h3>
<div>
<p>Once upon a midnight dreary, while I pondered, weak and weary,
Over many quaint and curious volume of forgotten lore&mdash;</p>
<p>While I nodded, nearly napping, suddenly there came a tapping,
As of some one gently rapping, rapping at my chamber door.</p>
</div>
</body>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_138_0.png)

### 图 3.3：设置初始“首字下沉”样式

before 和 after 伪元素分别选择元素前后的位置，允许作者在这些位置插入内容。以下是两个示例：

```css
p.joke:after { content: url(/icons/smiley.gif); }
a[href]:before { content: "[LINK] "; }
```

第一条 CSS 语句在任何 class 属性值为 joke 的段落后插入一个笑脸图标（如果提供的 URL 处存在图像文件）。第二条语句在任何带有 href 属性的锚元素前插入文本 [LINK]。应强调，使用 before 和 after 伪元素不是向页面插入有意义内容的可接受方式。该内容对忽略 CSS 的机器人或其他用户代理不可见。

现在您已了解如何在 CSS 中选择 HTML 元素，是时候查看 CSS 语句中可设置的各种元素属性了。排版——即字体系列、样式、粗细、大小和颜色的规范——是这些属性中最主要的一类。

## 排版

字体系列或字体类型决定了文档的基调。CSS 允许您设置特定字体和通用字体系列。尽管现在有将字体嵌入文档的机制，但总体而言，大多数网页依赖于用于显示页面的读者设备上安装的字体。网页作者可以编写一条 CSS 规则来调用特定字体，例如 Copperplate 或 Futura，但如果读者的设备上没有这些特定字体，浏览器将替换为不同的字体。

注意：驻留在 Web 服务器上并可供下载用于网页的字体文件称为 Web 字体。所有现代浏览器在某种程度上都支持使用 Web 字体，但文件格式没有公认的通用标准。

20 世纪 90 年代末，Microsoft 发布了一组用于 Web 的核心字体，并作为免费下载提供给 Windows 和 Macintosh 计算机用户。Microsoft 后来终止了免费下载政策，但继续将这些核心字体随其操作系统和 Office 产品一起提供。随着时间的推移，这一“安全 Web 字体”集合不断扩大，如今包括 Helvetica、Arial、Arial Black、Times New Roman、Courier、Courier New、Palatino、Garamond、Bookman Old Style、Avant Garde、Verdana、Georgia、Comic Sans MS、Trebuchet MS、Impact、Tahoma 等。

Helvetica 是一种通用的无衬线字体，应用范围广泛。它是最常用的字体之一。与 Times 和 Courier 一起，它是 PostScript 打印机上的原生字体。Arial 是 Helvetica 的更新版本，已针对屏幕和打印进行了优化。Times 是一种为报纸文本设计的衬线字体。Times New Roman 是 Times 的更新和优化版本，更适合屏幕阅读。Courier 及其更新版 Courier New 是等宽字体，提供打字机文本的感觉。Verdana 是一种小写字母较宽的无衬线字体，适合标题，但通常不适合正文。Tahoma 介于 Verdana 和 Arial 之间。Comic Sans MS 具有非正式的手写风格。Impact 和 Arial Black 是醒目的字体，非常适合标题和副标题。

以下字体属性可以在 CSS 语句中指定：font-family、font-style、font-size、font-weight 和 font-variant。以下是一些示例，其中我已突出显示属性和值：

```css
p { font-family: Arial, Helvetica, sans-serif; }
h3 { font-style: italic; }
ul { font-size: 1.2em; }
p.alert { font-weight: bold; }
h4 { font-variant: small-caps; }
```

font-family 属性接受逗号分隔的名称字符串。第一个名称是首选字体，其余名称是依次回退的备选字体，以防读者设备上未安装某种字体。建议作者将通用字体系列名称作为最后的回退选择。大多数浏览器都识别表 3.1 中列出的通用字体系列名称。

### 表 3.1：大多数浏览器识别的字体系列

| 系列名称 | 属性 | 示例 |
|---|---|---|
| sans-serif | 比例字体，无衬线 | Helvetica, Arial, Geneva, Verdana, Tahoma |
| serif | 比例字体，有衬线 | Times, Times New Roman, Georgia, Bookman Old Style |
| monospace | 固定宽度；代码或打字机样式 | Courier, Courier New, Monaco, Andale Mono |
| cursive | 曲线笔画；手写样式 | Comic Sans MS, Lucida Handwriting |
| fantasy | 任何不寻常的字体 | Papyrus, Klingon |

要测试浏览器对这些通用字体系列的样式设置，请将示例 3.4 中显示的代码复制到 HTML 文件的 body 中，或任何可以输入 HTML 代码以创建可显示页面的位置。图 3.4 显示了此代码在我的浏览器中的渲染效果。

### 示例 3.4：用于显示通用字体系列的 HTML 代码

```html
<p style="font-size: 14pt">
<span style="font-family:sans-serif">sans-serif &mdash;
abcdefghijklmnopqrstuvwxyz</span><br/>
<span style="font-family:serif">serif &mdash;
abcdefghijklmnopqrstuvwxyz</span><br/>
<span style="font-family:monospace">monospace &mdash;
abcdefghijklmnopqrstuvwxyz</span><br/>
<span style="font-family:cursive">cursive &mdash;
abcdefghijklmnopqrstuvwxyz</span><br/>
<span style="font-family:fantasy">fantasy &mdash;
abcdefghijklmnopqrstuvwxyz</span>
</p>
```

