

### 亲自尝试 使用库添加效果（续）

本文档以两个 `<script>` 标签开头，用于包含库的文件。效果由为六个按钮各自定义的事件处理程序触发。末尾的 `<div>` 部分定义了用于演示效果的测试元素。

要尝试此示例，请确保 Script.aculo.us 的 prototype.js 和 effects.js 文件与你的脚本存储在同一文件夹中，然后将其加载到浏览器中。显示效果应如图 22.1 所示，你可以使用页面顶部的六个按钮来触发效果。

![](img/3870a92c21cd6c467f898ec70773caaf_467_0.png)

图 22.1 库效果示例。

## 总结

在本章中，你了解了 JavaScript 可用的许多第三方库中的一些库。这些库可以提供许多优势，包括轻松的跨浏览器脚本、HTML 和 CSS 值的选择与编辑、动画，以及更高级的用户界面工具，例如拖放。

## 问答

**问。** 如何将第三方 JavaScript 库包含到我的页面中？

**答。** 过程因库而异略有不同。通常只需将一个或多个外部 .js 文件包含到网页的 `<head>` 部分即可。有关具体详细信息，请参阅所选库附带的文档。

**问。** 我可以在同一个脚本中使用多个第三方库吗？

**答。** 理论上可以：如果库编写良好且设计为互不干扰，那么组合使用它们应该没有问题。在实际中，这将取决于你需要的库以及它们的编写方式。

**问。** 我可以构建自己的库来简化脚本编写吗？

**答。** 是的，当你处理更复杂的脚本时，会发现自己反复使用相同的函数。你可以将它们合并为一个供自己使用的库。这就像创建一个 .js 文件一样简单。

## 研讨会

研讨会包含测验问题和练习，帮助你巩固对所涵盖材料的理解。在查看后面的“答案”部分之前，请尝试回答所有问题。

## 测验

- 1. 以下哪个对象 _不是_ JavaScript 库？
  - a. MooTools
  - b. Prototype
  - c. AJAX

- 2. 你如何自己扩展 jQuery？
  - a. jQuery 无法扩展。
  - b. 通过编写服务器端脚本。
  - c. 通过编写插件或使用现成的插件。

- 3. Script.aculo.us 还使用哪个其他 JavaScript 第三方库？
  - a. Prototype
  - b. Dojo
  - c. jQuery

## 答案

- 1. c. AJAX 是一种编程技术，可让你的脚本使用托管在服务器上的资源。有许多库可以帮助你使用 AJAX 功能，但 AJAX 本身不是库。

- 2. c. jQuery 有编写和使用插件的详细文档化方法。

- 3. a. Script.aculo.us 使用 prototype.js 库。

## 练习

- 使用 jQuery 库编写一个简单的脚本，或使用 jQuery 网站上的示例脚本。使用本地托管和远程托管的 jQuery 版本运行该脚本。你能看到性能上的任何差异吗？

- 访问 http://script.aculo.us/ 的 Script.aculo.us 页面以查找完整的效果列表。修改清单 22.1 以添加一个或多个其他效果的按钮。

本页故意留空

## 第 23 章
Greasemonkey：使用 JavaScript 增强 Web

最近的趋势之一是 JavaScript 正在以新的方式被使用，无论是在 Web 浏览器内部还是外部。在本章中，你将了解 Greasemonkey，这是一个 Firefox 扩展，可让你编写脚本来修改你访问的网站的外观和行为。用户脚本也可以在配备合适插件的 Internet Explorer、Opera 和 Safari 中工作，而 Chrome 对用户脚本具有原生支持。

## 介绍 Greasemonkey

迄今为止，你一直在使用 JavaScript 处理自己的网站。在本章中，你将暂时放下这个，学习如何在其他人的网站上使用 JavaScript。Greasemonkey 是 Firefox 浏览器的一个扩展，用于启用用户脚本。这些脚本在加载页面时立即运行，并可以对页面的 DOM 进行更改。

用户脚本可以设计为在所有网页上运行，也可以仅影响特定网站。以下是用户脚本可以做的一些事情：

- 更改一个或多个网站的外观——颜色、字体大小等
- 使用 JavaScript 更改一个或多个网站的行为
- 在网站作者之前修复网站中的错误
- 向浏览器添加功能，例如文本宏——有关示例，请参见本章后面的“亲自尝试”部分

