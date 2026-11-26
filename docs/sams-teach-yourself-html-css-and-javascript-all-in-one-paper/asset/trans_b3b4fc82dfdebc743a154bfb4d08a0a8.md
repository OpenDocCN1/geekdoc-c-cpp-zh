

## 清单 12.2 续

```html
ullamcorper congue ipsum, eget vulputate sem scelerisque in.
Donec ornare vestibulum congue. Etiam sapien nulla, rutrum
mattis mattis ut, pellentesque eget augue. Proin nisl mauris,
suscipit quis elementum ac, vestibulum quis lacus. Ut eget
justo vitae urna varius sodales. </p>
</div>
<div id="left_side">
<ul>
<li><a href="#Mission">Mission</a></li>
<li><a href="#History">History</a></li>
<li><a href="#Executive Team">Executive Team</a></li>
<li><a href="#Contact Us">Contact Us</a></li>
</ul>
</div>
<div id="right_side"><strong>SPECIAL WIDGET DEAL!</strong><br/>
Buy three widgets and get a fourth for free.<br/><br/>
Act now!
</div>
<div id="footer"> Copyright information usually goes here.</div>
</body>
</html>
```

## 清单 12.3 固定/流体混合布局的完整样式表

```css
body {
margin:0;
padding:0;
min-width: 525px;
}
#header {
float: left;
width:100%;
background-color: #ffffff;
}
#footer {
float: left;
width:100%;
background-color: #7152f4;
font-size: 8pt;
font-weight: bold;
text-align: center;
position: relative;
}
#wrapper {
float: left;
padding-left: 200px;
padding-right: 125px;
overflow: hidden;
}
```

## 清单 12.3 续

```css
#left_side {
    position: relative;
    float: left;
    width: 200px;
    background-color: #52F471;
    right: 200px;
    margin-left: -100%;
    padding-bottom: 2000px;
    margin-bottom: -2000px;
    }
#right_side {
    position: relative;
    float: left;
    width: 125px;
    background-color: #F452D5;
    margin-right: -125px;
    padding-bottom: 2000px;
    margin-bottom: -2000px;
    }
#content_area {
    position: relative;
    float: left;
    background-color: #FFFFFF;
    width: 100%;
    padding-bottom: 2000px;
    margin-bottom: -2000px;
    }
#left_side ul {
    list-style: none;
    margin: 12px 0px 0px 12px;
    padding: 0px;
    }
#left_side li a:link, #nav li a:visited {
    font-size: 12pt;
    font-weight: bold;
    padding: 3px 0px 3px;
    color: #000000;
    text-decoration: none;
    display: block;
    }
#left_side li a:hover, #nav li a:active {
    font-size: 12pt;
    font-weight: bold;
    padding: 3px 0px 3px;
    color: #FFFFFF;
    text-decoration: none;
    display: block;
    }
```

## 摘要

在本章中，你看到了三种主要布局类型的实际示例：固定布局、流体布局以及固定/流体混合布局。在本章的第三部分中，你看到了一个扩展示例，它逐步引导你完成创建固定/流体混合布局的过程，其中 HTML 和 CSS 均能正确验证。请记住，创建布局最重要的部分是弄清楚你在设计中可能需要考虑的内容部分。

## 问答

Q. 我听说过一种叫做弹性布局的东西。它与流体布局有何不同？

A. 弹性布局是指当用户调整文本大小时，其内容区域会随之调整大小的布局。弹性布局使用 em，em 与文本和字体大小天然成比例。1 em 是一个排版度量单位，等于当前字体的磅值。在弹性布局中使用 em 时，如果用户按住 Ctrl 并使用鼠标滚轮强制增大或减小文本大小，包含文本的区域会按比例增大或减小。弹性布局非常难以实现，由于完善它们需要投入大量时间，因此更多见于作品集而非实际应用。

Q. 你花了大量时间讨论流体布局或混合布局。它们比纯固定布局更好吗？

A. “更好”是一个主观术语；在本书中，关注点在于符合标准的代码。大多数设计师会告诉你，流体布局创建（和完善）起来花费更长时间，但可用性的提升是值得的。什么时候时间可能不值得呢？如果你的客户没有意见，并且他们按固定费率而非按小时付费，那么可能不值得。在这种情况下，你只是在展示自己的技能——不过，这对你来说可能是值得的。

## 研习班

研习班包含测验问题和活动，帮助你巩固对所学内容的理解。在查看后面的“答案”部分之前，请尝试回答所有问题。

## 测验

- 1. 一般来说，使用哪种布局最好：固定布局、流体布局还是混合布局？
- 2. 你可以将固定布局放置在页面的任何位置吗？
- 3. min-width 有什么作用？

## 答案

