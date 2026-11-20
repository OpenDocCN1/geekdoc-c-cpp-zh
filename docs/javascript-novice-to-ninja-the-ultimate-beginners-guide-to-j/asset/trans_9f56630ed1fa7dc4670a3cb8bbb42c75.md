

## 问答忍者项目

我们将使用 Web Storage API 来存储游戏的最高分。即使在浏览器关闭后，这些数据也会保存在本地，因此玩家可以记录自己的最佳成绩并尝试超越它。为此，我们首先在页眉中添加一个额外的 `<div>` 元素来显示最高分。将 index.html 中的 `<header>` 元素更改为以下内容：

```html
<header>
  <div id="timer">Time:
    <strong>20</strong>
  </div>
  <div id="score">Score:
    <strong>0</strong>
  </div>
  <div id="hiScore">High Score:
    <strong></strong>
  </div>
  <h1>Quiz Ninja</h1>
</header>
```

现在我们需要向游戏对象添加一个方法来更新并返回最高分。将以下内容添加到游戏对象的末尾：

```javascript
hiScore() {
  const hi = localStorage.getItem('highScore') || 0;
  if(this.score > hi || hi === 0) {
    localStorage.setItem('highScore', this.score);
    /** NEW HIGH SCORE! */
  }
  return localStorage.getItem('highScore');
}
```

此方法将一个名为 hi 的局部变量设置为存储在键 highScore 下的对象中的值。如果尚未设置高分，则该值将为 null，因此在这种情况下我们会使用惰性求值将其初始化为 0。接下来，我们检查 this.score 的值（即玩家的最终得分）是否大于刚刚检索到的当前最高分。如果是，我们会显示一条消息来祝贺玩家，并使用 setItem() 方法更新 localStorage 中存储的值。

打开 index.html 亲自试玩一下，如下所示，并尝试刷新最高分。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_590_0.png)

14-7. 最高分实战

您可以在 CodePen14 上查看实时示例。

## 章节总结

- HTML5.1 是超文本标记语言的最新版本。它涵盖了多种技术，包括几种可使用 JavaScript 访问的 API。
- data- 属性有助于将自定义数据嵌入网页，然后可使用 JavaScript 来增强用户体验。
- Web Storage API 允许将键值对存储在用户设备上，方式类似于 Cookie，但没有相同的存储限制。
- Geolocation API 允许您访问用户设备的地理坐标，前提是用户授予权限。
- Web Worker API 可用于在后台执行计算密集型任务，这有助于避免网站无响应。
- WebSocket 是一种用于通过互联网进行通信的新协议，允许实时双向通信。
- Notification API 允许您在用户系统上显示通知。
- `<audio>` 和 `<video>` 元素可用于在网页中嵌入音频轨道和视频片段。它们还拥有一个 Media API，可帮助使用 JavaScript 控制播放。
- canvas 元素可用于使用 JavaScript 在网页上实时动态绘制几何图形、文本和图像。
- Shim 或 Polyfill 是一段代码，用于为旧浏览器添加缺失功能的支持。

在下一章中，我们将介绍如何组织和优化代码。

## 第 15 章

### 现代 JavaScript 开发

随着您构建越来越复杂的 JavaScript 项目，您会发现使用的代码量会增加到几百行，然后是几千行。如果没有某种组织方式，这可能很难管理。第一步是将代码拆分到单独的文件中，但这也带来了自己的问题，例如如何在网页中包含所有文件，以及将哪些代码放在哪些文件中。的确，如何确保一个文件可以访问另一个文件中的代码？

正如现实生活中的忍者拥有诸如节棍和手里剑等许多巧妙武器一样，JavaScript 忍者也有很多酷工具可用来帮助组织代码并使其运行更高效。在本章中，我们将探讨可用于提高代码质量的各种框架和工具。这样一来，代码将更加有条理、更易于维护，并促进复用。我们还将探讨如何使您的应用程序准备好投入生产。

