

使用 setEndBefore() 更改端点，使 range1 的端点出现在 range2 的端点之后（参见图 12-10），因此该方法返回 1。

![](img/aa3758c8bb399783ef1ddf650540c2c3_465_0.png)

## 克隆 DOM 范围

可以通过调用 cloneRange() 方法克隆范围。该方法会创建所调用范围的精确副本：

```
var newRange = range.cloneRange();
```

新范围包含与原范围完全相同的所有属性，且其端点的修改不会以任何方式影响原范围。

## 清理

使用完范围后，最好调用 detach() 方法，该方法将范围与创建它的文档分离。调用 detach() 后，范围可以安全地取消引用，以便通过垃圾回收回收内存。示例如下：

```
range.detach(); //detach from document
range = null; //dereferenced
```

遵循这两个步骤是结束使用范围的最合适方式。一旦分离，范围将无法再使用。

## Internet Explorer 8 及更早版本中的范围

虽然 Internet Explorer 9 支持 DOM 范围，但 8 版及更早版本不支持。不过，更早版本支持一个名为文本范围的类似概念。文本范围是 Internet Explorer 特有的，因此未在任何其他浏览器中实现。这种类型的范围专门处理文本（不一定是 DOM 节点）。createTextRange() 方法可以在少数元素上调用：<body>、<button>、<input> 和 <textarea>。示例如下：

```
var range = document.body.createTextRange();
```

以这种方式创建范围可以使其在页面上的任何位置使用（而在其他指定元素上创建范围会将范围限制为仅在该元素上工作）。与 DOM 范围一样，有多种方法可以使用 Internet Explorer 文本范围。

### Internet Explorer 范围中的简单选择

选择页面区域的最简单方法是使用范围的 findText() 方法。该方法查找给定文本字符串的第一个实例，并移动范围以围绕它。如果未找到文本，该方法返回 false；否则，返回 true。再次考虑以下 HTML 代码：

```
<p id="p1"><b>Hello</b> world!</p>
```

要选择 *Hello*，可以使用以下代码：

