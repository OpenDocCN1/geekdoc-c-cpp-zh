

## 9.2 DOM 元素对象

在之前的示例中，我们已经见过页面元素的 DOM 对象。但我们与这些对象的交互非常有限：我们为 `span` 元素设置了 `innerHTML`，并与文本框的 `value` 进行了交互。这些 DOM 对象实际上包含丰富的其他属性和方法，我们可以在 JavaScript 代码中使用它们。在本节中，我们将探索 DOM 对象的一些基本功能及其交互方式。我们将在下一章中更详细地探讨 DOM 交互。

### 9.2.1 与文本交互

我们在 DOM 对象上想要执行的大部分操作涉及获取、操作和设置文本。元素内部的文本可以作为字符串访问，我们可以使用上一章展示的字符串方法来操作这些字符串。但是，访问元素文本的方式因元素而异，因此值得在此讨论。还有与文本内容相关的一些浏览器不兼容问题。

更改元素内部文本的 ECMAScript 标准方式是设置其 `textContent` 属性。该属性得到所有符合标准的浏览器支持，但不幸的是不被 Internet Explorer 支持，后者使用名为 `innerText` 的非标准属性。由于这个丑陋的不兼容性，迄今为止在本教材中，我们改用 `innerHTML` 属性来设置文本。尽管 `innerHTML` 目前不是 ECMAScript 标准的一部分，但它将包含在下一版 ECMAScript 标准中，并且已得到所有主流浏览器的支持。这些属性在表 9.9 中进行了总结。

| 属性名称 | 描述 | 支持 |
|---|---|---|
| innerHTML | 节点内的文本和/或 HTML 标签 | 所有浏览器（非标准） |
| innerText | 节点内的文本（不含 HTML 标签） | 仅 IE |
| textContent | 节点内的文本（不含 HTML 标签） | 除 IE 之外的所有浏览器 |
| value | 表单控件内的文本值 | 所有浏览器 |

表 9.9 用于获取文本/HTML 内容的各种 DOM 属性

例如，要将 id 为 `error` 的段落设置为显示特定的错误消息，你可以编写以下代码，该代码适用于符合标准的浏览器：

```
var errorArea = document.getElementById("error");
errorArea.textContent = "Error: Missing last name";
```

如果你希望代码在包括 Internet Explorer 在内的所有浏览器上工作，你可以编写：

```
// more cross-browser compatible
var errorArea = document.getElementById("error");
errorArea.innerText = errorArea.textContent = "Error: Missing last name";
```

我们觉得双重赋值很麻烦，因此改用 `innerHTML` 属性来设置文本。从技术上讲，设置 `textContent` 在风格上更正确，但浏览器兼容性问题使其对我们来说过于繁琐。

```
// also cross-browser compatible
var errorArea = document.getElementById("error");
errorArea.innerHTML = "Error: Missing last name";
```

innerHTML 属性的一个有趣特性是，它不仅可以用于获取/设置文本内容，还可以用于向页面添加新的 HTML 元素和标签。这种能力非常强大，但可能被滥用，并且通常会导致糟糕的代码。示例 9.19 演示了使用 innerHTML 向页面添加标签。我们强烈不推荐这种风格；我们将在本章后面展示一种更好的风格，即使用名为 document.createElement 的方法向页面添加新元素。

```
// bad code (don't insert HTML tags using innerHTML!)
var div = document.getElementById("mainarea");
div.innerHTML = "<a href=\"foo/bar.html\">Check it out!</a>";
```

### 示例 9.19 滥用 innerHTML

### 示例程序：Shuffler

我们已经看到，要获取和设置大多数普通元素的文本，可以使用前面的属性，例如 innerHTML。如果相关元素是表单控件，例如输入文本框或 textarea，我们则使用 value 属性来访问文本。你也可以通过给 value 赋予一个新字符串，来设置元素中显示的新文本。

假设我们想编写一个页面，让用户在 textarea 中输入多行内容，下方有一个 Shuffle 按钮，点击时会随机重新排列这些行的顺序。示例 9.20 显示了相关的 HTML 代码及其在浏览器中的外观。

```
<h1>Ye Olde Shuffle Tool</h1>
<div>
Items (one per line): <br />
<textarea id="items" rows="10" cols="80"></textarea>
<button id="shuffle">Shuffle It!</button>
</div>
```

古老的洗牌工具

项目（每行一个）

![](img/b9238616310716971170a44e5b96fc70_367_0.png)

### 示例 9.20 Shuffler HTML 代码