## 本章你将学到：

- Greasemonkey 和用户脚本如何增强你的 Web 浏览器
- 如何在 Firefox 中安装和配置 Greasemonkey
- 安装和管理用户脚本
- 创建自己的用户脚本
- 为脚本定义元数据
- 使用 Greasemonkey API
- 向 Web 表单添加宏

作为一个简单的示例，Greasemonkey 自带一个名为 Linkify 的用户脚本。它会影响你访问的所有页面，并将未链接的 URL 转换为超链接。换句话说，该脚本会查找页面中任何类似 URL 的字符串，如果找到未包含在 `<a>` 标签中的 URL，它会修改 DOM 以向该 URL 添加链接。

Greasemonkey 脚本可以从像 Linkify 这样的简单脚本，到向浏览器添加功能、重新排列网站以使其更易用，或消除网站烦人功能（例如弹出式广告）的复杂脚本不等。

请记住，Greasemonkey 对你访问的网站本身不做任何更改——它仅影响你与网站的个人体验。在这方面，它类似于其他浏览器自定义，例如个人样式表和浏览器字体设置。

> > 注意
> Greasemonkey 由 Aaron Boodman 于 2004 年创建。其官方网站是 http://www.greasespot.net/。撰写本文时，Greasemonkey 的当前版本为 0.9.10。

### 在 Firefox 中安装 Greasemonkey

Greasemonkey 适用于 Windows、Macintosh 和 Linux 平台的 Firefox。你可以通过访问 http://www.greasespot.net/ 并按照下载链接进行操作来安装它。使用“添加到 Firefox”按钮安装 Greasemonkey（参见图 23.1）。安装后，在 Greasemonkey 可用之前，系统可能会要求你重新启动 Firefox。

图 23.1 使用“添加到 Firefox”按钮安装 Greasemonkey。

![](img/3870a92c21cd6c467f898ec70773caaf_472_0.png)

> > 注意
> 初次安装 Greasemonkey 时，该扩展不会执行任何操作——你需要按照本章后面“使用用户脚本”部分中所述的方法安装一个或多个用户脚本，才能使其发挥作用。

## 适用于 Internet Explorer 的 Trixie

Greasemonkey 扩展是作为 Firefox 扩展编写的，不适用于其他浏览器（尽管在有合适辅助工具的情况下，用户脚本可以适用）。幸运的是，对于偏好 Internet Explorer 的用户，有一个替代方案。Trixie 是一个支持用户脚本的 Internet Explorer 插件。Trixie 可从其官方网站 http://www.bhelperi.net/Trixie/ 免费获取。要安装 Trixie，你需要确保已安装 .NET Framework。

Trixie 支持 Greasemonkey 的大多数功能，Greasemonkey 的用户脚本通常可以在 Trixie 中无需修改即可运行；但是，由于 Firefox 和 Internet Explorer 之间存在差异，并非所有 Greasemonkey 脚本都可以在 IE 中运行。有关安装和运行 Trixie 的更多详细信息，请参阅 Trixie 网站。

## 其他浏览器

用户脚本功能也已出现在其他浏览器中。除了适用于 IE 的 Trixie 之外，一些其他浏览器也可以支持用户脚本：

- Opera 是 Opera Software ASA 的跨平台浏览器，内置对用户脚本的支持，在许多情况下支持 Greasemonkey 脚本。有关详细信息，请参阅 Opera 网站 http://www.opera.com/。
- 从 4.0 版本开始，Google 的 Chrome 浏览器已包含对 Greasemonkey 脚本的原生支持。在幕后，这些脚本被转换为 Chrome 扩展。
- Creammonkey 是 Apple Safari 浏览器的一个测试版插件，用于支持用户脚本。你可以在 http://8-p.info/CreamMonkey/index.html.en 上找到它。

## 用户脚本安全

在开始使用用户脚本之前，先提醒一句：除非你了解脚本的作用，或从可信来源获取了脚本，否则请勿安装。尽管 Greasemonkey 开发者花费了大量时间来消除安全漏洞，但恶意脚本仍有可能给你带来麻烦——至少，它可能会将你访问的网站信息发送到第三方网站。

