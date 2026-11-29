

| 选项名称 | 类型 | 描述 |
| :--- | :--- | :--- |
| handle | 元素或字符串 | 用于“拖动”Draggable 对象的元素引用或 id；默认为 Draggable 元素本身。 |
| revert | 布尔值、字符串或函数 | 如果设置为 true，拖动结束时元素将返回其原始位置；如果为 false，元素始终保持在拖动到的位置。如果设置为 "failure"，仅当元素被移入可放置区域时才保持在拖动到的位置；否则返回其原始位置。可放置区域必须定义 onDrop。也可以是回调函数。 |
| snap | 布尔值、整数或函数 | 如果设置为 false，则不发生吸附。如果设置为整数，则使用该整数作为水平和垂直吸附的最小增量值。如果设置为函数，则使用其返回值进行吸附。 |
| zindex | 整数 | 可拖动项的 z-index；默认为 1000。 |
| constraint | 字符串 | 如果设置为 "horizontal" 或 "vertical"，拖动将仅限于水平或垂直方向进行。 |
| ghosting | 布尔值 | 如果为 true，则克隆元素并拖动克隆体，直到克隆体被放置前原始元素保持原位。默认为 false。 |
| starteffect, endeffect | 效果 | 元素开始或停止拖动时使用的视觉效果。默认为 Effect.Opacity。 |
| scroll | 元素 | 指定在到达边界时要滚动的元素；默认关闭。例如，如果希望在拖动到窗口边缘时浏览器滚动，则设置为 window。 |

## 可放置目标元素

Scriptaculous 中“可放置”的含义与其语言内涵并不完全一致：可放置元素并不是“可被放置的东西”，而是对被放置在其上的可拖动对象做出反应的区域。你可以将可放置元素视为可拖动项的放置区域或着陆垫。当可拖动元素被拖动到可放置区域时，该区域要么“接受”该对象，要么忽略它；可拖动元素和可放置元素的各种设置定义了对象在被接受或失败时会发生什么。

可放置元素的语法与我们过去看到的也略有不同。要声明一个区域为可放置，请将元素添加到全局 Droppables 对象中。

```
Droppables.add(element or id, [options]);
```

## 示例 10.28 创建可放置元素的语法模板

这也可以将标准匿名选项对象作为参数，可用的选项和回调列表如表 10.18 所示。

| 选项名称 | 类型 | 描述 |
| :--- | :--- | :--- |
| accept | 字符串或数组 | 可放置元素仅接受具有一个或多个这些类的可拖动元素。 |
| hoverclass | 字符串 | 当被接受的可拖动元素悬停在其上时，可放置元素将具有这个额外的 CSS 类。注意：你 _必须_ 将 CSS 规则定义为 #id.classname 才能使其工作。仅写 .classname 可能无效。 |
| greedy | 布尔值 | 如果为 true，则不查找可拖动元素下方的其他可放置元素 |

| 回调名称 | 描述 |
| :--- | :--- |
| onHover | 当可拖动元素移动到可放置元素上方且该可放置元素会接受它时调用。接受可拖动元素和可放置元素作为参数。 |
| onDrop | 当可拖动元素在可放置元素上方释放且该可放置元素接受它时调用。将可拖动元素和可放置元素作为参数。如果可放置元素要接受 revert 为 "failure" 的可拖动对象，则需要定义 onDrop。 |

表 10.18 可放置选项和回调

可拖动元素和可放置元素应始终定义高度和宽度。因此，大多数可拖动元素是块级元素，但 img 元素具有隐式定义的高度和宽度，也可以使用。

## 示例程序：纸娃娃

拖放的一个有趣应用是纸娃娃页面。纸娃娃的衣服和配饰是可拖动元素（带透明背景的图片），而娃娃本身（另一张图片）是可放置区域。我们希望的页面外观如图 10.2 所示。

![](img/b9238616310716971170a44e5b96fc70_418_0.png)

图 10.2 纸娃娃预期外观

首先编写 HTML 代码。页面分为两个部分：娃娃图片和衣服图片。我们为每个部分创建 div，用 id 标记它们，并用相应的图片填充这些 div。为了使页面更有条理，我们添加 CSS 样式将娃娃浮动到左侧，并允许衣服围绕它环绕。我们为娃娃添加灰色边框和背景，以及 20px 的外边距以美观。（我们本来需要担心衣服和配饰的 z-index，但我们特意选择了不重叠的配饰以避免此问题。）