这个程序中最棘手的部分可能是数组的实际洗牌算法。由于它既困难，在其他程序中也可能很有用，因此让我们编写一个名为 shuffle 的函数，它接受一个数组作为参数并洗牌该数组的元素。将洗牌算法与 DOM 和事件代码分开，将有助于我们保持代码更整洁并避免错误。

一种简单的洗牌算法是遍历数组的元素，为每个元素选择一个新的随机索引，并将其交换到该索引。为了确保算法相当平衡（即每种元素排列的可能性相同），我们必须确保选择的随机索引大于或等于元素的当前位置。（证明我们的算法是平衡的超出了本教材的范围。）示例 9.21 显示了代码。

```
// Randomly rearranges the elements of the given array.
function shuffle(a) {
    for (var i = 0; i < a.length; i++) {
        // Pick a random index j such that i <= j < a.length - 1
        var j = i + parseInt(Math.random() * (a.length - i));
        // swap the element to that index
        var temp = a[i];
        a[i] = a[j];
        a[j] = temp;
    }
}
```

### 示例 9.21 数组洗牌代码

要让像这样的棘手函数立即正常工作可能很困难。我们建议将 shuffle 函数输入到你的 .js 文件中，然后在 Firefox 中打开页面并弹出 Firebug 控制台。然后声明一个或两个短数组，并在这些数组上调用 shuffle 函数。检查结果以确保它们看起来足够随机。一旦我们确信函数工作正常，就继续编写其余代码。图 9.1 演示了这种技术。

![](img/b9238616310716971170a44e5b96fc70_368_0.png)

### 图 9.1 在 Firebug 控制台中测试 shuffle 函数

现在我们的洗牌算法已实现，可以编写其余代码来附加事件处理程序。当点击 Shuffle 按钮时，我们将从 items 文本区域获取文本，使用其 split 方法将其拆分为行数组，然后在这行数组上调用 shuffle 函数。示例 9.22 显示了代码。

```
window.onload = function() {
    document.getElementById("shuffle").onclick = shuffleClick;
};

function shuffleClick() {
    var items = document.getElementById("items");
    var lines = items.value.split("\n"); // split into lines
    shuffle(lines);
    items.value = lines.join("\n"); // put back into text area
}
```

### 示例 9.22 Shuffler JavaScript 代码

## 9.2.2 调整样式

DOM 可用于修改页面元素的样式和屏幕外观。这是通过 DOM 对象的 style 属性完成的。该属性代表 HTML 元素的 style 特性，并直接连接到该元素的 CSS。style 属性不是字符串，而是一个对象，包含几十个属性，每个属性对应该元素可能的 CSS 属性之一。访问这些属性的语法在示例 9.23 中显示。

```
element.style.property = value; // get value
element.style.property = value; // set value
```

### 示例 9.23 DOM style 属性

对于大多数 CSS 属性，都有一个同名的对应 DOM style 对象属性。例如，假设你的页面中有以下 HTML 代码：

```
<p id="slogan">Eat at Joe's. You can't beat our prices!</p>
```

要将上述段落的文本颜色设置为红色，你可以使用以下 JavaScript 代码：

```
var paragraph = document.getElementById("slogan");
paragraph.style.color = "red";
```

DOM style 属性的名称尽可能与其 CSS 对应属性相似，但有一些小的差异。DOM style 属性中不能包含连字符，因为 - 是 JavaScript 中的减法运算符。在原本会有连字符的地方，DOM 属性名称会将下一个字母大写。例如，CSS 的 background-color 属性在 DOM 中称为 backgroundColor。

表 9.10 列出了 CSS 属性名称与 DOM 属性名称之间映射的几个示例。这显然是一个不完整的列表，因为这里要列出的样式属性太多了。但是本章的参考资料部分指向 W3Schools 网站上的一个页面，其中列出了所有样式属性的完整列表。DOM style 属性的所有值都存储为字符串，如果未设置属性，则值为空字符串 ""。

| CSS 属性名称 | DOM 属性名称 | 示例 |
|---|---|---|
| background-color | backgroundColor | "#ff00dd" |
| border | border | "1em solid red" |
| border-top-width | borderTopWidth | "3px" |
| color | color | "red" |
| float | cssFloat | "left" |
| font-weight | fontWeight | "bold" |
| font-size | fontSize | "12pt" |
| z-index | zIndex | "456" |

表 9.10 DOM style 属性名称

DOM 对象的 style 属性对于设置新样式很有用，但在尝试检查 CSS 中定义的预存在元素样式时存在一些问题，我们将在后面的章节中探讨。在下一章中，我们将学习一种绕过此限制的方法。

