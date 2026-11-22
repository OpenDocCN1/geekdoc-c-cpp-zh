

## 摘要

到现在为止，你应该已经配置好一台合适的开发工作站电脑，并且知道如何将插件包含在你的网页中。不过，在详细解释插件之前，重要的是要确保你理解 JavaScript 用于操作网页中元素的 DOM（文档对象模型）。接下来我们将看看这一点，以及 CSS（层叠样式表）的使用。

## 第 2 章
## JavaScript、CSS 和 DOM

JavaScript 伟大之处在于，它本可以被纯粹设计为一种独立的脚本语言，并且仍然非常有用。但开发者们做了一件有助于塑造 Web 未来的事情，那就是将其与 HTML 文档对象模型（DOM）相关联，DOM 是一种以结构化方式定义 HTML 文档的方法，随后可以被 JavaScript 和 Microsoft 的 VBScript 等语言访问（虽然本书不涉及后者）。

每当你在网页上看到某些动态效果时，例如将鼠标悬停在链接上时图片弹出，点击图片时图形图像缩放，或者菜单根据你的选择而改变，这通常是使用 JavaScript 实现的，JavaScript 提供了除 Flash 或 Java 应用程序之外其他地方无法提供的功能——后者的范围仅限于其嵌入的区域。

说到语言，你可能会原谅自己认为 JavaScript 与 Java 编程语言有关联，但实际上它与 Java 几乎没有关系。JavaScript 纯粹是作为一种营销手段而被命名，以搭乘 Java 语言的流行顺风车。因此，有些人将 JavaScript 称为 ECMAScript，但由于这个名称不易朗朗上口，我怀疑它会取代 JavaScript 成为该语言最流行的名称。

总而言之，一旦你拥有了 DOM 和一种访问它的语言，你就可以对网页做几乎任何事情，例如轻松添加新段落；更改焦点并选择文本；替换图片；播放音效、音乐和视频；以及更多。

当你将层叠样式表（CSS）添加到混合物中时，你可以对页面应用样式更改，完全改变其外观，而无需更改 HTML。实际上，CSS 与 JavaScript 有一些共同之处，即某些样式设置可以对页面元素应用动态效果，例如当鼠标经过时更改其颜色和其他属性（你将在某些插件中看到其实现）。

因此，本书中的插件同时使用 CSS 和 JavaScript，以最简单、最便捷的方式实现所需功能。但是，为了理解许多插件的工作原理，首先掌握 DOM 和 CSS 的基础知识非常重要。

**提示** 你可能已经精通 JavaScript 编程以及使用 CSS 和 DOM。如果是这样，你可能希望快速浏览本章，以便快速复习相关主题。但如果你对 JavaScript 还比较陌生，我建议你熟悉本章的内容，因为本书中的插件是基于讨论的原则构建的。

### 文档对象模型（DOM）

文档对象模型（DOM）将 HTML 文档的不同部分分离为离散对象的层次结构，每个对象都有自己的属性和方法。方法是可以对对象执行某些操作的函数，而属性是对象的特性，例如文本对象所持有的值，或图像的宽度和高度，等等。

最外层的对象是 window 对象，即当前的浏览器窗口、标签页或弹出窗口。其下是 document 对象，可以有多个（例如页面中加载到不同框架中的多个文档）。在文档内部还有其他对象，例如页面的 head 和 body。

在 head 内部可以有其他对象，例如 title 和 meta 对象，而 body 对象可以包含许多其他对象，包括标题、锚点、表单等 HTML 标签。

图 2-1 显示了一个示例文档的 DOM，head 部分包含标题“Hello”和一个 meta 标签，body 部分包含三个 HTML 元素（一个链接、一个表单和一个图像）。

当然，即使是最简单的网页也比图中概述的结构更复杂，但它足以展示 DOM 的工作原理；从 DOM 的最外层开始是 window，其内部有一个单一文档（尽管允许更多），而在文档内部是各种元素或对象，它们相互连接。

图中唯一是属性的项目是字符串“Hello”，它是 title 对象的属性。所有其他项目都是对象或对象参数名称。如果图表继续向下延伸，meta name 的属性可能会发现是“robots”，而 a href 的 URL 属性可能是“google.com”，等等。

将其表示为 HTML 代码，head 部分的结构如下：

```
<head>
<meta name="robots" content="index, follow" />
<title>Hello</title>
</head>
```

在这种情况下，这个 meta 标签允许搜索引擎和其他网络爬虫（或机器人）索引页面并跟踪其中找到的任何链接。

HTML 的 body 部分如下：

```
<body>
<a href="http://google.com">Visit Google</a>
<form id="login" method="post" action="program.php">
<input id="name" type="text" name="username" value="fred" />
<input type="submit" />
</form>
<img src="/photos/vacations/cancun/photo1.jpg" />
</body>
```

![](img/faacab81da20861e0f8059a56e67dfa4_44_0.png)

请记住，这两个 HTML 部分属于同一文档，你将它们都放在一个 <html> 标签内，如下所示：

```
<html>
<head>
<meta name="robots" content="index, follow" />
<title>Hello</title>
</head>
<body>
<a href="http://google.com">Visit Google</a>
<form id="login" method="post" action="program.php">
<input id="name" type="text" name="username" value="fred" />
<input type="submit" />
</form>
<img src="photos/vacations/cancun/photo11.jpg" />
</body>
</html>
```

当然，网页可能看起来与此截然不同，但应遵循相同的形式。尽管现代浏览器非常宽容，允许你省略许多内容，例如开始标签和结束标签，但我不建议你这样做，因为有一天你可能希望将页面转换为 XHTML，后者要严格得多。始终关闭每个标签并确保按正确顺序关闭是个好主意。例如，你不应该通过先发出 </html> 然后发出 </body> 来关闭文档，因为这会破坏标签的正确嵌套。

出于同样的原因，你还应该养成关闭任何没有结束版本的标签的习惯，例如 <img src="" />，它没有匹配的标签，因此需要在最终 > 之前立即加上 / 字符才能正确关闭。同样，<br> 变为 <br />，等等。

你还应该记住，标签内的参数必须使用单引号或双引号才能与 XHTML 兼容，尽管几乎所有浏览器都允许你省略它们。

> **注意** 在 Web 的早期，当大多数用户使用非常慢的拨号调制解调器时，网页中常常省略引号和各种标签等各种内容。如今，大多数用户都有相当不错的带宽速度，不再有任何理由这样做。

## 从 JavaScript 访问 DOM

你可能会好奇，我为什么给表单设置 ID 为 "login"，给第一个 input 标签设置 ID 为 "name"（值为 "fred"）。原因是展示 JavaScript 如何使用句点字符轻松处理所有这些 DOM 嵌套。例如，可以像这样读取一些标准属性，如文档标题：

```
title = document.title
```

