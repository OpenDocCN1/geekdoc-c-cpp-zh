

range2.findText("Hello");

alert(range1.compareEndPoints("StartToStart", range2)); //0
alert(range1.compareEndPoints("EndToEnd", range2)); //1

第一个范围和第二个范围共享相同的起始点，因此使用 `compareEndPoints()` 进行比较时返回 0。`range1` 的结束点出现在 `range2` 的结束点之后，因此 `compareEndPoints()` 返回 1。

Internet Explorer 还提供了两个用于比较范围的额外方法：`isEqual()`，用于确定两个范围是否具有相同的起始点和结束点；以及 `inRange()`，用于确定一个范围是否出现在另一个范围内部。示例如下：

```
var range1 = document.body.createTextRange();
var range2 = document.body.createTextRange();
range1.findText("Hello world!");
range2.findText("Hello world!");

alert("range1.isEqual(range2): " + range1.isEqual(range2)); //false
alert("range1.inRange(range2): " + range1.inRange(range2)); //true
```

此示例使用与前一个示例相同的范围来说明这些方法。这些范围不相等，因为结束点不同，因此调用 `isEqual()` 返回 false。然而，`range2` 实际上位于 `range1` 内部，因为其结束点出现在 `range1` 的结束点之前，但在 `range1` 的起始点之后。出于此原因，`range2` 被视为位于 `range1` 内部，因此 `inRange()` 返回 true。

### 在 Internet Explorer 中克隆范围

在 Internet Explorer 中，可以使用 `duplicate()` 方法克隆文本范围，该方法创建范围的精确副本，如以下示例所示：

```
var newRange = range.duplicate();
```

原始范围的所有属性都会被传递到新创建的范围中。

### 摘要

DOM Level 2 规范定义了多个用于扩展 DOM Level 1 功能的模块。DOM Level 2 Core 在各种 DOM 类型上引入了与 XML 命名空间相关的多个新方法。这些更改仅在用于 XML 或 XHTML 文档时才相关；在 HTML 文档中无用。与 XML 命名空间无关的方法包括以编程方式创建 `Document` 新实例的能力，以及启用创建 `DocumentType` 对象的能力。

DOM Level 2 Style 模块规定了如何与元素的样式信息进行交互，如下所示：

- 每个元素都有一个与之关联的 `style` 对象，可用于确定和更改内联样式。
- 要确定元素的计算样式（包括应用于它的所有 CSS 规则），可以使用名为 `getComputedStyle()` 的方法。
- Internet Explorer 不支持此方法，但在所有元素上提供了一个 `currentStyle` 属性，用于返回相同的信息。
- 还可以通过 `document.styleSheets` 集合访问样式表。
- 除 Internet Explorer 8 及更早版本外，所有浏览器都支持样式表接口，后者为几乎所有 DOM 功能提供了可比的属性和方法。

DOM Level 2 Traversals and Range 模块规定了与 DOM 结构进行交互的不同方式，如下所示：

- 遍历使用 `NodeIterator` 或 `TreeWalker` 来对 DOM 树执行深度优先遍历。
- `NodeIterator` 接口很简单，仅允许以一步为增量向前和向后移动。`TreeWalker` 接口支持相同的行为，并可向 DOM 结构的所有其他方向移动，包括父节点、同级节点和子节点。
- 范围是一种选择 DOM 结构特定部分以某种方式对其进行增强的方法。
- 范围的选择可用于在保留格式良好的文档结构的同时删除文档的部分内容，或用于克隆文档的部分内容。
- Internet Explorer 8 及更早版本不支持 DOM Level 2 Traversals and Range，尽管它们提供了一个专有文本范围对象，可用于执行简单的基于文本的范围操作。Internet Explorer 9 完全支持 DOM 遍历。

## 13

## 事件

## 本章内容

- 理解事件流
- 使用事件处理程序
- 考察不同类型的事件

JavaScript 与 HTML 的交互是通过 *events* 处理的，*events* 指示文档或浏览器窗口中何时发生特定感兴趣的时刻。可以使用 *listeners*（也称为处理程序）来订阅事件，这些监听器仅在事件发生时执行。这种模型在传统软件工程中称为观察者模式，允许页面行为（由 JavaScript 定义）与页面外观（由 HTML 和 CSS 定义）之间松散耦合。

事件最初出现在 Internet Explorer 3 和 Netscape Navigator 2 中，作为将部分表单处理从服务器卸载到浏览器的一种方式。到 Internet Explorer 4 和 Netscape 4 发布时，每个浏览器都提供了相似但不同的 API，这种情况延续了几代。DOM Level 2 是首次尝试以逻辑方式标准化 DOM 事件 API。Internet Explorer 9、Firefox、Opera、Safari 和 Chrome 都已实现 DOM Level 2 Events 的核心部分。Internet Explorer 8 是最后一个使用纯专有事件系统的主要浏览器。

浏览器事件系统是一个复杂的系统。尽管所有主要浏览器都已实现 DOM Level 2 Events，但规范并未涵盖所有事件类型。BOM 也支持事件，这些事件与 DOM 事件之间的关系往往令人困惑，原因是长期缺乏文档（HTML5 试图澄清这一点）。更令人复杂的是，DOM Level 3 对 DOM 事件 API 进行了扩展。使用事件可能相对简单，也可能非常复杂，具体取决于您的要求。不过，仍有一些核心概念很重要，需要理解。

### 事件流

当第四代 Web 浏览器（Internet Explorer 4 和 Netscape Communicator 4）的开发开始时，浏览器开发团队遇到了一个有趣的问题：页面的哪个部分拥有特定事件？要理解这个问题，请考虑一张纸上的一系列同心圆。当你将手指放在中心时，它不仅位于一个圆内，而且位于纸上的所有圆内。两个开发团队以同样的方式看待浏览器事件。当你单击按钮时，他们得出结论，你不仅单击了按钮，还单击了它的容器以及整个页面。

事件流描述了页面接收事件的顺序。有趣的是，Internet Explorer 和 Netscape 开发团队提出了几乎完全相反的事件流概念。Internet Explorer 支持事件冒泡流，而 Netscape Communicator 支持事件捕获流。

### 事件冒泡

Internet Explorer 的事件流称为 _事件冒泡_，因为事件被认为始于最具体的元素（文档树中最深的可能点），然后向上流向最不具体的节点（文档）。请考虑以下 HTML 页面：

```
<!DOCTYPE html>
<html>
<head>
    <title>Event Bubbling Example</title>
</head>
<body>
    <div id="myDiv">Click Me</div>
</body>
</html>
```

当你单击页面中的 <div> 元素时，单击事件按以下顺序发生：

- 1. <div>
- 2. <body>
- 3. <html>
- 4. document

单击事件首先在 <div> 上触发，<div> 是被单击的元素。然后单击事件沿 DOM 树向上传播，沿途的每个节点都会触发，直到到达 `document` 对象。图 13-1 说明了这种效果。

所有现代浏览器都支持事件冒泡，尽管其实现方式存在一些差异。Internet Explorer 5.5 及更早版本会跳过向 <html> 元素冒泡（直接从 <body> 到 `document`）。Internet Explorer 9、Firefox、Chrome 和 Safari 会将事件冒泡继续到 `window` 对象。

![](img/aa3758c8bb399783ef1ddf650540c2c3_473_0.png)

