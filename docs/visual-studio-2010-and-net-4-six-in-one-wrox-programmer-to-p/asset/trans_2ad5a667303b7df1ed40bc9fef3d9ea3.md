
你可以组合使用选择器和筛选器。例如，你可以使用以下代码设置专辑名称中不包含“Bells”的表格单元格的背景：

```
function bckToYellow() {
    $("td:not(:contains('Bells'))").attr("class", "yellowBack");
}
```

在这里，td 选择器选中所有表格单元格。:contains('Bells') 筛选器选中文本中包含“Bells”的单元格，而 :not 筛选器会筛选掉与 contains("Bells") 表达式匹配的单元格。受影响的表格单元格具有黄色背景。

另一个有趣的查询表达式实现在“第二段变绿”按钮背后。它仅在段落文本中包含“19”时，才设置表格单元格中第二个段落（即包含年份的段落）的颜色。该函数背后的代码非常简单：

```
function secondParagraph() {
    $("p+p:contains('19')").attr("class", "green");
}
```

查询中的第一个 p 选中所有段落（<p> 元素）。+p 表达式选中下一个兄弟段落。:contains('19') 表达式筛选出仅包含 19 的文本的段落。假设你在 <p> 元素之间插入了一些非段落文本，如下所示：

```
<td valign="top">
<p>Early albums:</p>
<h3>Very early albums</h3>
<p>(1973-1979)</p>
<ul id="earlyAlbums" class="list">
<li class="item">Tubular Bells</li>
<li class="item">Hergest Ridge</li>
<li class="item">Ommadawn</li>
<li class="item">Incantations</li>
<li class="item">Exposed</li>
</ul>
</td>
```

p>p 表达式不会匹配“(1973-1979)”段落，因为它与“Early albums”不是后续段落。但是，p>p 会与它匹配。

你还可以按属性值进行筛选，从而增强查询功能。表 20-13 汇总了 jQuery 支持的属性筛选器。

### 表 20-13：jQuery 支持的属性筛选器

| 属性筛选器 | 描述 |
|---|---|
| [attribute] | 返回所有带有指定属性的元素。 |
| [attribute = value] | 返回所有将指定属性设置为指定值的元素。 |
| [attribute != value] | 返回所有指定属性（如果存在）的值与给定值不同的元素。 |
| [attribute^=value] | 返回所有指定属性（如果存在）以指定值开头的元素。 |
| [attribute$=value] | 返回所有指定属性（如果存在）以指定值结尾的元素。 |
| [attribute*=value] | 返回所有指定属性（如果存在）包含指定值的元素。 |

“所有非红色专辑变蓝”按钮使用属性筛选来标记样式中不带“red”类的专辑：

```
function nonRedToBlue() {
    $("li:not([class='red'])").attr("class", "item blue");
}
```

数据表单处理是 Web 应用程序开发中的常见活动。你可以使用选择器和筛选器来访问表单元素。例如，你可以使用以下查询访问表单中的所有按钮：

```
$('form input[type=button]')
```

此查询获取 <form> 内 type 属性设置为“button”的所有 <input> 元素。jQuery 通过定义表单筛选器（伪筛选器）来帮助访问表单元素，这些筛选器在表 20-14 中汇总。

### 表 20-14：jQuery 中的表单筛选器

| 筛选器 | 描述 |
|---|---|
| :input | 返回所有在收集输入数据方面有作用的元素，包括文本区域和下拉列表。 |
| :text | 返回所有 type 属性为 text 的 input 元素。 |
| :password | 返回所有 type 属性为 password 的 input 元素。 |
| :checkbox | 返回所有 type 属性为 checkbox 的 input 元素。 |
| :radio | 返回所有 type 属性为 radio 的 input 元素。 |
| :submit | 返回所有 type 属性为 submit 的 input 元素。 |
| :reset | 返回所有 type 属性为 reset 的 input 元素。 |
| :image | 返回所有 type 属性为 image 的 input 元素。 |
| :button | 返回所有 type 属性为 button 的 input 元素。 |
| :file | 返回所有 type 属性为 file 的 input 元素。 |
| :hidden | 返回所有 type 属性为 hidden 的 input 元素。 |
| :enabled | 返回所有当前处于启用状态的 input 元素。 |
| :disabled | 返回所有当前处于禁用状态的 input 元素。 |
| :checked | 返回所有当前处于选中状态的复选框或单选按钮元素。 |
| :selected | 返回所有当前处于选中状态的列表元素。 |

表 20-14 中的最后四个伪筛选器非常方便，因为你可以获取页面中当前处于启用或禁用状态的所有 input 元素。你还可以轻松获取所有选中的复选框和单选按钮，以及当前选中的列表项。

## 链式调用和实用函数

jQuery 的最佳特性之一是其链式调用能力，之所以可能，是因为 jQuery 对象本身（以及大多数函数和筛选器）返回一个 jQuery 对象。返回的对象包含由函数本身修改后的原始包装集。在前面的示例中，你看到了链式表达式的示例——例如，.attr 方法已用于设置包装集中所有元素的特定属性。

你可以使用链式调用通过级联来使复杂查询更易读。例如，考虑以下表达式：

```
$("td:not(:contains('Bells'))")
/ * ...
$("li:nth-child(3n)")
```

它们以链式形式出现如下：

```
$("td").not(":contains('Bells')")
/ * ...
$("li").filter(":nth-child(3n)")
```

你可以访问包装集中的 DOM 项目，并可以借助表 20-15 汇总的一些实用函数轻松处理它们。

| 实用函数 | 描述 |
|---|---|
| each(callback) | 遍历包装集的内容并执行指定的回调函数。 |
| length | 返回包装集中元素数量的属性。 |
| eq(position) | 将包装集缩减为指定位置的单个元素。 |
| get() | 将包装集的内容作为 DOM 元素数组返回。 |
| get(index) | 返回包装集中指定位置的 DOM 元素。 |
| index(element) | 返回指定 DOM 元素在包装集中的基于 0 的索引（如果存在）。 |

each() 函数非常有用，因为你可以遍历包装集中的项目。“装饰专辑”和“移除装饰”按钮使用此函数：

```
function decorateAlbums() {
    $("li:not(:contains('***'))").each(function (i) {
        this.title = this.innerText;
        this.innerText = "***" + this.innerText + " (" + i + ")";
    });
}

function removeDecorations() {
    $("li:contains('***')").each(function (i) {
        this.innerText = this.title;
    });
}
```

each() 与手动 JavaScript 循环的区别在于，each() 会自动将 this 对象映射到正在处理的集合中的元素。回调函数接收一个可选整数参数，即迭代的（基于 0 的）索引。在前面的代码片段中，此索引号用于为专辑创建装饰文本。

在本节后面，你将了解一些可与包装集一起使用的方法。

## 事件模型和事件处理程序

jQuery 提供了一个抽象事件模型，允许跨浏览器兼容性。与其处理特定于浏览器的事件，不如说 jQuery 提供了一组与所有主流浏览器（包括 Internet Explorer、Firefox、Safari 和 Google Chrome）无缝协作的事件。你可以将事件处理程序方法绑定到 jQuery 事件，或使用辅助方法触发它们。

所有事件都有用于将处理程序绑定到特定事件的辅助函数，并且大多数事件也具有用于触发这些事件的辅助函数。表 20-16 汇总了这些事件，并命名了绑定函数和触发方法。
