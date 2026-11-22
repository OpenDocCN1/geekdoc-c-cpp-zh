

你已经了解过定位属性，并在第3章“理解CSS盒模型与定位”中见过它们的实际应用。本章剩余的示例使用的HTML和CSS与你在本书中已见过的类似，但它们描述的是基于JavaScript的DOM交互。

## 使用JavaScript控制定位

使用前一节中的代码片段，你将在本节中看到一个示例，了解如何使用JavaScript控制对象的定位属性。

这是我们的示例层（一个`<div>`）：

```
<div id="layer1" style="position:absolute; left:100px; top:100px;">
This is the content of the layer.
</div>
```

要使用JavaScript在页面中上下移动此层，可以更改其style.top属性。例如，以下语句将层从其原始位置向下移动100像素：

```
var obj = document.getElementById("layer1");
obj.style.top = 200;
```

`document.getElementById()`方法返回与层的`<div>`标签对应的对象，第二条语句将对象的top定位属性设置为200px。你也可以将这两条语句合并，如下所示：

```
document.getElementById("layer1").style.top = 200;
```

这只是为层设置style.top属性，而不为层的对象分配变量。

### 注意

某些CSS属性（如text-indent和border-color）的名称中包含连字符。在JavaScript中使用这些属性时，需要将连字符分隔的部分合并，并使用大写字母：textIndent和borderColor。

现在，让我们创建一个定义容器的HTML文档，然后将其与脚本结合，以便使用按钮移动、隐藏或显示容器。清单6.5显示了定义按钮和容器的HTML文档。脚本本身（position.js）在清单6.6中给出。

### 清单6.5 可移动容器示例的HTML文档

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>Positioning Elements with JavaScript</title>
<script type="text/javascript" src="position.js"></script>
<style type="text/css">
#buttons {
text-align: center;
}
#square {
position: absolute;
top: 150px;
left: 100px;
width: 200px;
height: 200px;
border: 2px solid black;
padding: 10px;
background-color: #0e0e0e;
}
div {
padding: 10px;
}
</style>
</head>
<body>
<h1>Positioning Elements</h1>
<div id="buttons">
<button type="button" name="left"
onclick="pos(-1, 0);">Left</button>
<button type="button" name="right"
onclick="pos(1, 0);">Right</button>
<button type="button" name="up"
onclick="pos(0, -1);">Up</button>
<button type="button" name="down"
onclick="pos(0, 1);">Down</button>
<button type="button" name="hide"
onclick="hideSquare();">Hide</button>
<button type="button" name="show"
onclick="showSquare();">Show</button>
</div>
<div id="square">
This square is an absolutely positioned container
that you can move using the buttons above.
</div>
</body>
</html>
```

除了基本HTML外，清单6.5还包含以下内容：

- 头部的`<script>`标签读取名为`position.js`的脚本，该脚本在清单6.6中显示。
- `<style>`部分是一个简短的样式表，用于定义可移动层的属性。它将`position`属性设置为`absolute`，以指示可以将其定位在精确位置，在`top`和`left`属性中设置初始位置，并设置`border`和`background-color`属性以使层清晰可见。
- `<button>`标签定义六个按钮：四个用于将层向左、向右、向上或向下移动，两个用于控制其是否可见或隐藏。
- `<div>`部分定义层本身。`id`属性设置为值"square"。此`id`在样式表中用于引用层，也将在你的脚本中使用。

如果将HTML加载到浏览器中，你应该能看到按钮和"square"层，但按钮目前还不会执行任何操作。清单6.6中的脚本添加了使用这些操作的功能。当你将清单6.5中的代码加载到浏览器中时，它应该如图6.6所示。

![](img/fd1a045802321d7c8ab685a617971216_176_0.png)

### 图6.6 可移动容器，准备移动。

清单6.6显示了在清单6.5的HTML中调用的JavaScript变量和函数。`<script>`标签期望此代码位于名为position.js的文件中。

### 清单6.6 可移动层示例的脚本

```
var x=100,
var y=150;

