

| 方法名 | 描述 |
|---|---|
| blank() | 如果字符串为空或仅包含空白字符，则返回 true |
| camelize() | 将连字符字符串转换为驼峰字符串 |
| capitalize() | 将字符串的首字母大写，其余字母小写 |
| dasherize() | 将字符串中的所有下划线（'_'）转换为短横线（'-'） |
| empty() | 如果是空字符串，则返回 true |
| endsWith(string) | 如果该字符串以给定的字符串参数结尾，则返回 true |
| escapeHTML() | 将 HTML 特殊字符转换为其实体等价项 |
| evalJSON() | 以 JSON 格式求值字符串并返回解析后的对象 |
| evalScripts() | 将包含 <script> 标签的字符串作为 JavaScript 代码求值 |
| include(string) | 如果该字符串包含给定的字符串参数，则返回 true |
| isJSON() | 返回该字符串是否表示有效的 JSON 格式数据 |
| startsWith(string) | 如果该字符串以给定的字符串参数开头，则返回 true |
| strip() | 移除字符串开头和结尾的所有空白字符 |
| stripTags() | 移除字符串中的所有 HTML 标签 |
| times(count) | 将字符串连接 count 次 |
| toArray() | 将该字符串的字符作为数组返回 |
| toQueryParams() toQueryParams(sep) | 解析类 URI 的查询字符串，并返回由参数/值对组成的对象，由 & 或 sep 的值分隔 |
| truncate(length) truncate(length, suffix) | 将该字符串限制在给定长度；如果字符数超过给定长度，则追加 "..." 或 suffix 的值 |
| underscore() | 将驼峰字符串转换为由下划线（"_"）分隔的一系列单词 |
| unescapeHTML() | 移除标签并将 HTML 字符的实体转换为其普通形式 |

Prototype 还提供了一组可用于任何对象的方法。这些方法并未实际添加到每个 JavaScript 对象中，但可以通过编写单词 Object，后跟一个点和方法名，并将感兴趣的对象作为参数传递来在外部调用。特别有用的是 isType 方法，它们提供了一种简单的方式来测试对象的类型。不使用 Prototype 也可以通过 typeOf 函数完成此操作，但 typeOf 行为古怪且并非总是可靠。例如，它报告数组的类型为 "object" 而非更具体的类型（如 "array"），并且报告 null 的类型也是 "object"，这很危险且具有误导性。你也可以分别使用 keys 和 values 方法来获取对象的属性名和值列表。表 10.4 列出了有用的方法，示例 10.5 使用了它们。

| 方法名 | 描述 |
|---|---|
| Object.clone(obj) | 返回对象的浅拷贝 |
| Object.extend(obj) | 将 Prototype 的功能添加到对象中 |
| Object.inspect(obj) | 返回表示该对象的调试字符串 |
| Object.isArray(obj) | 如果对象是数组，则返回 true |
| Object.isElement(obj) | 如果对象是 DOM 元素，则返回 true |
| Object.isFunction(obj) | 如果对象是函数，则返回 true |
| Object.isHash(obj) | 如果对象是关联数组，则返回 true |
| Object.isNumber(obj) | 如果对象是数字，则返回 true |
| Object.isString(obj) | 如果对象是字符串，则返回 true |
| Object.keys(obj) | 返回该对象的所有属性/方法名组成的数组 |
| Object.toQueryString(obj) | 将对象的属性转换为返回的名称/值对字符串，例如 "action=ship&orderid=123" |
| Object.values(obj) | 返回该对象中所有属性值组成的数组 |

表 10.4 Prototype 的 Object 方法

```
var a = [10, 20, 30];
if (Object.isArray(a)) { // true
  var a2 = Object.clone(a); // [10, 20, 30]
}
if (Object.isNumber(a2[0])) { // true
  var keys = Object.keys(a2[0]); // ["abs", "ceil", "floor", ...]
}
```

示例 10.5 使用 Prototype 的 Object 方法

## 10.1.3 Prototype 和 DOM

Prototype 的许多更有趣的功能旨在使 JavaScript 的 HTML 文档对象模型（DOM）更易于使用。在本节中，我们将探讨其中几个功能。

### $ 函数

Prototype 提供了方便的 $ 函数，它是 document.getElementById 的简写。你可能已经注意到，我们大量使用 getElementById 来获取页面上各种 HTML 元素的 DOM 对象。由于这个名称太长，难以输入，Prototype 提供了同一功能的更短版本，其名称仅为一个字符：美元符号 $。这可能看起来很奇怪，但函数的名称就是 $，它接受一个字符串 id 作为参数，并返回与 document.getElementById 相同的结果。$ 函数的语法如示例 10.6 所示。

```
$("id")
```

示例 10.6 Prototype 的 $ 函数（通过 ID 获取 DOM 元素）

