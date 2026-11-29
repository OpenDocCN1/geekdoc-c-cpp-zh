

| 方法名 | 描述 |
|---|---|
| element() | 事件发生所在的元素（替代 which、srcElement） |
| stop() | 取消事件的默认行为 |
| stopObserving() | 移除事件处理程序 |

### 表 11.2 Prototype 的事件方法

## 11.1.2 鼠标事件

JavaScript 包含与鼠标操作相关的事件，例如移动、按下和释放按钮、进入和离开元素以及双击。这些事件在表 11.3 中列出。有些与按钮按下相关，例如 mousedown、mouseup 和 click。其他与光标移动相关，例如 mousemove、mouseover 和 mouseout。

当用户单击鼠标按钮时，会发生一系列事件。首先，当用户按下鼠标按钮时，会发生 mousedown 事件。然后，当用户释放按钮时，首先会发生 mouseup 事件，接着会发生 click 事件。你可能会问为什么既有 mouseup 事件又有 click 事件。有可能在不构成单击的情况下按下并释放鼠标。如果在按钮按下和释放之间鼠标光标移动了几个像素以上，浏览器会认为用户是在拖动而不是单击，因此不会发生 click 事件。不过，mousedown 和 mouseup 事件仍然会发生（中间夹杂着多个 mousemove 事件）。

| 事件名 | 发生时机 |
|---|---|
| click | 单击对象（鼠标按下后释放） |
| dblclick | 双击对象（连续两次快速单击） |
| mousedown | 按下鼠标按钮 |
| mousemove | 鼠标光标在该元素内移动 |
| mouseout | 鼠标光标离开该元素 |
| mouseover | 鼠标光标进入该元素 |
| mouseup | 释放鼠标按钮 |

### 表 11.3 鼠标事件

当鼠标光标分别进入或退出给定元素所占据的屏幕部分时，会发生 mouseover 和 mouseout 事件。这可用于产生悬停效果，例如当鼠标光标位于元素上方时启用/禁用或高亮显示元素。示例 11.4 展示了一个带有段落的页面，当鼠标进入该段落时，会递减剩余啤酒瓶数的计数。

```
<p id="beercounter">99 bottles of beer</p>

var beerCount = 99;

window.onload = function() {
    $("beercounter").observe("mouseover", countBeers);
};

function countBeers() {
    $("beercounter").innerHTML = (--beerCount) + " bottles of beer";
}
```

![](img/b9238616310716971170a44e5b96fc70_430_0.png)

### 示例 11.4 mouseover 事件

## 鼠标事件属性

鼠标事件尤其具有许多与事件发生位置的 x/y 坐标以及按下的按钮（如果有）相关的其他属性。但是，各种浏览器在提供哪些属性方面存在许多不兼容性。表 11.4 列出了一些常见属性，但我们实际上不建议使用其中任何属性，因为您的代码不太可能在多个浏览器中工作。

通常我们想知道鼠标事件发生时的 x/y 坐标。您可以询问鼠标事件其相对于以下四个位置左上角的 x/y 位置：

- 用户的计算机屏幕（screenX 和 screenY）
- 整个网页（pageX 和 pageY）
- 屏幕上页面的可见部分（clientX 和 clientY）
- 事件发生所在的元素（offsetX 和 offsetY）（Firefox 中缺失）

图 11.1 说明了这些属性之间的几个差异。当您滚动浏览器窗口时，clientX 和 clientY 会发生变化，但 pageX 和 pageY 不会。

尽管近期有所改善，但鼠标位置在历史上一直是浏览器不兼容性严重的领域。例如，即使在现在，Firefox 也不支持其他浏览器支持的 offsetX 和 offsetY 属性。此外，旧版浏览器为 clientX 和 clientY 提供错误的值，还存在其他不兼容性。

| 属性名 | 描述 |
| :--- | :--- |
| clientX, clientY | 相对于浏览器窗口/选项卡左上角的坐标 |
| screenX, screenY | 相对于整个屏幕左上角的坐标 |
| offsetX, offsetY | 相对于事件发生元素左上角的坐标（在 Firefox 中无效） |
| pageX, pageY | 相对于整个文档左上角的坐标 |