function pos(dx,dy) {
    if (!document.getElementById) return;
    x += 30*dx;
    y += 30*dy;
    var obj = document.getElementById("square");
    obj.style.top=y + "px";
    obj.style.left = x + "px";
}
function hideSquare() {
    if (!document.getElementById) return;
    var obj = document.getElementById("square");
    obj.style.display="none";
}
function showSquare() {
    if (!document.getElementById) return;
    var obj = document.getElementById("square");
    obj.style.display="block";
}
```

脚本开头的`var`语句定义了两个变量`x`和`y`，用于存储容器的当前位置。`pos`函数由所有四个移动按钮的事件处理程序调用。

`pos()`函数的参数`dx`和`dy`告诉脚本容器应如何移动：如果`dx`为负数，则从`x`中减去一个数字，将容器向左移动。如果`dx`为正数，则向`x`添加一个数字，将容器向右移动。同样，`dy`指示是向上还是向下移动。

`pos()`函数首先确保支持`getElementById()`函数，因此不会尝试在旧浏览器中运行。然后，它将`dx`和`dy`乘以30（为了使移动更明显），并将其应用于`x`和`y`。最后，它将`top`和`left`属性设置为新位置（包括"px"以指示度量单位），从而移动容器层。

另外两个函数`hideSquare()`和`showSquare()`通过将容器的`display`属性设置为"none"（隐藏）或"block"（显示）来隐藏或显示容器。

要使用此脚本，请将其保存为position.js，然后将清单6.6中的HTML文档加载到浏览器中。图6.7显示了此脚本的运行效果——确切地说，是在操作之后。图6.7显示了在单击右侧按钮四次和下方按钮五次后的脚本效果。

![](img/fd1a045802321d7c8ab685a617971216_178_0.png)

### 图6.7 可移动容器已移动。

## 隐藏和显示对象

在前一个示例中，你看到了一些可用于隐藏或显示“square”的函数。在本节中，我们将更深入地了解页面中隐藏和显示对象的方法。

作为回顾，对象具有一个visibility样式属性，用于指定它们当前在页面中是否可见：

```
object.style.visibility = "hidden"; // hides an object
object.style.visibility = "visible"; // shows an object
```

使用此属性，你可以创建一个脚本来在任一浏览器中隐藏或显示对象。清单6.7显示了允许显示或隐藏两个标题的脚本的HTML文档。

### 清单6.7 隐藏和显示对象

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>Hiding or Showing Objects</title>
<script type="text/javascript">
function showHide() {
if (!document.getElementById) return;
var heading1 = document.getElementById("heading1");
var heading2 = document.getElementById("heading2");
var showheading1 = document.checkboxform.checkbox1.checked;
var showheading2 = document.checkboxform.checkbox2.checked;
heading1.style.visibility = (showheading1) ? "visible" : "hidden";
heading2.style.visibility = (showheading2) ? "visible" : "hidden";
}
</script>
</head>
<body>
<h1 id="heading1">This is the first heading.</h1>
<h1 id="heading2">This is the second heading.</h1>
<p>Using the W3C DOM, you can choose whether to show or hide
the headings on this page using the checkboxes below.</p>
<form name="checkboxform">
<input type="checkbox" name="checkbox1"
onclick="showHide();" checked="checked" />
<span style="font-weight:bold">Show first heading</span><br />
<input type="checkbox" name="checkbox2"
onclick="showHide();" checked="checked" />
<span style="font-weight:bold">Show second heading</span><br />
</form>
</body>
</html>
```

本文档中的`<h1>`标签定义了ID分别为heading1和heading2的标题。在`<form>`元素内有两个复选框，每个标题对应一个。当复选框被修改（选中或取消选中）时，onclick方法会调用JavaScript `showHide()`函数来执行操作。

`showHide()`函数在头部的`<script>`标签中定义。该函数使用`getElementById()`方法将两个标题的对象分配给名为`heading1`和`heading2`的两个变量。接下来，它将表单中复选框的值分配给`showheading1`和`showheading2`变量。最后，该函数使用`style.visibility`属性来设置标题的可见性。