- 1. 这是一个陷阱问题；不存在“最佳”布局。这取决于你的内容和受众的需求。
- 2. 可以。虽然大多数固定布局是靠左对齐或居中的，但你可以在 XY 轴上指定一个固定位置，在其中放置一个包含所有其他布局 <div> 的 <div>。
- 3. min-width 属性设置元素的最小宽度，不包括内边距、边框或外边距。

## 练习

- 图 12.13 展示了完成的固定/流体混合布局，但请注意还有几个可以改进的地方。右侧列的文本周围没有空间，正文文本与两侧列之间没有外边距，页脚条有点简陋，等等。花些时间来修正这些设计元素。

- 在第一个练习中适当添加外边距或内边距后，根据你在第 11 章“使用 CSS 让列表、文本和导航更出色”中所学的内容，为该页面添加一个水平导航条和更精美的垂直导航，使其更加美观。

本页故意留空

## 第 13 章
了解动态网站

术语 *dynamic* 指的是某种活跃的事物，或是能激励他人变得活跃的事物。

在谈论网站时，动态网站是指在其功能和设计中融入交互性，并且还能激励用户采取行动（例如阅读更多内容、购买产品等）的网站。在本章中，你将了解一些可使网站变得动态的不同类型的交互性，包括服务器端和客户端脚本的相关信息（以及后者的一些实际示例，这将引导你学习本书其余所有专门针对 JavaScript 编程的章节）。

你在第 4 章“理解 JavaScript”中简要了解过客户端脚本，并在第 11 章“使用 CSS 让列表、文本和导航更出色”中使用过一些客户端脚本，当时你使用事件属性和 JavaScript 来更改特定元素的样式——这被称为操作 *文档对象模型 (DOM)*。在本章中，你将再做一些此类操作，然后在接下来的章节中全力投入学习这门语言。

### 了解不同类型的脚本

在 Web 开发中，有两种不同类型的脚本：服务器端和客户端。服务器端脚本超出了本书的范围，但也没超出太多。事实上，*Sams Teach Yourself PHP、MySQL 和 Apache 全能教程* 是本书的自然延伸——以本书作者（即我）不太谦虚的观点来看。

### 本章你将学到：

- 如何概念化不同类型的动态内容
- 关于其他动态脚本语言的基本信息
- 在 HTML 中包含 JavaScript 的复习
- 如何使用 JavaScript 显示随机文本
- 如何使用 JavaScript 和用户事件更改图像

### 注意

尽管名字如此，JavaScript 并不是名为 Java 的面向对象编程语言的派生物或任何其他近亲。Java 由 Sun Microsystems 于 1995 年发布，与服务器端脚本语言 JSP 关系非常密切。JavaScript 由 Netscape Communications 创建，同样是在 1995 年，其命名是为了表明与 Java 在外观上相似，但并无直接关联。

服务器端脚本是指在 Web 服务器上运行，然后将结果发送到你 Web 浏览器的脚本。如果你曾在网站上提交过表单（包括使用搜索引擎），那么你就体验过服务器端脚本的结果。流行的服务器端脚本语言包括以下几种（要了解更多信息，请访问此处列出的网站）：

- PHP（PHP: Hypertext Preprocessor）—http://www.php.net/
- JSP（Java Server Pages）—http://java.sun.com/products/jsp/
- ASP（Active Server Pages）—http://www.asp.net/
- Perl—http://www.perl.org/
- Python—http://www.python.org/
- Ruby—http://www.ruby-lang.org/

另一方面，客户端脚本是指在你的 Web 浏览器中运行的脚本；脚本运行无需与 Web 服务器交互。相比之下，最流行的客户端脚本语言是 JavaScript。多年来的研究表明，超过 93% 的所有 Web 浏览器都启用了 JavaScript。

另一种客户端脚本语言是 Microsoft 的 VBScript（Visual Basic Scripting Edition）。该语言仅适用于 Microsoft Internet Explorer 浏览器，因此，除非你确定用户将使用该浏览器访问你的网站（例如在封闭的企业环境中），否则不应使用它。

## 在 HTML 中包含 JavaScript

本章的大部分内容是对第 4 章的复习；我认为在 HTML 和 CSS 章节之后，在开始繁重的客户端应用程序编程之前，回顾一些 JavaScript 基础知识是个好主意。

如果你记得，JavaScript 代码可以存在于文件中的两个位置之一：

- 带有 .js 扩展名的独立文件中
- 直接在你的 HTML 文件中

外部文件常用于脚本库（你可以在许多页面中重复使用的代码），而直接出现在 HTML 文件中的代码则倾向于实现特定于单个页面的功能。无论你的 JavaScript 位于何处，你的浏览器都会通过使用 `<script></script>` 标签对来了解其存在。

