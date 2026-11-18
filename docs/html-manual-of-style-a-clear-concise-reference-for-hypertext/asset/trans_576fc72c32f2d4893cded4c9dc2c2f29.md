

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_40_0.png)

## 图 2.2：带有标题和段落的网页

在此示例中，另一条 CSS 规则已添加到文档 head 中的 style 元素，并且文档 body 中的元素也添加了一些额外的标记。添加到段落元素的 class 属性（class="intro-text"）是可用于将 HTML 元素与一组 CSS 规则关联的三个属性之一。CSS 规则可以出现的位置之一是在文档 head 中的 style 元素。在示例 2.2 中，第二条样式规则指出，任何带有值为 "intro-text" 的 class 属性的元素都应使用 12 点无衬线字体呈现。默认情况下，这通常是 Arial 或 Helvetica 字体，但页面的读者可以将浏览器的首选项设置为其他字体。

段落元素内包含另外两个 HTML 元素。第一个看起来有点奇怪，因为它似乎是一个元素的开始标签，但没有配对的结束标签。事实正是如此。换行元素 <br/> 将换行插入文本中，这类似于在 Microsoft Word 中按 Shift-Enter。换行元素是自闭合 HTML 元素的一个示例。因为换行（与标题或段落不同）不能包含任何内容，因此没有必要配备相应的结束标签来创建容器。图像标签是另一个重要的自闭合 HTML 元素。

在段落元素的第二行中，单词 "我承诺" 通过包围在强调元素 <em></em> 中来强调。默认行为是将封闭的文本以斜体呈现。与标题和段落元素不同，强调元素是一个内联元素。它不会改变文本的流向。标题和段落是块元素，并具有内联元素不具备的框属性，例如高度、宽度、外边距和内边距。

HTML5 规范的结构使得任何网页的 HTML 元素都可以描述在一个层次树图中，以 html 元素为根，head 和 body 元素为主干，其余部分作为分支延伸到内容的叶节点。浏览器——或者任何解析网页的软件——都会在内存中构建此树结构。这种内存中的表示称为文档对象模型（DOM）。

## 页面结构与 DOM

在 HTML5 中，DOM 是解释 HTML 文档及其作为网页呈现的核心。DOM 提供了 HTML 文档结构的地图，并描述了其各个部分如何协同工作。DOM 还提供用于向各种页面元素分配 CSS 样式的接口，以及可调用的方法，以使用 JavaScript 或其他脚本语言动态操作这些元素。

DOM 的语言与 HTML 的语言不同。这就像两个有着不同家庭背景的人的婚姻。HTML 源自标记语言家族，而 DOM 的家族背景是面向对象编程。在 HTML 中，网页由元素组成，元素可以具有属性。在使用 DOM 时，每个 HTML 元素和属性都成为 DOM 对象，HTML 属性值成为这些对象的属性。

您喜爱的浏览器内置了 DOM——可能不止一个。大多数浏览器使用 W3C 的 DOM，但 HTML 仍在不断发展。存在“边缘”情况，浏览器对给定 HTML 片段的解释有所不同。这就像英语等自然语言，其中单词 "knickers" 在英国和美国的含义不同。幸运的是，浏览器被允许优雅地忽略无法理解的任何标记，而不会因遇到此类标记而尴尬。人类并非如此幸运。我们有义务编写对所有 Web 用户代理（浏览器、机器人和创作工具）都有意义的代码。

在网页上，每个 HTML 元素都对应一个 DOM 对象，元素的 HTML 属性是其 DOM 对象的属性。如果一个 HTML 元素包含在另一个 HTML 元素内部，则嵌套的内部对象被视为外部包含对象的属性。它被称为包含对象的子对象，而包含对象被称为父对象。任何 HTML 元素内部的文本内容也被视为其父 DOM 对象的属性。每个对象只有一个且仅有一个父对象，除了对应最外层 HTML 元素的 window 对象。