```html
<div id="dollbody">
 <img src="body.png" alt="doll body"/>
 </div>
 <div id="dollcloset">
 <img src="blackhair.png" alt="black hair" />
 <img src="blondehair.png" alt="blonde hair" /> <br />
 <img src="bluedress.png" alt="blue dress" />
 <img src="reddress.png" alt="red dress" />
 <img src="casual.png" alt="casual" /> <br />
 <img src="shoes.png" alt="shoes" />
 </div>
```

```css
#dollbody {
 background-color: #FCFCFC;
 border: solid 2px gray;
 float: left;
 height: 616px; /* dimensions of image */
 margin: 20px;
 width: 388px;
}
```

## 示例 10.29 纸娃娃 HTML/CSS 代码

现在编写并附加 JavaScript 代码。首先使衣服可拖动。为此，使用 $$ 函数获取 dollcloset 区域中的所有 img 元素，然后为每个 img 元素构造一个新的 Draggable 对象。

```javascript
window.onload = function() {
 var clothes = $$("#dollcloset img");
 for (var i = 0; i < clothes.length; i++) {
 new Draggable(clothes[i]);
 }
};
```

## 示例 10.30 使衣服可拖动

仅需这几行代码，我们程序的大部分功能就已完成：你可以将衣服拖放到娃娃上。太棒了！

但在庆祝之前，让我们对程序做一些改进。如果娃娃买了太多衣物，我们刚写的代码中一个微妙的错误就会显现出来，假设娃娃的衣柜里有 50 件不同的连衣裙。如果我们想让娃娃试穿第 50 件连衣裙，就必须滚动到页面底部，导致娃娃位于屏幕顶部之外。但当我们尝试将第 50 件连衣裙拖回娃娃处时，就会卡住：到达边界时窗口不会滚动。要修复此问题，必须将 scroll 选项设置为 window。（注意我们指的是 window DOM 对象，而不是字符串设置。）

```javascript
window.onload = function() {
 var clothes = $$("#dollcloset img");
 for (var i = 0; i < clothes.length; i++) {
 new Draggable(clothes[i], {
 scroll: window
 });
 }
};
```

## 示例 10.31 修订后的可拖动代码

我们还想做的另一项改进是改善衣物的组织方式。目前，我们可以随意移动衣物，很快就会使屏幕杂乱，导致衣物选择难以查看。我们可以通过限制可拖动对象的移动来改进这一点：如果可拖动元素被移动到可放置区域（即娃娃身体），则该元素应可自由移动；否则，它应返回原来的位置。

可以通过在可拖动元素上设置 revert 选项来实现这种移动行为。当 revert 设置为 true 时，拖动后元素将返回其原始位置。不过，我们不希望元素始终还原——相反，我们将 revert 设置为 "failure"，这是一个特殊字符串，告诉 Scriptaculous 仅当元素被拖放到并被可放置区域接受时才让其保持在拖放位置。

因此，我们还必须将 dollbody 元素注册为可放置区域。我们通过调用 Droppables 对象的 add 方法并将 dollbody id 传递给该方法来实现这一点。

最后，我们还必须为可放置元素定义 onDrop 回调方法。这是 Scriptaculous 的一个愚蠢特性：除非定义了可放置元素的 onDrop 回调方法，否则它不会接受任何可拖动对象。这似乎是一个 bug，希望在未来的 Scriptaculous 版本中得到修复。目前，我们只需将 onDrop 设置为一个空的匿名函数。

```javascript
window.onload = function() {
 var clothes = $$("#dollcloset img");
 for (var i = 0; i < clothes.length; i++) {
 new Draggable(clothes[i], {
 scroll: window,
 revert: "failure"
 });
 }
};

Droppables.add("dollbody", {
 onDrop: function() {} // hack so that Droppables accept Draggables
 });
};
```

## 示例 10.32 最终纸娃娃代码

## 可排序列表

Scriptaculous 库还提供了通过拖放列表项将列表设为“可排序”的手段。该行为在 Sortable 类中实现，你可以通过调用 Sortable 的 create 方法为列表赋予此行为。该方法将可排序项的父元素作为参数，例如列表的 ul 或 ol 的引用。（从技术上讲，Sortable 可用于使任何容器的子元素通过拖放变为可排序，但在这本书中我们将