### 表 11.4 鼠标事件坐标属性

![](img/b9238616310716971170a44e5b96fc70_431_0.png)

### 图 11.1 鼠标事件的相对 x/y 坐标

示例 11.5 设置了一个单一事件处理程序来监听三种不同的鼠标事件。当事件发生时，页面上会显示文本，显示事件的类型（例如 mousedown 或 mouseover），以及事件发生位置相对于页面左上角的 x/y 坐标。

在短时间内可能会发生许多 mousemove 事件。当鼠标在元素上移动时，每次位置变化（每秒可能发生多次）都会发生另一个 mouseover 事件。除非用户移动鼠标非常快，否则每次事件之间的 x/y 位置变化通常只有几个像素。

```
<div id="status">Move the mouse on me!</div>
```

```
window.onload = function() {
$("#status").observe("mousedown", showCoordinates);
$("#status").observe("mouseover", showCoordinates);
$("#status").observe("mouseup", showCoordinates);
};

// Called when any of several mouse events occurs on the status area.
function showCoordinates(event) {
$("status").innerHTML = "A " + event.type + " event occurred at (" +
event.pageX + ", " + event.pageY + ")";
}
```

![](img/b9238616310716971170a44e5b96fc70_431_1.png)

### 示例 11.5 使用鼠标事件对象

您可以询问鼠标事件对象一些其他内容，但方式不太标准。例如，事件存储了对其发生所在元素的引用，但这在各浏览器之间不标准。Firefox 将其称为 target，而其他浏览器将其称为 srcElement。您还可以询问鼠标事件按下了哪个按钮，如果是与按钮相关的事件（例如 click 或 mousedown）。要检查的属性称为 button，但其值在各浏览器之间不标准。Firefox 将左键值设为 0；IE 将其设为 1。表 11.5 列出了这些标准化程度较差的鼠标事件属性。我们建议您不要使用它们（Prototype 提供了获取此信息的更好方法，稍后我们将看到）。

像这样的浏览器不兼容性令人沮丧。取决于您想要做什么，如果不在 JS 代码中通过检查 navigator.appName 来测试用户使用的浏览器，要使事情在所有浏览器中工作可能非常困难。但如果可能，我们希望避免这样做，因为这会创建脆弱的脚本，可能无法在未来或我们未检查的浏览器中工作。

| 属性名 | 描述 |
|---|---|
| button | 如果有，按下/释放了哪个鼠标按钮；IE 对左/右/中按钮返回 1/2/4（非标准）；Firefox/其他对左/右/中按钮返回 0/1/2 |
| layerX, layerY | 等同于 pageX/Y；非标准，请勿使用 |
| srcElement | 触发事件的元素；在 Firefox 中无效 |
| target | 触发事件的元素；仅限 Firefox |

### 表 11.5 JavaScript 鼠标事件属性（非标准且不推荐）

Prototype 尝试通过向所有事件对象添加一组新方法来帮助我们，如表 11.6 所示。我们建议使用这些方法，因为这有助于您避免表 11.5 中的非标准属性。isLeftClick 方法可帮助您确定性地测试是按下了左键还是右键。element 方法可确定性地返回事件发生所在的元素（尽管我们不经常使用该方法，因为通常这存储相同的信息）。

| 方法名 | 描述 |
|---|---|
| isLeftClick() | 如果此事件是左键单击，则为 true（替代 button、which） |
| pointerX(), pointerY() | 相对于整个文档的坐标（与 pageX、pageY 相同） |

### 表 11.6 Prototype 的鼠标事件方法

示例 11.6 演示了这些方法中一些方法的用法。请注意，与 Prototype 的所有功能一样，这些是方法而不是属性，因此调用时必须写 ()。

```
function handleClick(event) {
 if (event.isLeftClick() && event.pointerX() < 100) {
 alert("You clicked on this element: " + event.element());
 }
}
```

### 示例 11.6 使用 Prototype 的事件方法

## 示例程序：重访彩色方块

在上一章中，我们编写了一个程序来随机创建 50x50px 的方块，并允许用户单击每个方块将其移动到视图顶部。让我们重新访问该页面并添加

