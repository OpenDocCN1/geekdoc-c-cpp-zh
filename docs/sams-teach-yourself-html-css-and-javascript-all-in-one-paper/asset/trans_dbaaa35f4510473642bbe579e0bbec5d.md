

## TRY IT YOURSELF

### 创建用户脚本
续

### 注意
为避免与网页中现有的事件处理程序发生冲突，此示例使用 `addEventListener()` 方法来添加事件处理程序。该方法定义事件处理程序而不会覆盖现有事件。在 Internet Explorer 中，它使用类似的 `attachEvent()` 方法。

### 提示
此脚本默认在所有网站上运行。如果你只希望宏在特定网站上工作，可以更改 `@include` 指令来指定它们。如果脚本在某些网站上造成问题，可以使用 `@exclude` 将其排除。

## 工作原理

此用户脚本以通常的注释元数据开头。`@include` 命令指定通配符 `*`，因此脚本将在所有网站上工作。实际工作在 `textmacro()` 函数中完成。该函数首先定义可用的宏：

```
zmacros = [
[".mm", "Michael Moncur"],
[".js", "JavaScript"],
[".co", "See you later."]
];
```

此示例使用二维数组定义三个宏。为了使脚本对你有用，请定义自己的宏。你可以拥有任意数量的宏——只需在最后一行宏后添加逗号，并在右括号之前添加你的项目即可。

接下来，函数使用 target 属性查找你当前正在输入的文本区域。接下来，它使用 `for` 循环对文本区域的 `value` 属性中的每个宏执行查找和替换。

`textmacro()` 函数之后的代码部分为每个文本区域设置事件处理程序。首先，它使用 `getElementsByTagName()` 查找所有文本区域，然后使用 `for` 循环为每个文本区域添加 `onkeydown` 事件处理程序。

## 使用此脚本

要使用此脚本，首先确保已按本章前面所述安装并启用 Greasemonkey。将脚本保存为 `textmacro.user.js`。然后你可以安装用户脚本。

脚本安装后，尝试加载带有文本区域的任何页面。你应该能够在文本区域中输入宏（如 `.jd` 或 `.js`），后跟另一个字符（如空格），并看到它立即展开为正确的文本。

## 总结

在本章中，你学习了如何在 Firefox 中使用 Greasemonkey 及其 Internet Explorer 对应版本 Trixie 来在浏览器中启用用户脚本。你学习了用户脚本的工作原理以及如何安装和管理它们。最后，你创建了两个可用的用户脚本示例。

## 问答

问：有什么方法可以防止用户在浏览我网站时使用 Greasemonkey 吗？

答：因为 Greasemonkey 只影响安装它的用户，所以通常允许它是无害的。如果你仍想防止其使用，这很困难，但并非不可能，并且因 Greasemonkey 的不同版本而异。在网上搜索以找到当前的解决方案。

问：如果我想做更高级的事情，例如修改 Firefox 的菜单，该怎么办？

答：Greasemonkey 不具备此功能，但 Firefox 扩展也是用 JavaScript 编写的。事实上，你可以将用户脚本编译为 Firefox 扩展，然后添加更高级的功能。有关详细信息，请参见 http://www.ghacks.net/2009/08/31/greasemonkey-to-firefox-add-on-compiler/。

问：当发布新版本的 Firefox 或 Internet Explorer 时会发生什么？

答：虽然我对 Greasemonkey 开发人员充满信心，但不能保证此扩展将在未来的浏览器版本中工作。如果你担心此问题，或许可以考虑编写自己的 Firefox 扩展。

问：使用 Greasemonkey 修改页面的程度有限制吗？

答：没有限制——事实上，你可以使用 innerHTML 属性将页面 DOM 的全部内容提取出来，并用你选择的 HTML 替换它。当然，你需要做大量工作才能制作出与原始页面一样有用的东西。

## 研习

研习包含测验问题和练习，帮助你巩固对所学内容的理解。在查看后面的“答案”部分之前，请尝试回答所有问题。

### 测验

- 1. 以下哪项为 Microsoft Internet Explorer 提供用户脚本？
  - a. Greasemonkey
  - b. Microsoft Live Scripting Toolbar
  - c. Trixie

- 2. 以下哪项不是有效的 Greasemonkey API 函数？
  - a. GM_log()
  - b. GM_alert()
  - c. GM_setValue()

- 3. 要在 www.google.com 和 google.com 上运行脚本，正确的 @include 指令是哪个？
  - a. @include *.google.com
  - b. @include www.google.com.*
  - c. @include google.com

## 答案

