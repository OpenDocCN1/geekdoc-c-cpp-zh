

```javascript
var container = Raphael(document.getElementById("spinner"), 125, 125);
var spinner = container.image("images/spinnerBW.svg", 0, 0, 125, 125);
```

使用这段代码，当地理位置代码开始运行时，spinner 图像将出现，并一直旋转直到地图显示。

## 使用 Raphaël 旋转 Spinner

现在我们已经有了容器，并且 spinner SVG 图像已绘制其中，我们想要对图像添加动画使其旋转。Raphaël 内置了通过 animate 方法实现的动画功能。不过，在使用此方法之前，我们首先需要告诉它要对哪个属性添加动画。由于我们要旋转图像，我们将创建一个对象来指定希望旋转多少度。

我们创建一个名为 attrsToAnimate 的新对象，指定我们要对旋转添加动画，并且希望旋转到 720 度（两圈完整旋转）。实现方法是将 transform 属性的值设置为 'r720'，其中 "r" 表示该转换是旋转：

```javascript
var container = Raphael(document.getElementById("spinner"), 125, 125);
var spinner = container.image("images/spinnerBW.png", 0, 0, 125, 125);
var attrsToAnimate = { transform: "r720" };
```

最后一步是调用 animate 方法，并指定动画持续的时间。在我们的例子中，我们将让它最多运行 60 秒。由于 animate 以毫秒为单位接受值，我们将传递 60000：

```javascript
var container = Raphael(document.getElementById("spinner"), 125, 125);
var spinner = container.image("images/spinnerBW.png", 0, 0, 125, 125);
var attrsToAnimate = { transform: "r720" };
spinner.animate(attrsToAnimate, 60000);
```

太棒了！现在我们有一个旋转的进度指示器，可以在地图加载时让访客了解情况。不过，仍有一个问题：地图加载完成后它依然存在。我们可以通过在现有的 displayOnMap 函数开头添加一行来修复这个问题：

```javascript
function displayOnMap(position) {
  document.getElementById("spinner").style.display = "none";
}
```

这一行将 spinner 元素的 display 属性设置为 none，从而有效地隐藏 spinner div 以及我们加载到其中的 SVG 图像。

## Canvas 与 SVG

现在我们已经了解了 canvas 和 SVG，你可能会问自己应该使用哪个？答案是：这取决于你在做什么。

canvas 和 SVG 都允许你绘制自定义形状、路径和字体。但各自的独特之处是什么？

Canvas 允许像素操作，就像我们将视频从彩色变为黑白时所做的那样。Canvas 的一个缺点是它以所谓的 **即时模式** 运行。这意味着，如果你想向 Canvas 添加更多内容，你无法简单地在现有内容上添加。每次绘制完一个形状后，Canvas 就无法再访问该形状，因为它不会作为可修改的对象持久化。因此，如果你想在已经绘制的内容上添加新内容，就必须从头重新绘制新形状。尽管如此，Canvas 确实允许你将创建的图像保存为 PNG 或 JPEG 文件。

此外，你无法通过 DOM 访问在 Canvas 上绘制的内容。正因为如此，Canvas 比 SVG 快得多（这里有一个速度比较<sup>13</sup>），如果你想设计一个需要大量动画的游戏，Canvas 通常是更好的选择。

相比之下，你绘制到 SVG 的内容可以通过 DOM 访问，因为它的模式是 **保留模式**，这意味着图像的结构被保存在描述它的 XML 文档中。SVG 目前还拥有一组更完整的工具来帮助你使用它，例如 Raphaël 库和 Inkscape。但是，由于 SVG 是一种文件格式——而不是一组允许你在表面上动态绘制的方法——你无法像操作 Canvas 上的像素那样操作 SVG 图像。例如，使用 SVG 将我们的彩色视频转换为黑白（就像我们使用 Canvas 做的那样）是不可能的。

总结来说，如果你需要将像素绘制到屏幕上，并且不关心检索和修改形状的能力，那么 Canvas 可能是更好的选择。另一方面，如果你需要能够访问和更改图形的特定方面，SVG 可能更合适。

## 拖放

本章我们花了不少时间专注于使用代码进行绘制。现在让我们稍微转换一下思路，看看一个可以用来为网站添加一些有趣用户交互的 API，即 Drag and Drop API。这个 API 允许我们指定某些元素是可拖动的，然后指定当这些可拖动元素被拖过或放置到页面上其他元素时应该发生什么。

Drag and Drop 在以下浏览器中受支持：

