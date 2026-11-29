

## 宿主对象

## 浏览器与 DOM

在上一章中，我们学习了 JavaScript 编程语言。虽然我们开发的程序是由 Web 浏览器运行的，但它们与浏览器本身或浏览器显示的文档之间的交互相对较少。在本章中，我们将重点关注文档对象模型（DOM），这是一个 API（应用程序编程接口），它定义了 JavaScript 程序如何访问和操作浏览器当前显示的 HTML 文档。（在第 7 章中，我们将了解 DOM 也可用于其他编程语言，例如 Java，用于输入和处理 XML 文档。）此外，我们还将了解 JavaScript 程序如何得知用户交互，例如鼠标移动或点击。

JavaScript 程序通过名为 document 的宿主对象访问 DOM。常用浏览器还提供许多其他宿主对象。与 document 不同，这些对象不受任何正式标准的约束。然而，存在一个事实标准，即许多宿主对象在 IE6（编写本书时远为最流行的浏览器）和 Mozilla 1.4（一种设计为紧密遵循 DOM 标准的浏览器）中都很常见。因此，除了介绍 document 对象外，本章还将简要介绍许多其他常见的宿主对象。这些对象提供诸如允许 JavaScript 程序将浏览器导航到另一个 URL 或调整浏览器窗口大小等服务。

### 5.1 文档对象模型简介

正如我们所学，JavaScript 语言本身不包含与浏览器或浏览器中包含的文档进行交互的功能。相反，此类功能由浏览器以宿主对象的形式提供，这些宿主对象作为 JavaScript 全局对象的属性存储，在 IE6 和 Mozilla 1.4 中（据我所知，在其他所有桌面浏览器中也是如此）该全局对象名为 window。我们在上一章中了解了浏览器常见的两个宿主对象：alert 和 prompt。正如本章开头段落所述，我们将关注另一个宿主对象，该对象通常存储在 JavaScript 全局对象的 document 属性中。该对象的属性定义（其中许多属性本身也是具有自身属性的对象）称为文档对象模型（DOM）。

作为入门示例，让我们看看如何使用 DOM 产生熟悉的滚动效果（当鼠标悬停在图像上时图像会改变，当鼠标移开图像时会恢复）。图 5.1 显示了一个带有 `` 元素的 HTML 文档，该元素包含两个属性，onmouseover 和 onmouseout，其值为 JavaScript 函数调用。这些是内在事件属性的示例，我们将在后面了解更多内容。

```
<!DOCTYPE html
PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html>
<head>
<title>Rollover.html</title>
<script type="text/javascript" src="rollover.js">
</script>
<meta http-equiv="Content-Script-Type" content="text/javascript" />
</head>
<body>
<p>
<img id="img1" src="CFP22.png" alt="flower pot"
height="86" width="44"
onmouseover="show('img1', 'CFP22.png');"
onmouseout="show('img1', 'CFP2.png');" />
</p>
</body>
</html>
```

图 5.1 带有 JavaScript 函数调用的 HTML 文档。

目前，只需注意 onmouseover 属性指定了当鼠标光标悬停在 img 元素上时将执行的 JavaScript 代码，而 onmouseout 属性指定了光标随后移开 img 时将执行的代码。在这两种情况下，代码都是对名为 show() 的函数的调用。（浏览器知道这是 JavaScript 代码是因为文档中较早的 meta 元素，该元素也将在后面讨论。）

内在事件属性和 meta 元素是 HTML 规范的一部分，因此我们尚未看到与 DOM 直接相关的任何内容。但当我们查看 JavaScript show() 函数（图 5.2）时，就会看到。首先，该函数调用 document 对象的 getElementById() 方法，并将其传递给第一个参数的值（在两次 show() 调用中，该值均为字符串 img1）。该方法接受一个字符串，并返回一个 JavaScript 对象，该对象表示具有指定字符串作为其 id 属性值的文档元素。该对象反过来具有一个 setAttribute() 方法，允许 JavaScript 代码为 img 元素的属性（例如 src 属性）赋值（图 5.3）。因此，show() 函数使用此方法将其第二个参数（表示 URL 的字符串）的值赋给 img 元素的 src 属性。做出此更改后，浏览器会为此 img 元素显示不同的图像。

```
// rollover.js
function show(eltId, URL) {
var elt = window.document.getElementById(eltId);
elt.setAttribute("src", URL);
return;
}
```

图 5.2 访问 DOM 的 JavaScript 函数。

![](img/c6d57da9075e1512a2e36abf96b9b0f2_267_0.png)

图 5.3 HTML 文档中的每个元素都有一个相应的对象（Element 的实例），可以使用 getElementById() 访问。元素的 HTML 属性可以使用 setAttribute() 方法指定。