- 1. c. Trixie 是 Internet Explorer 的用户脚本插件。
- 2. b. 不存在 GM_alert() 方法，尽管标准 alert() 方法在用户脚本中可用。
- 3. a. 使用 @include *.google.com 将在 google.com 域内的任何站点上的任何页面上运行脚本。

## 练习

- 修改清单 23.2 中的颜色更改用户脚本，以使用不同的颜色并添加另一个样式属性——例如，使用 style.fontSize 更改字体大小。
- 颜色更改示例适用于段落，但文本通常出现在其他位置，例如项目符号列表。修改清单 23.2，以对 <li> 标签和段落进行更改。
- 目前，TRY IT YOURSELF 部分中的宏示例仅适用于使用 <textarea> 标签的文本输入。修改清单 23.3 中的脚本，使其也适用于 <input> 标签。（你需要添加第二个 getElementsByTagName() 调用和一个循环来添加事件处理程序。）

## 第 24 章

### AJAX：远程脚本

远程脚本（又称 AJAX，Asynchronous JavaScript and XML）是一种浏览器功能，可使 JavaScript 跳出客户端限制，与 Web 服务器上的文件或服务器端程序进行交互。在本章中，你将学习 AJAX 的工作原理并创建两个可用示例。

### AJAX 简介

传统上，JavaScript 的一大局限是它无法与 Web 服务器通信，因为它是客户端技术——它停留在浏览器内。例如，你可以用 JavaScript 创建一个游戏，但要将高分列表存储在服务器上，就需要将页面提交到服务器端表单，而 JavaScript 无法做到这一点（因为它并非为此而设计）。

单就用户交互而言，网页的一般局限之一是，将用户数据发送到服务器，或从服务器获取数据，通常需要加载或显示新页面。但在 2011 年，你很可能每天都会遇到允许你在点击或提交按钮时无需每次加载新页面即可与内容交互的网站。

AJAX 是解决这两个问题的答案。AJAX 指的是 JavaScript 使用内置对象 XMLHttpRequest 与 Web 服务器通信的能力，而无需提交表单或加载页面。该对象由 Internet Explorer、Firefox、Chrome 及所有其他现代浏览器支持。

虽然 AJAX 这一术语创造于 2005 年，但 XMLHttpRequest 已被浏览器支持多年——它由微软开发，并首次出现在 Internet Explorer 5 中。尽管如此，直到最近，它才成为一种

### 注意
AJAX 这一术语首次出现在 Adaptive Path 的 Jesse James Garrett 于 2005 年 2 月 18 日发表的一篇在线文章中。它仍然出现在此处：http://www.adaptivepath.com/ideas/essays/archives/000389.php

流行的应用程序开发方式，因为支持它的浏览器变得更加普及。这种技术的另一个名称是远程脚本。

### 本章你将学到：

- AJAX 如何使 JavaScript 能够与服务器端程序和文件通信
- 使用 XMLHttpRequest 对象的属性和方法
- 创建自己的 AJAX 库
- 使用 AJAX 从 XML 文件读取数据
- 调试 AJAX 应用程序
- 使用 AJAX 与 PHP 程序通信

### JavaScript 客户端（前端）

传统上，JavaScript 只有一种与服务器通信的方式——提交表单。远程脚本允许与服务器进行更灵活的通信。AJAX 中的 A 代表异步，这意味着浏览器（和用户）在等待服务器响应时不会被挂起。典型的 AJAX 请求工作流程如下：

- 1. 脚本创建一个 XMLHttpRequest 对象并将其发送到 Web 服务器。脚本在发送请求后可以继续执行。
- 2. 服务器通过发送文件内容或服务器端程序的输出进行响应。
- 3. 当服务器响应到达时，会触发一个 JavaScript 函数来处理数据。
- 4. 因为目标是更灵敏的用户界面，脚本通常使用 DOM 显示来自服务器的数据，从而无需刷新页面。

在实践中，这发生得很快，但即使服务器较慢，它仍然可以工作。此外，由于请求是异步的，同一时间可以有多个请求正在进行。

### 服务器端脚本（后端）

驻留在 Web 服务器上的应用程序部分称为后端。最简单的后端是服务器上的静态文件——JavaScript 可以使用 XMLHttpRequest 请求该文件，然后读取并处理其内容。更常见的是，后端是用 PHP、Perl 或 Ruby 等语言运行的服务器端程序。

JavaScript 可以使用 GET 或 POST 方法将数据发送到服务器端程序，这与 HTML 表单的工作方式相同。在 GET 请求中，数据被编码在加载程序的 URL 中。在 POST 请求中，数据是单独发送的，并且可以包含更多数据。

