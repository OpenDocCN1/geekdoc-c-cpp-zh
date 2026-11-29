

// create a new <h2> node
var newHeading = document.createElement("h2");
newHeading.style.color = "green";
newHeading.innerHTML = "This is a heading";
```

### 示例 9.42 创建新的 DOM 节点对象

仅创建一个节点并不会让它在页面上显示。你必须通过将新创建的节点添加到页面上某个现有元素的子列表中，来显式地将其添加到页面。DOM 元素对象具有用于更改其子列表的以下方法，如表 9.15 所示。

| 方法名 | 描述 |
|---|---|
| appendChild(node) | 将给定节点放在该节点子列表的末尾 |
| insertBefore(new, old) | 将给定新节点放在该节点子列表中 old 之前 |
| removeChild(node) | 从该节点子列表中移除给定节点 |
| replaceChild(new, old) | 用新节点替换给定子节点 |

### 表 9.15 用于添加节点的 DOM 节点方法

示例 9.43 中的代码在每次点击按钮时向现有 div 添加一个段落。

```
<div id="paragrapharea">
<button id="add">Add a paragraph</button>
</div>
```

```
window.onload = function() {
var button = document.getElementById("add");
button.onclick = addParagraphClick;
};
```

```
function addParagraphClick() {
var paragraph = document.createElement("p");
paragraph.innerHTML = "All work and no play makes Jack a dull boy";
var area = document.getElementById("paragrapharea");
area.appendChild(paragraph);
}
```

![](img/b9238616310716971170a44e5b96fc70_385_0.png)

### 示例 9.43 向页面添加节点

## 自我检查

- 13. 各种 DOM 对象之间是如何连接的？

- 14. DOM 节点的三种类型是什么？哪些类型出现在其他节点的子节点和兄弟节点列表中？

- 15. 考虑以下代码片段。footer 节点有多少个子节点，它们是什么？它有多少个兄弟节点，它们是什么？

```
<p>This paragraph won't be affected!</p>
<div id="footer">
<p>1234 Street</p>
<p>Atlanta, GA</p>
</div>
```

- 16. 使用 DOM 遍历页面时，如何避免文本节点并仅关注元素节点？提供了哪些方法来帮助实现此目标？

- 17. 如何获取页面中 id 为 container 的 div 内、具有 CSS 类 story 的所有段落（p）元素的 DOM 对象？

- 18. 假设页面有一个 id 为 main 的 div。编写 JavaScript 代码，将该 div 中的每个列表项（li）更改为使用斜体字体。

- 19. 假设页面有一个 id 为 main 的 div。编写 JavaScript 代码，在该 div 顶部插入一个新的 h1 标题，文本为 "Welcome to my page!"。

- 20. 假设页面有一个 id 为 main 的 div。编写 JavaScript 代码，从该 div 中删除每隔一个段落。例如，如果该 div 包含六个段落，则应删除第二个、第四个和第六个段落。

## 9.4 案例研究：彩色方块

假设我们要编写一个页面，显示一堆随机颜色和位置的方块。由于它们是随机定位的，有些方块会部分出现在其他方块之上。当用户点击一个方块时，该方块会移到最上方，以便其他方块不会遮挡它。如果用户双击一个方块（或点击一个已经在最上方的方块），该方块将从页面中删除。页面还将有按钮，允许用户添加一个方块或为所有方块选择新的随机颜色。图 9.7 显示了其期望的外观。

![](img/b9238616310716971170a44e5b96fc70_387_0.png)

### 图 9.7 彩色方块的期望外观

我们将把对这个问题的探索分解为以下步骤：

- 1. 为页面创建初始 HTML 和 CSS 代码。
- 2. 使用 JavaScript 代码创建具有随机位置和颜色的方块。
- 3. 实现按钮以添加方块或更改现有方块的颜色。
- 4. 处理点击方块以将其移到前面或删除它们。

### 9.4.1 初始 HTML/CSS 代码

让我们从示例 9.44 所示的 HTML body 代码开始。这个文件没什么内容，因为我们将在 JavaScript 中完成大部分繁重工作。事实上，页面一开始甚至没有任何方块。我们将使用 DOM 创建它们并将其添加到页面。

```
<div id="squarearea"></div>
<div>
<button id="add">Add Square</button>
<button id="colors">Change Colors</button>
</div>
<p>Click a square to move it to the front.</p>
```

### 示例 9.44 方块 HTML 代码

假设每个方块都是一个绝对定位的 50x50px 方形 div，带有 2px 黑色边框。由于我们将在稍后的 JavaScript 代码中创建方块，可以在 DOM 中设置所有这些样式。但由于这些是所有方块共享的通用样式，使用 CSS 设置它们更加整洁。示例 9.45 显示了通用 CSS 代码。该代码还定义了方块区域的整体样式。它是一个 700x300px 的盒子，带有自己的黑色边框。回顾布局章节，我们必须将其 position 设置为 relative，以便内部绝对定位的元素相对于方块区域定位，而不是相对于页面的顶部/左侧。

```
/* Style sheet for colored squares example */
.square {
 width: 50px;
 height: 50px;
 border: 2px solid black;
 position: absolute;
}