window 对象是浏览器中当前活动的窗口或选项卡。加载到窗口中的网页对应一个 document 对象。由 HTML 标记定义的网页的所有各种元素都是对象，可以由脚本访问并由 CSS 设置样式。

## 示例 2.3：带有 CSS 规则和 HTML 属性的 HTML 页面

```
<!DOCTYPE html>
<html>
<head>
<title>Example 2.3</title>
<style>
h1 {
text-align: center;
color: darkblue;
}
.intro-text { font: 12pt sans-serif; }
</style>
</head>
<body>
<h1>Hello World Wide Web</h1>
<p class="intro-text">
Welcome to this webpage,<br/>
It's <em>so</em> nice to see you.
</p>
<hr/><!-- horizontal rule -->
</body>
<!-- function to make the text red when clicked -->
<script type="text/javascript">
document.body.onclick = function () {
document.body.style.color = 'red';
}
</script>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_43_0.png)

## 图 2.3：响应鼠标单击的网页

首先，请注意，文档 head 部分的 CSS 样式容器中为 h1 元素添加了另一条规则：

```
color: darkblue;
```

此 CSS 规则将页面的任何一级标题呈现为深蓝色。此外，使用自闭合元素 <hr/> 在段落下方添加了一条水平线。您不可能错过它。它位于注释 <!-- horizontal rule --> 旁边。注释是任何网页的重要组成部分，应经常使用，以帮助其他人理解代码的预期功能。浏览器会忽略注释，注释不会以任何方式影响页面的显示。机器人可以自由忽略注释，或自行对其进行解释。

在示例 2.3 的末尾，在闭合 body 标签之后添加了一个脚本容器，后面跟着一个描述 JavaScript 预期功能的注释：

```
<script type="text/javascript">
document.body.onclick = function () {
    document.body.style.color = 'red';
}
</script>
```

该脚本由一条语句组成，用于向文档 body 元素添加行为。当读者单击文档时，文本会变为红色。在您喜爱的浏览器中尝试一下，您会注意到一些可能出乎意料的行为：

- 首先，必须在标记文档 body 结束的水平线上方或上方单击鼠标。在水平线下方单击不会产生任何效果。这只是浏览器放置的额外空间，因为文档比浏览器窗口短。
- 窗口的宽度无关紧要。文档将始终占据窗口的全宽。单击规则上方的任何位置都有效，除了页面的最边缘。这是因为文档窗口与 body 内容之间有空间。此空间称为内边距。
- 当您在 body 中单击时，标题文本不会改变颜色。这是由于 CSS 的层叠特性。子对象从其父对象继承属性，但可以覆盖和添加属性。因此，尽管一级标题位于文档 body 内部，但标题文本不会变为红色，因为更具体的 CSS 规则优先级更高。
- 段落文本变为红色后，用户无法返回，除非重新加载页面。这并非更改是永久性的。只是因为没有定义允许用户返回初始状态的行为。

JavaScript 代码在任何意义上都不“居住”在文档 body 之后的空间中。脚本元素可以出现在 HTML 文档的任何位置。在示例 2.3 中，脚本代码必须放在 body 元素之后，因为浏览器在源代码中遇到脚本时就会执行它们。在对象完全定义之前引用对象是错误的。还有其他方法可以实现这一点，包括使用特殊的 HTML 事件处理属性在 HTML 代码中调用 JavaScript 函数。此外，外部 JavaScript 库（例如 jQuery）提供了一种在文档“就绪”时执行函数的方法——即，当所有 DOM 对象都完全定义时。这允许将代码与 HTML 源代码分开放置。不深入探讨 jQuery 语法的细节，用于定义示例 2.3 的 body 行为的等效 jQuery 代码如下：

```
<script type="text/javascript">
jQuery(document).ready(function () {
    jQuery("body").click(function () {
        jQuery("body").css('color', 'red');
    });
});
</script>
```

