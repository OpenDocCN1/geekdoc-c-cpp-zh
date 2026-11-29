
运行此脚本后，点击复选框（这对应于切换其 `checked` 属性）将通过其 `disabled` 属性相应地启用或禁用 `Category` 下拉菜单。`handleCheckClick` 是复选框 `mouse click` 事件的事件处理程序。这个特定的事件处理程序说明了这些函数的另一个独特属性：当由事件调用时，某些属性会被重新赋值。`this` 被设置为指向触发该事件的 DOM 元素，因此我们可以使用 `this.checked`，而无需先调用 `getElementById`。此外，尽管本示例中未使用，`event` 被设置为一个表示事件本身的对象。这些事件对象保存有关刚刚发生的事件的补充信息。可用的信息取决于事件类型。例如，对于鼠标事件，你可能想知道事件的鼠标坐标。对于按键事件，你可能想知道当时是否按住了 Shift 键。你可以查阅动态 HTML/DOM/JavaScript 参考网站，以获取可用事件的完整列表，以及它们在相应事件对象中提供的信息。

下面是另一个脚本，它展示了一些更多的标准事件，包括在事件处理程序调用中访问前面提到的事件对象：

```javascript
/* Eliminates all nondigits from the given string. */
var restrictToDigits = function(string) {
    return string.replace(/[^\d]/g, "");
};

/* Checks if the given value is all digits. */
var isAllDigits = function(string) {
    return string.match(/^[\d]+$/);
};

/* Rejects nondigit keypresses. */
var handleInputKeyPress = function() {
    // Yes, this is slightly overkill because we are sure to have
    // a one-character string, but it still works.
    if (!isAllDigits(String.fromCharCode(event.charCode))) {
        event.preventDefault();
    }
};

/* Rejects nondigits in this.value, and reselects the text field. */
var handleInputBlur = function() {
    if (!isAllDigits(this.value)) {
        alert("Sorry, only 0-9 are allowed here.");
        this.value = restrictToDigits(this.value);
        this.select();
    }
};

document.getElementById("input1").onkeypress = handleInputKeyPress;
document.getElementById("input2").onblur = handleInputBlur;
```

运行此脚本后，尝试在页面的 *输入 1* 和 *输入 2* 字段中输入值。如果一切顺利，*输入 1* 现在应只接受数字 0 到 9，所有其他字符都会被拒绝。完成此任务的方式揭示了事件机制的一个新方面：*事件传播*。“正常”的按钮点击、文本字段编辑和其他活动实际上也是由事件处理程序完成的——它们是自动“安装”在 DOM 节点中的*默认处理程序*。此外，元素可以位于元素内部——父元素可能具有某个事件的事件处理程序，但其子元素没有。这就是*传播*发挥作用的地方：触发时，事件首先传递给自定义处理程序（如果有）。自定义处理程序之后是该“最近”元素的默认处理程序；当没有默认处理程序时（例如对于通常“惰性”的元素，包括段落或标题），事件然后传递给元素的父元素，依此类推，直到*某个东西*处理它或到达 DOM 树的根节点。

关于事件传播还有更多细节和注意事项（特别是在浏览器之间的差异方面），但与其他领域一样，本书不是讨论它们的地方。归根结底，无论是由脚本分配还是默认安装，多个处理程序都有机会响应事件。

对于文本输入字段，按键的默认处理程序会将所按键表示的字符插入字段中。在我们的数字限制器的情况下，我们并不总是希望发生这种情况；我们希望只有*数字*被输入到文本字段中。这就是 preventDefault 函数发挥作用的地方。调用此函数会告诉 JavaScript“就在这里停止”——换句话说，不要将事件*传播*到默认事件处理程序。因此，当我们的自定义处理程序捕获到非数字时，preventDefault() 会将它们视为从未发生过（从*输入 1* 的默认按键事件处理程序的角度来看）。

*输入 2* 也将只接受数字 0 到 9，但仅在你按 Tab 键离开该字段或单击另一个控件后才检查是否符合此标准。如果*输入 2* 中的值包含 0–9 以外的任何内容，当该字段失去*焦点*（即，它不再是按键的目标）时，你会收到相应的警报消息。焦点的变化（即，成为或不再是按键的接收者）与鼠标点击或按键一样是一种事件。当元素获得焦点（例如，通过 Tab 键进入或单击它）时，会发生 onfocus 事件。当元素*失去*焦点（例如，通过 Tab 键离开或单击另一个元素）时，动态 HTML 通过调用 onblur 来玩一点文字游戏（即，“focus”的反义词是“blur”——明白了吗？）。

