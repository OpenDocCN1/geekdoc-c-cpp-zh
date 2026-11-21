

## 使用元素（及子节点）

选中节点或 NodeList 后，你可能希望对该元素（或元素集）执行某些操作。JavaScript DOM 提供了用于访问元素文本、值、元素内的属性或元素中实际包含的 HTML 的方法。还有用于向 DOM 添加和删除元素的方法。让我们来看看如何处理选定的节点。

### 更新节点文本

textContent 属性可让你获取给定节点中包含的实际文本。你可以使用该属性来读取和写入文本。例如，下面的代码查找清单 18.1 中的 <h1>。然后它使用 textContent 来更改页面标题。

单击此处查看代码图片

```
var titleNode = document.querySelector('div > h1');
titleNode.textContent = "Bike Page Title";
```

### 更改节点属性

有时你需要查看给定元素内的属性。DOM 公开了用于检查属性（hasAttribute）、读取属性（getAttribute）、写入/添加新属性（setAttribute）和删除属性（removeAttribute）的方法。

例如，下面的代码使用 getAttribute 验证给定元素是否定义了名为 pageTitle 的 class。然后它使用 setAttribute 向 <h1> 元素添加样式定义。请注意，在这样做时，它会将参数设置为 name、value。

单击此处查看代码图片

```
var titleNode = document.querySelector('div > h1');
if (titleNode.getAttribute('class') == 'pageTitle') {
    titleNode.setAttribute('style', 'font-size: xx-large; color: red;');
}
```

### 编辑节点的 HTML 内容

DOM 提供了 innerHTML 属性，用于获取、设置甚至替换元素的全部内容，以呈现你希望浏览器渲染的新 HTML。常见用途是根据对服务器的 AJAX 调用来替换页面的一部分。你可以使用 innerHTML 属性（或等效的 jQuery.html 属性）来实现此目的。

但是，innerHTML 可用于执行你并非本意在网站上运行的代码（跨站点脚本攻击）。因此，请务必只插入来自可信来源的字符串。不可信的字符串包括查询字符串、Cookie 或用户输入（表单）。如果你使用用户可操纵的内容，则必须使用编码方法对该内容进行转义。我们将在即将到来的章节中介绍如何使用 innerHTML（和 jQuery.html）。

### 注意

常见错误是当你只需在页面中插入纯文本时却使用了 `innerHTML`。在这种情况下，`textContent` 属性更安全，因为解析器不会将文本解释为 HTML，而仅将其视为原始文本。当你完全控制要输出到页面的字符串时，请使用 `innerHTML`（参见前文）。

还有其他更具体的方法可以向页面添加 HTML。我们将在下一部分介绍这些方法。

### 从 DOM 添加/删除元素

你可以使用特定方法向 DOM 添加节点。这些方法包括 `createElement` 和 `createTextNode`。使用这些方法时，你会将创建的节点添加到 DOM 中。然后，你使用 `insertBefore` 或 `appendChild` 告诉 DOM 将项目放置在 DOM 树中的哪个位置。

例如，下面的代码创建一个新的超链接，用于清单 18.1 中定义的导航栏列表。它使用 `createElement`、`createTextNode`、`setAttribute` 和 `appendChild` 来实现此目的。

单击此处查看代码图片

```
//Add an HREF to the DOM.
var hlink = document.createElement("a");
hlink.href = "Map.html";
hlink.setAttribute('class', 'hlink');

//Create text for the link.
var linkTxt = document.createTextNode("Map new ride");

//Add text to the link.
hlink.appendChild(linkTxt);

//Create a list item and add the HREF.
var listItem = document.createElement("li");
listItem.appendChild(hlink);

//Find the list on the page.
var list = document.getElementById('navbar');

//Add the li link to the list.
navbar.appendChild(listItem);
```

你还可以使用 `removeChild` 从 DOM 中删除给定节点。DOM 中的每个节点都是另一个节点的子节点（最外层节点为 document）。因此，每个子节点都可以被删除。

### 提示：探索 DOM

你可以在大多数现代 Web 浏览器中探索为网页生成的 DOM。Internet Explorer (IE) 允许你通过 F12 调试工具访问 DOM。图 18.4 显示了清单 18.1 中所示页面的 DOM 资源管理器示例。在这里，你可以选择元素并查看样式和布局等信息。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_852_0.png)