在本章中，我们将涵盖以下主题：

- 库
- 模块化 JavaScript
- MVC 框架
- 包管理器
- 通过压缩优化代码
- 使用 Webpack 进行构建流程
- 我们的项目——我们将把代码分离为模块化架构，并为其部署做准备。

### 库

JavaScript 库是一段代码，它提供多种方法，使完成常见任务变得更加容易。JavaScript 是一种极其灵活的语言，可以完成大多数编程任务——但并非所有任务都应该像看起来那么容易。库会将功能抽象为更易于使用的函数和方法。然后可以使用这些函数和方法来完成常见任务，而无需编写大量重复代码。

### DOM 操作示例

库如何帮助节省时间的一个好例子是 DOM 操作。DOM API 提供了操作 DOM 所需的所有工具，但有些工具可能很冗长，即使完成最基本的任务也需要几行代码。

例如，如果我们想要为由变量 `para` 引用的段落元素添加一个类，然后在末尾追加另一个段落，可以使用以下代码：

```javascript
para.classList.add('important');
const newPara = document.createElement('p');
newPara.textContent = 'Another Paragraph';
para.appendChild(newPara);
```

然而，通过使用 jQuery 库，我们可以使用一行代码实现相同的结果：

```javascript
$('para').addClass('important').append('<p>Another Paragraph</p>');
```

这展示了使用库如何减少您需要编写的代码量，并使常见任务更容易实现。像 jQuery 这样的流行库通常经过充分测试，有助于解决旧浏览器中使用您自己的代码难以处理的边缘情况和错误。它们还统一了同一功能在不同浏览器中不同的多种实现。例如，在某些旧浏览器中添加事件监听器使用不同的语法，但您可以在 jQuery 中使用一个方法，它将根据浏览器选择实现。

### jQuery

jQuery 是当今最流行的 JavaScript 库。它被大量商业网站使用，并拥有一个插件系统，使扩展和构建常见网页元素（如灯箱或轮播小部件）变得容易。

jQuery 于 2006 年发布，最初是一个 DOM 操作库。此后它发展得更大，现在提供了数百种方法，用于选择节点、遍历 DOM、动画效果、Ajax 和事件。它还拥有自己的测试库：QUnit[^1]。

[^1]: http://qunitjs.com/

使用 jQuery 的一个巨大优势是它对旧浏览器（尤其是 Internet Explorer）的支持。如果您发现自己需要支持这些浏览器，jQuery 可以为您节省大量时间和麻烦。例如，classList 在旧版 Internet Explorer 中不受支持，因此您需要编写自己的 Polyfill 代码来修复它。但如果您使用 jQuery，只需使用 `addClass()` 方法，它就会确保代码在大多数浏览器中工作。

jQuery 是一个非常强大且精良的库，提供了大量有用的方法。它已变得如此流行，以至于许多在线教程都假设您使用的是 jQuery 而非纯 JavaScript。您可以通过阅读 Earle Castledine 和 Craig Sharkie 所著的优秀书籍《jQuery：从新手到忍者：新技巧与窍门》² 来了解更多有关 jQuery 的信息。

![](img/e25e4472c1fc278a7ec6b680e8bc627d_595_0.png)

### Underscore 和 Lodash

Underscore³ 和 Lodash⁴ 是非常相似的函数库，为语言提供了额外功能。它们都在命名空间 _ 下提供了大量实用函数（这些库之所以得名，正是因为 _ 字符通常被称为下划线或 Lodash）。许多 JavaScript 库将其中之一列为核心依赖项。

值得考虑在您的项目中使用其中一个库，因为它将让您访问大量经过充分测试的实用函数，这些函数在项目中经常需要，并且特别侧重于第 11 章中讨论的函数式编程风格。其中一些函数已在最近的 ECMAScript 版本中添加，但仍有大量函数可以帮助您节省编写自身实现的时间，从而避免重复造轮子。一个很好的示例可以通过查看一些