当然，你（几乎）从未见过由用户输入并运行的代码所分配的事件处理。相反，我们使用的动态网页“就是知道”如何处理事件。实质上，这些页面所做的事情与你刚才所做的没有什么不同。相反，这些小型事件脚本已经作为网页文件的一部分包含在内，包括将它们编码为 HTML 标签属性的选项。

要查看直接在页面的 HTML 源代码中设置的事件处理，请访问 http://javascript.cs.lmu.edu/boxes。此页面显示了一些 HTML 框，你可以拖动它们。当鼠标滚过它们时，它们也会“亮起”。如果你查看 boxes.html 的 HTML 源代码，你会看到这样的标签：

```
<div id="box"
     class="box"
     style="left: 100px; top: 100px; width: 200px; height: 150px;"
     onmouseover="highlight(this);"
     onmouseout="unhighlight(this);"
     onclick="startHere(this, event);"
     onmouseup="endHere(this, event);">Hello world!</div>
```

这些标签展示了如何将事件处理程序脚本写入 HTML 源代码。每个已知的用户界面事件都有一个对应的 HTML 属性，例如 onclick、onmouseout、onmouseover、onkeydown 等等，其内容或值应为 JavaScript 代码。当用户对 HTML 元素执行某些操作（例如，在其上按住鼠标按钮）时，Web 浏览器会检查该操作是否已通过相应的 on-whatever 属性与脚本关联。如果存在这样的脚本，则会调用它，之后事件会被传播以进行默认处理（例如，填充文本字段、高亮显示选择），除非另有要求（回想一下前面提到的 preventDefault）。

有了事件，动态 HTML 就完善成了一个完整、自包含的包。当你访问动态 HTML 网站时，Web 浏览器会加载 HTML 源代码。此源代码会作为网页显示给用户，同时作为 document 对象暴露给 JavaScript。当用户阅读网页时，他或她可能会移动鼠标、单击某处、按下某个键或做其他事情。如果这些事件中的任何一个已与脚本关联，那么浏览器就会运行该脚本。十有八九，脚本会访问 DOM 并以某种方式操作它，通过更改某个值或添加/删除元素。脚本完成后，用户又回到查看网页，而该网页现在与浏览器最初读取的网页不同。循环继续，直到用户请求新的网页。然后循环重新开始。这些事件循环无限进行，直到用户退出 Web 浏览器。

## 5.2.4 打包动态 HTML 网站

虽然本书所呈现的内容之外肯定还有更多内容，但（1）用于直接读取和/或写入网页内容的 DOM，加上（2）用于响应网页中用户活动的事件，这些核心思想构成了动态 HTML 的基础。在我们超越这一基础之前，让我们稍作休息，快速检查一下这种 HTML/JavaScript 组合是如何交付给 Web 浏览器的。

在上一节中，事件处理程序被指定为直接设置在 HTML 标签内的 JavaScript 片段。这是将 JavaScript“引入”网页的一种方式。另外两种机制也常用于此目的：

-   将 JavaScript 直接包含在 HTML 内容中
-   链接到单独下载的 JavaScript 文件

这两种机制实际上都使用同一个 HTML 标签：*script*。根据你使用该标签的方式，浏览器要么调用网页中直接找到的 JavaScript，要么加载单独的文件然后运行它。

以下是 *script* 的“直接包含”版本：

```
<script type="text/javascript">
    var displayMessage = function(message) {
        document.getElementById("message").innerHTML = message;
    };
</script>
```

当 Web 浏览器到达网页的这一部分时，它会执行包含的代码。在这个特定示例中，结果应该是 *displayMessage* 函数的定义。后续的 *script* 标签以及事件处理程序现在将能够根据需要调用此函数。

要引用单独的文件，需要向 *script* 标签添加一个 *src* 属性：

```
<script type="text/javascript" src="messageUtilities.js"></script>
```

遇到此标签后，Web 浏览器将从与原始 HTML 相同的位置下载 *messageUtilities.js* 中的 JavaScript 代码，然后执行该文件的内容。例如，如果 *messageUtilities.js* 定义了一个 *emailMessage* 函数，那么加载 *messageUtilities.js* 文件后，该函数将被定义。如果 *messageUtilities.js* 定义了一个顶级 *timestamp* 变量，那么该变量将可被该网页中的任何其他 JavaScript 代码访问。