图 18.4 使用 IE 的 F12 工具探索 DOM。

## 事件

JavaScript 用于在浏览器中运行客户端代码，以响应用户操作或页面上发生的事情。这些操作是触发的事件，你可以通过编写事件处理函数来订阅这些事件。有几十种事件，例如页面加载、用户单击按钮、按下 Tab 键、选择超链接以及浏览器大小调整。

事件基于发布-订阅模式。对象已公开在特定情况发生时会触发的事件。然后你可以编写代码来订阅这些事件。这样一来，当事件冒泡时，你的代码就会被调用。

让我们来看一个示例。假设你有清单 18.2 中所示的标记。此页面提供一个文本框用于输入距离（英里）和一个文本框用于输入时间（分钟）。

### 注意

此代码可在图书下载的 JavaScriptSamples 项目、VsUnleashedSampleCode 文件夹中的 average-speed-dom.html 页面上找到。

### 清单 18.2 平均速度计算器页面的 HTML 标记

单击此处查看代码图片

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />
<title>Biking Ride Log - Average Speed</title>
</head>
<body>
<div id="header" style="background-color: lightgray; padding: 20px 20px 20px 20px;">
<a href="Index.html" class="hlink">VS Unleashed</a>&nbsp; | &nbsp;
<a href="About.html" class="hlink">About</a>
</div>
<div id="content">
<hr />
<h1 class='pageTitle'>Calculate Average Speed</h1>
<form action="/" method="post">
<label>Distance:</label>
<input id="distance" type="text" name="distance" value="" />
<br />
<label>Time (minutes):</label>
<input id="time" type="text" name="time" value="" />
<br /><br />
<div id="calculation">
<label>Average speed (miles/hour): </label>
<label id="averageSpeed"></label>
</div>
</form>
</div>
<div id="footer">
<hr />
<footer>
<p>&copy; 2015 - VS Unleashed</p>
</footer>
</div>
</body>
</html>
```

现在假设你希望在用户向任一文本框输入新值时添加客户端代码来计算平均速度。你可以使用事件来实现此目的。以下将逐步介绍此过程：

- 1. 向页面添加事件监听器以响应页面加载事件。页面加载时，你希望执行名为 winLoad 的自定义函数（你将编写该函数）。以下显示了示例。

单击此处查看代码图片

```
window.addEventListener('load', winLoad);
```

- 2. 在 winLoad 函数内，你希望向距离和时间文本框都添加事件监听器。你想要捕获的事件是失去焦点。在 JavaScript 中，此事件称为 blur。当你想要捕获此事件时，你计划调用另一个名为 calculateSpeed 的自定义函数（你将编写该函数）。以下显示了 winLoad 的示例。

单击此处查看代码图片

```
function winLoad() {
var distTxt =
document.getElementById('distance');
var timeTxt = document.getElementById('time');

distTxt.addEventListener('blur', calculateSpeed);
timeTxt.addEventListener('blur', calculateSpeed);
}
```

- 3. 你需要编写 calculateSpeed 事件处理函数。此事件处理程序将查找文本框中的值。然后它使用 !isNaN（意为“不是不是数字”）验证每个值是否为数字。以下显示了示例。

单击此处查看代码图片

```
function calculateSpeed(e) {
var dist =
document.getElementById('distance').value;
var time = document.getElementById('time').value;

if (!isNaN(dist) && !isNaN(time)) {
var avg =
document.getElementById('averageSpeed');
avg.textContent = (dist / (time / 60));
}
}
```

现在你可以在浏览器中运行此示例。当你在距离和时间文本框中都输入有效数字时，请注意，当焦点从任一文本框更改为页面上的其他内容时，平均速度会立即在页面上更新。

前面的示例使用 addEventListener 方法向给定对象添加事件。这是注册事件的显式（且通常首选）方法。但是，你也可以使用所谓的内联事件订阅来注册事件。这仅仅意味着将事件作为标记的属性或对象的属性来附加。例如，你可以直接在标记中注册清单 18.2 的文本框 blur 事件，如下所示。

