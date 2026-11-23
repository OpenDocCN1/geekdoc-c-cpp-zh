
使用文本节点技术的代码。如果你需要在较早版本的 Safari 中这样做，可以使用以下代码：

```
var script = document.createElement("script");
script.type = "text/javascript";
var code = "function sayHi() { alert('hi'); }";
try {
    script.appendChild(document.createTextNode("code"));
} catch (ex) {
    script.text = "code";
}
document.body.appendChild(script);
```

这里，首先尝试标准 DOM 文本节点方法，因为它在除 Internet Explorer 之外的所有环境中都有效，而 Internet Explorer 会抛出错误。如果该行导致错误，则说明是 Internet Explorer，必须使用 text 属性。这可以概括为以下函数：

![](img/aa3758c8bb399783ef1ddf650540c2c3_389_0.png)

```
function loadScriptString(code) {
    var script = document.createElement("script");
    script.type = "text/javascript";
    try {
        script.appendChild(document.createTextNode(code));
    } catch (ex) {
        script.text = code;
    }
    document.body.appendChild(script);
}
```

该函数的调用方式如下：

```
loadScriptString("function sayHi() { alert('hi'); }");
```

DynamicScriptExample02.htm

以这种方式加载的代码在全局作用域中执行，并在脚本执行完毕后立即可用。这本质上等同于在全局作用域中将字符串传递给 eval()。

## 动态样式

CSS 样式通过两种元素之一包含在 HTML 页面中。<link> 元素用于从外部文件包含 CSS，而 <style> 元素用于指定内联样式。与动态脚本类似，动态样式在页面初次加载时不存在于页面中；相反，它们是在页面加载后添加的。

考虑这个典型的 <link> 元素：

```
<link rel="stylesheet" type="text/css" href="styles.css">
```

该元素也可以使用以下 DOM 代码轻松创建：

```
var link = document.createElement("link");
link.rel = "stylesheet";
link.type = "text/css";
link.href = "styles.css";
var head = document.getElementsByTagName("head")[0];
head.appendChild(link);
```

该代码在所有主流浏览器中均可正常工作，无任何问题。请注意，<link> 元素应添加到 <head> 而非 body 中，以便在所有浏览器中正常工作。该技术可以概括为以下函数：

```
function loadStyles(url){
    var link = document.createElement("link");
    link.rel = "stylesheet";
    link.type = "text/css";
    link.href = url;
    var head = document.getElementsByTagName("head")[0];
    head.appendChild(link);
}
```

然后可以这样调用 loadStyles() 函数：

```
loadStyles("styles.css");
```

通过外部文件加载样式是异步的，因此样式的布局顺序可能与正在执行的 JavaScript 代码不一致。通常不需要知道样式何时完全加载；但是，有一些技术（第 13 章将讨论的事件）可以用来实现这一点。

定义样式的另一种方法是使用 <style> 元素并包含内联 CSS，例如：

```
<style type="text/css">
    body {
        background-color: red;
    }
</style>
```

从逻辑上讲，以下 DOM 代码应该有效：