- Chrome、Firefox 和 Safari 的所有最新版本
- Internet Explorer 7.0+ 部分支持（IE10 不允许设置拖动图像，但支持所有其他功能）
- Opera 12+

该 API 不受 Android 支持。在 iOS 中，它也是设计上不支持的，因为 Apple 指导你改用 DOM Touch API。<sup>14</sup>

使用 Drag and Drop 可以实现两种主要功能：将文件从计算机拖入网页（结合 File API），或者将元素拖入同一页面上的其他元素。在本章中，我们将重点介绍后者。

> **将 Drag and Drop 与 File API 结合使用**
> 如果你想了解如何将 Drag and Drop 与 File API 结合使用，以便让用户将文件从桌面拖到你的网站上，Mozilla 开发者网络提供了一份出色的指南。<sup>15</sup> 所有现代浏览器都支持 File API。<sup>16</sup>

向页面添加拖放功能有几个步骤：

- 1. 将 draggable 属性设置在你希望可拖动的任何 HTML 元素上。
- 2. 为任何可拖动的 HTML 元素添加 dragstart 事件的事件监听器。
- 3. 为任何你希望接受放置项目的元素添加 dragover 和 drop 事件的事件监听器。

## 喂养 WAI-ARIA 猫

为了给页面增添一些乐趣和趣味，让我们添加几张老鼠图片，以便可以将它们拖到猫的图片上，观看猫的反应并将它们“吃掉”。在你开始担心（或致电防止虐待动物协会）之前，请放心，我们指的当然是计算机鼠标。我们将使用 OpenClipArt 上的另一张图片作为我们的老鼠。<sup>17</sup>

第一步是将这些新图片添加到我们的 index.html 文件中。我们还会为每个老鼠图片设置一个 ID：

```html
<article id="ac3">
<h1>Wai-Aria? HAHA!</h1>
<h2>Form Accessibility</h2>

<img src="images/cat.png" alt="WAI-ARIA Cat">

<div class="content">
<p id="mouseContainer" class="mc">
<img src="images/computer-mouse-pic.svg"
alt="mouse treat" id="mouse1" draggable="true">
<img src="images/computer-mouse-pic.svg"
alt="mouse treat" id="mouse2" draggable="true">
<img src="images/computer-mouse-pic.svg"
alt="mouse treat" id="mouse3" draggable="true">
</p>
```

我们将 "mouseContainer" div 的文本设置为居中对齐（假设支持拖放，这就是 .draganddrop 类正在检查的内容）：

```css
.draganddrop .mc {
  text-align: center;
}
```

图 12.15 显示了我们图片的初始状态。

![](img/2b138c20966528ff3745bbe6412f8a7f_372_0.png)

图 12.15. 三只小老鼠，准备被喂给 WAI-ARIA 猫

### 使元素可拖动

下一步是使我们的图片可拖动。为此，我们向它们添加 draggable 属性，并将值设置为 true：

```html
<img src="images/computer-mouse-pic.svg" width="30"
alt="mouse treat" id="mouse1" draggable="true">
<img src="images/computer-mouse-pic.svg" width="30"
alt="mouse treat" id="mouse2" draggable="true">
<img src="images/computer-mouse-pic.svg" width="30"
alt="mouse treat" id="mouse3" draggable="true">
```

> **draggable 不是布尔属性！**
> 
> 请注意，draggable *不是* 布尔属性，因此你必须显式地将其设置为 true。

既然我们已将 draggable 设置为 true，就必须在每个图片上设置 dragstart 事件的事件监听器。我们需要对包含计算机鼠标图片的所有三个 img 元素都这样做。因此，我们首先使用 querySelectorAll 获取所有父元素 ID 设置为 mouseContainer 的 img 元素：

```javascript
var mice = document.querySelectorAll("#mouseContainer img");
```

接下来，我们将遍历 mice 变量中包含的所有 img 元素，并为每个计算机鼠标添加 dragstart 事件的事件监听器：

```javascript
var mouse = null;
for (var i=0; i < mice.length; i++) {
    mouse = mice[i];
    mouse.addEventListener('dragstart', function (event) {
        // handle the dragstart event
    });
}
```

## DataTransfer 对象

DataTransfer 对象是 Drag and Drop API 中概述的一种对象类型。这些对象允许我们设置和获取关于正在拖动的元素的数据。具体来说，DataTransfer 让我们定义两条信息：

- 我们正在保存的可拖动元素的数据类型
- 数据本身的值

在我们可拖动的老鼠图片的例子中，我们希望能够存储这些图片的 ID，以便知道正在拖动哪张图片。