```
var range = document.body.createTextRange();
var found = range.findText("Hello");
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_466_0.png)

IERangeExample1.htm

代码的第二行之后，文本 "Hello" 包含在范围内。可以通过使用范围的 text 属性（返回范围中包含的文本）或检查 `findText()` 的返回值来测试这一点，如果找到了文本，则返回 `true`。示例如下：

```
alert(found); //true
alert(range.text); //"Hello"
```

`findText()` 还有第二个参数，是一个数字，指示继续搜索的方向。负数表示搜索应从当前位置向后进行，而正数表示搜索应从当前位置向前进行。因此，要查找文档中 "Hello" 的前两个实例，可以使用以下代码：

```
var found = range.findText("Hello");
var foundAgain = range.findText("Hello", 1);
```

Internet Explorer 中最接近 DOM 的 `selectNode()` 的是 `moveToElementText()`，它接受一个 DOM 元素作为参数，并选择元素的所有文本，包括 HTML 标签。示例如下：

```
var range = document.body.createTextRange();
var p1 = document.getElementById("p1");
range.moveToElementText(p1);
```

IERangeExample2.htm

当文本范围中包含 HTML 时，可以使用 `htmlText` 属性返回范围的全部内容，包括 HTML 和文本，如本示例所示：

```
alert(range.htmlText);
```

Internet Explorer 中的范围没有其他属性会随着范围选择的变化而动态更新，尽管 `parentElement()` 方法的行为与 DOM 的 `commonAncestorContainer` 属性相同，如下所示：

```
var ancestor = range.parentElement();
```

父元素始终反映文本选择的父节点。

### Internet Explorer 范围中的复杂选择

可以通过以特定增量移动范围选择在 Internet Explorer 中创建复杂范围。这可以使用四种方法完成：`move()`、`moveStart()`、`moveEnd()` 和 `expand()`。这些方法中的每一种都接受两个参数：要移动的单位类型和要移动的单位数量。要移动的单位类型是以下字符串值之一：

- "character" — 将点移动一个字符。
- "word" — 将点移动一个单词（非空白字符序列）。
- "sentence" — 将点移动一个句子（以句号、问号或感叹号结尾的字符序列）。
- "textedit" — 将点移动到当前范围选择的开始或结束处。

moveStart() 方法按给定数量的单位移动范围的起始点，而 moveEnd() 方法按给定数量的单位移动范围的结束点，如以下示例所示：

```
range.moveStart("word", 2); //move the start point by two words
range.moveEnd("character", 1); //move the ending point by one character
```

还可以使用 expand() 方法来规范化范围。expand() 方法确保任何部分选中的单位都变为完全选中。例如，如果只选中了单词的中间两个字符，可以调用 expand("word") 以确保整个单词被范围包围。

move() 方法首先折叠范围（使起始点和结束点相等），然后按指定数量的单位移动范围，如以下示例所示：

```
range.move("character", 5); //move over five characters
```

使用 move() 后，起始点和结束点相等，因此必须使用 moveStart() 或 moveEnd() 来再次进行选择。

### 与 Internet Explorer 范围内容交互

在 Internet Explorer 中，与范围内容的交互是通过 text 属性或 pasteHTML() 方法完成的。text 属性之前用于检索范围的文本内容，也可用于设置范围的文本内容。示例如下：

```
var range = document.body.createTextRange();
range.findText("Hello");
range.text = "Howdy";
```

如果对先前显示的相同 "Hello world!" 代码运行此代码，HTML 结果如下：

```
<p id="p1"><b>Howdy</b> world!</p>
```

请注意，在设置 text 属性时，所有 HTML 标签均保持完好。

要将 HTML 代码插入范围，可以使用 pasteHTML() 方法，如以下示例所示：

![](img/aa3758c8bb399783ef1ddf650540c2c3_468_0.png)

```
var range = document.body.createTextRange();
range.findText("Hello!");
range.pasteHTML("<em>Howdy</em>");
```

执行此代码后，生成的 HTML 如下：

```
<p id="p1"><b><em>Howdy</em></b> world!</p>
```

当范围包含 HTML 代码时，不应使用 pasteHTML()，因为这会导致不可预测的结果，并且可能会生成格式错误的 HTML。

### 折叠 Internet Explorer 范围

Internet Explorer 中的范围具有 collapse() 方法，其工作方式与 DOM 方法完全相同：传入 true 将范围折叠到开头，或传入 false 将范围折叠到结尾。示例如下：

```
range.collapse(true); //collapse to start
```

不幸的是，没有相应的 collapsed 属性来告诉你范围是否已折叠。相反，必须使用 boundingWidth 属性，该属性返回范围的宽度（以像素为单位）。如果 boundingWidth 等于 0，则范围已折叠，如下所示：

```
var isCollapsed = (range.boundingWidth == 0);
```

boundingHeight、boundingLeft 和 boundingTop 属性也提供有关范围位置的信息，尽管这些属性不如 boundingWidth 有用。

### 比较 Internet Explorer 范围

Internet Explorer 中的 compareEndPoints() 方法与 DOM 范围的 compareBoundaryPoints() 方法类似。该方法接受两个参数：比较类型和要比较的范围。比较类型由以下字符串值之一指示："StartToStart"、"StartToEnd"、"EndToEnd" 和 "EndToStart"。这些比较等于 DOM 范围中的相应值。

与 DOM 类似，compareEndPoints() 在第一个范围边界出现在第二个范围边界之前时返回 -1，在两者相等时返回 0，在第一个范围边界出现在第二个范围边界之后时返回 1。再次使用前示例中的 "Hello world!" 代码，以下代码创建两个范围，一个选择 "Hello world!"（包括 <b> 标签），另一个选择 "Hello"：

```
var range1 = document.body.createTextRange(),
    range2 = document.body.createTextRange();

range1.findText("Hello world!");
```