$ 可能看起来像是一个无用的函数，因为我们已经可以使用 document.getElementById 做同样的事情。但请相信我们：少打字是好事。一旦用上 $，就再也回不去了。例如，如果你的页面有一个 id 为 welcome 的段落，并且你想将其文本更改为 "Thanks for visiting!"，以前你会写：

```
var paragraph = document.getElementById("welcome"); // old and busted
paragraph.innerHTML = "Thanks for visiting!";
```

使用 Prototype，你可以改为编写以下内容：

```
$("welcome").innerHTML = "Thanks for visiting!"; // new hotness
```

示例 10.7 显示了前一章 DOM 示例的一个重构版本，该示例增加了元素的字体大小。使用 $ 使代码更短、更清晰。

```
// Called when one of the font radio buttons is clicked.
function fontClick() {
 $("lyrics").style.fontFamily = this.id;
 var oldsize = parseInt($("lyrics").style.fontSize) || 12;
 $("lyrics").style.fontSize = (oldSize + 2) + "pt";
}
```

示例 10.7 改进的 DOM 字体操作代码

### 扩展的 DOM 元素

Prototype 还向每个 DOM 元素对象添加了几十个新方法，因此使用 $ 函数检索的对象更强大且更易于使用。如果使用 $ 函数访问 DOM 元素，这些方法会自动可用。要在使用传统 getElementById 方法检索的元素上使用这些方法，你必须要么使用 Prototype 的 extend 方法，要么将元素作为第一个参数传递给该方法。

表 10.5 列出了其中许多方法。这些方法按其提供的功能类型分组。有很多新方法可供选择；初次查看列表时，你可能会感到不知所措。但你不需要全部使用它们。我们将指出其中几个我们认为最有用的方法。

当你有一个很长的页面，并希望浏览器向上或向下滚动，直到某个特定元素在视图中时，scrollTo 方法很有用：

```
if $("mycheckbox").checked) {
 $("orderform").scrollTo(); // scroll until order form is in view
}
```

有些方法旨在使操作 DOM 节点结构和遍历 DOM 树更加容易。remove 方法使从页面中移除元素更加容易。例如，以下代码（如果作为按钮的 onclick 处理程序附加）会导致按钮移除自身：

```
function buttonClick() {
 this.remove(); // remove the button that was clicked from the page
}
```

hide 和 show 方法在响应事件时，用于使元素在页面上消失或重新出现。identify 方法适用于为最初可能没有 id 的元素分配 id 值，例如使用 document.createElement 创建的元素。

有些方法可能看起来是多余的，例如 setOpacity，它设置元素的不透明度样式。为什么不直接通过引用 element.style.opacity 自己做呢？这些方法存在的原因是为了绕过各种浏览器不兼容问题。

Prototype 的大多数 DOM 方法，如果不返回其他值，实际上会返回调用它们的元素对象。这允许你链式调用，例如：

```
$("mytextdiv").cleanWhitespace().show().scrollTo();
```

本章的参考资料部分链接到 Prototype 官方网站上的一个名为 "How Prototype Extends the DOM" 的页面，描述了如何在 DOM 代码中使用其中许多扩展。

| 方法名 | 描述 |
|---|---|
| | **位置/大小** |
| absolutize(), relativize() | 将对象更改为绝对定位或相对定位 |
| cumulativeOffset(), cumulativeScrollOffset(), positionedOffset(), viewportOffset() | 分别返回包含该元素相对于页面最顶部/左侧角落、其包含的滚动容器、其最近的定位祖先或其页面可见部分的 x/y 偏移量的 2 元素数组 |
| getHeight(), getWidth() | 返回元素的计算高度或宽度 |
| scrollTo() | 将页面滚动，直到该元素出现在窗口顶部 |
| | **可见性** |
| hide(), show() | 使元素不可见（将 display 设置为 none）或可见 |
| toggle() | 在元素可见和不可见之间切换 |
| visible() | 如果元素当前可见，则返回 true |
| setOpacity(value) | 将元素的不透明度设置为 value（0.0-1.0 之间） |
| | **关于元素的信息** |
| empty() | 如果元素仅包含空白字符，则返回 true |
| identify() | 返回元素的 id，如果未找到 id，则为其分配一个唯一的 id |
| inspect() | 返回元素状态的字符串（调试时很有用） |
| match(selector) | 如果给定的 CSS 选择器匹配该元素，则返回 true |
| | **修改元素** |
| cleanWhitespace() | 移除该元素仅包含空白字符的子元素 |
| remove() | 从页面中移除元素 |
| replace(html) | 使用给定的文本或 HTML 代码替换元素 |
| update(content) | 将元素的内部 HTML 内容设置为给定值（本质上与设置元素的 innerHTML 相同） |

表 10.5 Prototype 的 DOM 对象方法