综合以上所有内容，我们可以看到，净效果是浏览器最初显示相对 URL CFP22.png 处的图像。当鼠标移到该图像上时，show() 函数被调用，第二个参数为 CFP22.png，因此图像被替换为位于 URL CFP22.png 处的图像。当鼠标移开时，show() 再次被调用，原始图像得到恢复。

现在我们已经了解了 DOM，让我们简要了解一下它的历史。

### 5.2 DOM 历史与级别

一个相对简单的文档对象模型被纳入 Netscape 2.0 浏览器，以便 JavaScript 可以与此浏览器交互。该模型包含一个 write() 方法，可用于动态向文档添加内容。它还提供了对表单控件和锚元素的访问，因此 JavaScript 程序可以动态更改这些控件和元素的某些方面。但是，浏览器显示的文档中的许多元素（包括文档的图像）无法通过此早期模型进行修改。Netscape 3.0 浏览器的 document 对象添加了修改图像的功能，从而实现了我们刚刚看到的滚动效果，这一功能证明很受欢迎。Internet Explorer 3.0 包含一个类似的文档对象模型。

Netscape Navigator 和 Internet Explorer 浏览器的 4.0 版本基本上将整个文档连同样式信息都开放给脚本访问，但这两个浏览器以实质上不同的方式实现了它们的文档对象模型。事实上，文档对象模型的这些差异在许多方面比浏览器之间的 HTML 差异对开发者来说更难处理。W3C 对这些新出现的差异反应迅速，于 1997 年 8 月开始着手开发标准 DOM（Netscape 4.0 仅在几个月前发布，IE 4.0 的最终版本直到几个月后才推出）。

以 Netscape 和 IE 3.0 版本为起点（有时被称为 DOM Level 0，尽管没有官方标准使用该名称），W3C 于 1998 年 10 月发布了其初始 DOM 推荐标准 [W3C-DOM-1]。这被称为 DOM Level 1，包含两个模块：核心和 HTML。核心模块指定了设计用于任何 XML 文档的功能，而 Level 1 HTML 模块指定了针对 HTML 文档定制的更高级别的 DOM 访问。Level 2 HTML 模块还包含核心和 HTML 模块以及其他几个模块，特别是事件和样式，这些模块扩展了 Level 1 功能。Level 2 HTML 在某些方面与 Level 1 HTML 不兼容，并被 W3C 视为使其过时。Level 3 DOM 的部分内容已成为 W3C 推荐标准，但编写本书时，浏览器对此级别的支持仍在发展中，并且大部分情况下，从 Level 2 到 Level 3 的变化对典型 HTML 文档处理的影响不如对更通用的 XML 文档处理的影响大。鉴于此历史以及现代浏览器和其他软件（例如 Sun™ Java API for XML Processing，JAXP）对 DOM Level 2 的支持，我将在本章中专注于此级别。

W3C 工作的主要贡献之一是将 DOM 推广到不仅作为脚本语言在浏览器中访问 HTML 文档的手段。相反，W3C 定义的 DOM 既适用于任意 XML 文档，也适用于 HTML，并且 DOM 设计为不仅用于浏览器中运行的脚本，还用于用 Java 等语言编写的独立应用程序。这种通用性是以一定的额外复杂性为代价的。为了在某种程度上降低这种复杂性，本章我将只介绍 JavaScript 对浏览器中包含的 HTML 文档的 DOM 的访问。通过 DOM 对 XML 文档的 Java 访问将在第 7 章中探讨。此外，虽然实际上有六个不同的 W3C 推荐标准共同定义了 DOM Level 2，但我将只介绍其中四个的部分内容：DOM 2 Core [W3C-DOM-2-CORE]、Events [W3C-DOM-2-EVENTS]、Style [W3C-DOM-2-STYLE] 和 HTML [W3C-DOM-2-HTML]。DOM 2 的完整详细信息可在 W3C 网站的 DOM 部分找到：http://www.w3.org。

接下来的几个部分将按以下方式进行。首先，我们将更详细地了解 HTML 内在事件属性功能，我们已经看到它通常与访问 DOM 的 JavaScript 函数一起使用。接下来，我们将了解如何使用 DOM 调用来修改文档中元素的样式。这些功能足以完成 JavaScript 程序中通常发现的大部分 DOM 处理。然后，我们将探讨几个更高级的主题，这些主题有助于实现下拉菜单等功能；当我们了解 XML 文档的 DOM 处理时，其中一些功能也将很有用。我们还将探讨浏览器偏离 DOM 推荐标准的一些方式，学习如何检测这些偏差，并考虑处理它们的方法。最后，我将简要介绍一些在现代浏览器中常见的其他宿主对象。

### 5.3 内在事件处理

大部分基于浏览器的 JavaScript 程序都是事件驱动的。也就是说，JavaScript 函数通常不会直接从 JavaScript 程序的顶层调用。相反，函数是响应各种用户操作而调用的，例如单击按钮或移动