```
var style = document.createElement("style");
style.type = "text/css";
style.appendChild(document.createTextNode("body{background-color:red;}"));
var head = document.getElementsByTagName("head")[0];
head.appendChild(style);
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_390_0.png)

该代码在 Firefox、Safari、Chrome 和 Opera 中有效，但在 Internet Explorer 中无效。Internet Explorer 将 <style> 节点视为特殊节点，类似于 <script> 节点，因此不允许访问其子节点。事实上，Internet Explorer 抛出的错误与尝试向 <script> 元素添加子节点时相同。针对 Internet Explorer 的解决方法是访问元素的 styleSheet 属性，该属性又有一个名为 cssText 的属性，可以将其设置为 CSS 代码（这两个属性将在第 12 章中进一步讨论），如以下代码示例所示：

```
var style = document.createElement("style");
style.type = "text/css";
try{
  style.appendChild(document.createTextNode("body{background-color:red;}"));
} catch (ex){
  style.styleSheet.cssText = "body{background-color:red;}";
}
var head = document.getElementsByTagName("head")[0];
head.appendChild(style);
```

与动态添加内联脚本的代码类似，这段新代码使用 try-catch 语句来捕获 Internet Explorer 抛出的错误，然后通过使用 Internet Explorer 特有的设置样式的方式来响应。通用解决方案如下：

![](img/aa3758c8bb399783ef1ddf650540c2c3_391_0.png)

```
function loadStyleString(css) {
  var style = document.createElement("style");
  style.type = "text/css";
  try{
    style.appendChild(document.createTextNode(css));
  } catch (ex){
    style.styleSheet.cssText = css;
  }
  var head = document.getElementsByTagName("head")[0];
  head.appendChild(style);
}
```

DynamicStyleExample02.htm

该函数的调用方式如下：

```
loadStyleString("body{background-color:red;}");
```

以这种方式指定的样式会立即添加到页面中，因此更改应立即可见。

> 如果你专门为 Internet Explorer 编码，使用 styleSheet.cssText 时要小心。如果重复使用同一个 <style> 元素并尝试多次设置此属性，浏览器有崩溃的倾向。此外，将 cssText 设置为空字符串也可能导致浏览器崩溃。这是浏览器的一个 bug，希望将来能够修复。

## 操作表格

HTML 中最复杂的结构之一是 <table> 元素。创建新表通常涉及大量用于表格行、表格单元格、表格标题等的标签。由于这种复杂性，使用核心 DOM 方法创建和修改表可能需要大量代码。假设你想使用 DOM 创建以下 HTML 表：

```
<table border="1" width="100%">
<tbody>
<tr>
<td>Cell 1,1</td>
<td>Cell 2,1</td>
</tr>
<tr>
<td>Cell 1,2</td>
<td>Cell 2,2</td>
</tr>
</tbody>
</table>
```

要使用核心 DOM 方法实现此目的，代码大致如下：

```
//create the table
var table = document.createElement("table");
table.border = 1;
table.width = "100%";

//create the tbody
var tbody = document.createElement("tbody");
table.appendChild(tbody);

//create the first row
var row = document.createElement("tr");
tbody.appendChild(row);
var cell1_1 = document.createElement("td");
cell1_1.appendChild(document.createTextNode("Cell 1,1"));
row.appendChild(cell1_1);
var cell1_2 = document.createElement("td");
cell1_2.appendChild(document.createTextNode("Cell 2,1"));
row.appendChild(cell1_2);

//create the second row
var row2 = document.createElement("tr");
tbody.appendChild(row2);
var cell2_2 = document.createElement("td");
cell2_2.appendChild(document.createTextNode("Cell 1,2"));
row2.appendChild(cell2_2);
var cell2_2 = document.createElement("td");
cell2_2.appendChild(document.createTextNode("Cell 2,2"));
row2.appendChild(cell2_2);

//add the table to the document body
document.body.appendChild(table);
```

这段代码相当冗长，有点难以理解。为了便于构建表格，HTML DOM 为 <table>、<tbody> 和 <tr> 元素添加了多个属性和方法。

`<table>` 元素添加了以下内容：

- caption — 指向 `<caption>` 元素的指针（如果存在）。
- tBodies — `<tbody>` 元素的 HTMLCollection。
- tFoot — 指向 `<tfoot>` 元素的指针（如果存在）。
- tHead — 指向 `<thead>` 元素的指针（如果存在）。
- rows — 表中所有行的 HTMLCollection。
- createTHead() — 创建一个 `<thead>` 元素，将其放入表中，并返回引用。
- createTFoot() — 创建一个 `<tfoot>` 元素，将其放入表中，并返回引用。
- createCaption() — 创建一个 `<caption>` 元素，将其放入表中，并返回引用。
- deleteTHead() — 删除 `<thead>` 元素。
- deleteTFoot() — 删除 `<tfoot>` 元素。
- deleteCaption() — 删除 `<caption>` 元素。
- deleteRow(pos) — 删除给定位置的行。
- insertRow(pos) — 在 rows 集合的给定位置插入一行。

`<tbody>` 元素添加了以下内容：

- rows — `<tbody>` 元素中行的 HTMLCollection。
- deleteRow(pos) — 删除给定位置的行。
- insertRow(pos) — 在 rows 集合的给定位置插入一行，并返回对新行的引用。

`<tr>` 元素添加了以下内容：

- cells — `<tr>` 元素中单元格的 HTMLCollection。
- deleteCell(pos) — 删除给定位置的单元格。
- insertCell(pos) — 在 cells 集合的给定位置插入一个单元格，并返回对新单元格的引用。

这些属性和方法可以大大减少创建表格所需的代码量。例如，可以使用这些方法重写之前的代码，如下所示（高亮代码已更新）：

```
//create the table
var table = document.createElement("table");
table.border = 1;
table.width = "100%";

//create the tbody
var tbody = document.createElement("tbody");
```