#squarearea {
 width: 700px;
 height: 300px;
 border: 2px solid black;
 position: relative;
}
```

![](img/b9238616310716971170a44e5b96fc70_388_0.png)

点击方块将其移到前面。再次点击将其删除。

### 示例 9.45 方块 CSS 代码

### 9.4.2 创建方块

当页面加载时，我们希望创建随机数量的方块；假设所需范围是 30 到 50 个方块（包含）。要生成该范围内的随机数，可以调用 Math.random 函数并将其乘以随机范围的大小（50 - 30 + 1 = 21），然后加上范围的最小值（30）。

```
var squareCount = parseInt(Math.random() * 21) + 30;
```

我们希望一个循环来创建 squareCount 个随机定位和着色的形状。我们希望创建许多 div 并给它们随机位置。这些 div 中的每一个都将使用我们刚刚定义的 CSS 类 square。我们将在这里使用 document.createElement 来创建每个 div。以下代码可让我们入门：

```
var square = document.createElement("div");
square.className = "square";
```

方块必须随机定位和着色。暂时忽略颜色，先全部设为白色，专注于位置。要定位方块，必须将其 left 和 top 样式属性设置为 700x300px squarearea 范围内的随机值。由于方块大小为 50px，这意味着我们在 0 到 650 之间选择随机的 left x 值，在 0 到 250 之间选择随机的 y 值。回顾一下，left 和 top 等属性是字符串，值后面必须带有单位。我们不将 left 设置为 346，而是将其设置为 "346px" 这样的字符串。例如：

```
square.style.left = parseInt(Math.random() * 650) + "px";
```

一旦设置好新方块的各种属性，我们就通过调用其 DOM 对象的 appendChild 方法将其添加到 squarearea。示例 9.46 显示了完整代码。加载页面后，我们现在可以看到几个随机定位的透明矩形，如预期所示。

```
window.onload = function() {
    var squareArea = document.getElementById("squarearea");
    var squareCount = parseInt(Math.random() * 21) + 30;
    for (var i = 0; i < squareCount; i++) {
        var square = document.createElement("div"); // create a square
        square.className = "square";
        square.style.left = parseInt(Math.random() * 650) + "px";
        square.style.top = parseInt(Math.random() * 250) + "px";
        squareArea.appendChild(square);
    }
});
```

![](img/b9238616310716971170a44e5b96fc70_389_0.png)

点击方块将其移到前面。再次点击将其删除。

### 示例 9.46 随机定位的方块

接下来，让我们给每个方块赋予随机颜色。生成随机颜色是一项有用的通用能力，因此让我们创建一个 getRandomColor 函数，它返回一个随机颜色字符串，例如 "#f08a7c"。我们只需要在 0-9 或 a-f 范围内选择 6 个字符。实现此目的的一个巧妙技巧是

