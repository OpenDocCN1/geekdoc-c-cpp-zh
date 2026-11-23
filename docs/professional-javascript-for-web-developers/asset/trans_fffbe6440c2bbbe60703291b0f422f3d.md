
一旦元素被添加到文档树中，浏览器就会立即渲染它。此点之后对元素的任何更改都会立即由浏览器反映。

Internet Explorer 允许 createElement() 的替代用法，允许您指定完整元素（包括属性），如本示例所示：

```
var div = document.createElement('<div id="myNewDiv" class="box"><\/div>');
```

这种用法有助于解决 Internet Explorer 7 及更早版本中动态创建元素的一些问题。已知问题如下：

- 动态创建的 <iframe> 元素无法设置其 name 属性。
- 动态创建的 <input> 元素不会通过表单的 reset() 方法重置（在第 14 章中讨论）。
- 类型属性为 "reset" 的动态创建的 <button> 元素不会重置表单。
- 同名的动态创建单选按钮之间没有关系。同名单选按钮本应是同一选项的不同值，但动态创建的单选按钮会丢失这种关系。

可以通过在 createElement() 中指定标签的完整 HTML 来解决每个这些问题，如下所示：

```
if (client.browser.ie && client.browser.ie <= 7) {
    //create iframe with a name
    var iframe = document.createElement('<iframe name="myiframe"><\/iframe>');
    //create input element
    var input = document.createElement('<input type="checkbox"><\/>');
    //create button
    var button = document.createElement('<button type="reset"><\/button>');
    //create radio buttons
    var radio1 = document.createElement('<input type="radio" name="choice"' +
        ' value="1"><\/>');
    var radio2 = document.createElement('<input type="radio" name="choice"' +
        ' value="2"><\/>');
}
```

与使用 createElement() 的传统方式一样，以这种方式使用它会返回一个可添加到文档并以其他方式增强的 DOM 元素引用。仅在处理 Internet Explorer 7 及更早版本中的这些特定问题之一时才推荐这种用法，因为它需要浏览器检测。请注意，没有其他浏览器支持这种用法。

## Element Children

元素可以有任意数量的子元素和后代，因为元素可以是元素的子元素。childNodes 属性包含元素的所有直接子元素，这些子元素可以是其他元素、文本节点、注释或处理指令。浏览器在识别这些节点方面存在显著差异。例如，请考虑以下代码：

```
<ul id="myList">
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
</ul>
```

在 Internet Explorer 8 及更早版本中解析此代码时，<ul> 元素有三个子节点，每个 <li> 元素一个。在所有其他浏览器中，<ul> 元素有七个元素：三个 <li> 元素和四个表示 <li> 元素之间空白的文本节点。如果删除元素之间的空白，如以下示例所示，所有浏览器都返回相同数量的子节点：

```
<ul id="myList"><li>Item 1</li><li>Item 2</li><li>Item 3</li></ul>
```

使用此代码，所有浏览器都为 <ul> 元素返回三个子节点。使用 childNodes 属性导航子元素时，请务必牢记这些浏览器差异。通常，在执行操作之前需要检查 nodeType，如以下示例所示：

```
for (var i=0, len=element.childNodes.length; i < len; i++) {
    if (element.childNodes[i].nodeType == 1) {
        //perform processing
    }
}
```

此代码循环特定元素的每个子节点，并且仅在 nodeType 等于 1（即元素节点类型）时执行操作。

要获取具有特定标签名的子节点和其他后代，元素还支持 getElementsByTagName() 方法。在元素上使用时，此方法的工作方式与 document 版本完全相同，只不过搜索以该元素为根，因此只返回该元素的后代。在本节前面的 <ul> 代码中，可以使用以下代码检索所有 <li> 元素：

```
var ul = document.getElementById("myList");
var items = ul.getElementsByTagName("li");
```

请记住，之所以有效，是因为 <ul> 元素只有一层后代。如果有更多层级，将返回所有层级中包含的所有 <li> 元素。

## The Text Type

文本节点由 Text 类型表示，包含按字面解释的纯文本，可能包含转义的 HTML 字符但不包含 HTML 代码。文本节点具有以下特征：

- nodeType 是 3。
- nodeName 是 "#text"。
- nodeValue 是节点中包含的文本。
- parentNode 是一个 Element。
- 不支持子节点。

文本节点中包含的文本可以通过 `nodeValue` 属性或 `data` 属性访问，两者包含相同的值。对 `nodeValue` 或 `data` 的任何更改也会反映在另一个中。以下方法允许操作节点中的文本：

- appendData(text) — 将文本追加到节点末尾。
- deleteData(offset, count) — 从位置 offset 开始删除 count 个字符。
- insertData(offset, text) — 在位置 offset 插入文本。
- replaceData(offset, count, text) — 将从 offset 到 offset + count 的文本替换为 text。
- splitText(offset) — 在位置 offset 处将文本节点分割为两个文本节点。
- substringData(offset, count) — 从位置 offset 开始提取文本字符串，直到 offset + count。

除了这些方法之外，`length` 属性返回节点中的字符数。此值与使用 `nodeValue.length` 或 `data.length` 相同。

默认情况下，每个可能包含内容的元素在存在内容时最多有一个文本节点。以下是示例：

```
<!-- no content, so no text node -->
<div></div>

<!-- white space content, so one text node -->
<div> </div>

<!-- content, so one text node -->
<div>Hello World!</div>
```

此代码中的第一个 `<div>` 元素没有内容，因此没有文本节点。开始和结束标签之间的任何内容都意味着必须创建文本节点，因此第二个 `<div>` 元素有一个文本子节点，即使其内容是空白。该文本节点的 `nodeValue` 是一个空格。第三个 `<div>` 也有一个文本节点，其 `nodeValue` 是 "Hello World!"。以下代码允许您访问此节点：

```
var textNode = div.firstChild; //or div.childNodes[0]
```

一旦检索到文本节点的引用，就可以这样更改它：

```
div.firstChild.nodeValue = "Some other message";
```

只要节点当前在文档树中，对文本节点的更改就会立即反映。关于更改文本节点值的另一点是，字符串会进行 HTML 或 XML 编码（取决于文档类型），这意味着任何小于符号、大于符号或引号都会被转义，如本示例所示：

```
//outputs as "Some &lt;strong&gt;other&lt;/strong&gt; message"
div.firstChild.nodeValue = "Some <strong>other</strong> message";
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_380_0.png)

TextNodeExample02.htm

这是在将字符串插入 DOM 文档之前对其进行 HTML 编码的有效方法。

> Internet Explorer 8、Firefox、Safari、Chrome 和 Opera 中的脚本可以访问 `text` 类型的构造函数和原型。

## Creating Text Nodes

可以使用 `document.createTextNode()` 方法创建新文本节点，该方法接受一个参数——要插入节点的文本。与设置现有文本节点的值一样，文本会进行 HTML 或 XML 编码，如本示例所示：

```
var textNode = document.createTextNode("<strong>Hello</strong> world!");
```

创建新文本节点时，会设置其 `ownerDocument` 属性，但直到将其添加到文档树中的节点后才会在浏览器窗口中出现。以下代码创建一个新的 `<div>` 元素并向其中添加一条消息：

```
var element = document.createElement("div");
element.className = "message";
var textNode = document.createTextNode("Hello world!");
element.appendChild(textNode);
document.body.appendChild(element);
```

TextNodeExample03.htm

此示例创建一个新的 `<div>` 元素并为其分配类 "message"。然后创建一个文本节点并将其添加到该元素。最后一步是将元素添加到文档的 body 中，这使得元素和文本节点都出现在浏览器中。
