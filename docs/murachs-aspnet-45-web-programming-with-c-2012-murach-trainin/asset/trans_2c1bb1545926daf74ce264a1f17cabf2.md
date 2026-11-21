

## 应用程序的 CSS 样式表

图 3-3 展示了 Future Value 应用程序的 CSS 样式表。如果你刚接触 CSS（层叠样式表），你只需要了解图中每个规则集作用于什么，因为你稍后将学习更多关于 CSS 的内容。

例如，前三个规则集作用于 HTML body、h1 和 label 元素。在这种情况下，花括号 { } 前面的名称只是 HTML 元素的名称。

接下来的三个规则集是针对 class 属性等于 entry、validator 和 button 的元素。请注意，这些名称前面带有点号（句点），以指示它们是类名称。

最后三个规则集是针对指定了 id 属性的元素。例如，第一个规则集是针对 id 属性等于 ddlMonthlyInvestment 的元素。在样式表中，id 前面带有井号（#），以指示它们是 id。

随着你对 CSS 了解得更多，可以回到此页面查看 CSS 如何导致图 3-1 中显示的格式。例如，body 规则集中的 width 属性表示 body 应该宽 550 像素。margin 属性表示 body 不应有顶部或底部外边距，但应在浏览器中水平居中（auto）。border 属性表示 body 应该有一个宽 2 像素的实线蓝色边框。

## Future Value 应用程序的外部样式表

```
/* The styles for the elements */
body {
    font-family: Arial, Helvetica, sans-serif;
    font-size: 85%;
    width: 550px;
    margin: 0 auto;
    padding: 10px;
    background-color: white;
    border: 2px solid #0000FF;
}
h1 {
    font-size: 140%;
    color: #0000FF;
    padding: 0;
    margin-bottom: .5em;
}
label {
    float: left;
    width: 10em;
}
/* The styles for classes */
.entry {
    margin-left: 1em;
    margin-bottom: .5em;
    width: 10em;
}
.validator {
    font-size: 95%;
    color: red;
    margin-left: 1em;
}
.button {
    margin-top: 1em;
    width: 10em;
}
/* The styles for the server controls */
#ddlMonthlyInvestment {
    width: 10.5em;
}
#lblFutureValue {
    font-weight: bold;
    margin-left: 1em;
}
#btnClear {
    margin-left: 1em;
}
```

图 3-3 Future Value 应用程序的 CSS

## 所需的 HTML 和 CSS 技能

虽然本书假设你已经熟悉 HTML 和 CSS，但接下来的六个主题将快速回顾开发 Web 应用程序所需的 HTML 和 CSS 技能。如果你还不具备这些技能，我们建议将 Murach's HTML5 and CSS3 作为本书的配套用书。

### 如何编码 HTML 元素

图 3-4 展示了如何在 HTML 文档中编码类似表格中所示的 HTML 元素。首先，每个 HTML 元素都在以左尖括号 (<) 开始、以右尖括号 (>) 结束的标签内进行编码。例如，<h1>、<p> 和 <br> 都是 HTML 标签。

大多数 HTML 元素由三部分组成。开始标签标记元素的开始。它由元素名称（例如 h1）加上一个或多个可选属性（例如 id 或 class）组成，这些属性为标签提供附加信息。开始标签之后是内容，即构成元素的文本或其他数据。内容之后是结束标签，标记元素的结束。结束标签由一个斜杠后跟元素名称组成。

不过，并非所有 HTML 元素都有内容和结束标签。例如，<br> 和  元素没有闭合标签。这些可以称为自闭合标签。

大多数属性是用属性名称、等号和引号中的值来编码的，如本图中第二组示例所示。例如，<a> 元素有一个 href 属性，用于提供单击链接时应跳转的 URL，还有一个 title 属性，用于提供链接的内容。

不过，布尔属性可以只使用属性名称来编码。例如，第二组示例中 input 元素的 checked 属性表示 checked 属性为“开启”，因此该元素表示的复选框将被选中。如果未编码布尔属性，则该属性被视为“关闭”。

你还可以在 HTML 文档中编码注释，如本图中倒数第二个示例所示。这样，你可以描述可能令人困惑的代码部分。你还可以使用注释来注释掉一部分 HTML 代码。这样，当网页在浏览器中显示时，代码会被忽略。在测试网页时这很有用。

如果你想在网页浏览器不会忽略的行内编码空格，可以使用 &nbsp;（非断行空格），如本图中最后一个示例所示。这只是你可以用于在 HTML 中显示特殊字符的众多字符实体之一，Visual Studio 在生成表格时会自动将这些字符放入每行的空单元格中。请注意，每个字符实体以和号 (&) 开头，以分号 (;) 结尾。

在此图顶部的表格中，你可以看到有些元素是块级元素，有些是内联元素。区别在于，默认情况下

### 常见 HTML 元素

| 元素 | 类型 | 定义 |
|---|---|---|
| h1 | 块级 | 一级标题，内容加粗，字号为基础字体大小的 200%。 |
| h2 | 块级 | 二级标题，内容加粗，字号为基础字体大小的 150%。 |
| p | 块级 | 段落，字号为基础字体大小的 100%。 |
| img | 块级 | 将在页面上显示的图像。 |
| form | 块级 | 可提交到 Web 服务器进行处理的表单。 |
| a | 内联 | 单击后跳转到另一页面或当前页面上某个位置的链接。 |
| input | 内联 | 表单上的控件，如文本框或按钮。 |
| label | 内联 | 标识表单上控件的标签。 |
| br | | 开始新行的换行符。 |

### 如何编码 HTML 元素

**带有开始和结束标签的两个块级元素**
`<h1>Halloween SuperStore</h1>`
`<p>Here is a list of links.</p>`

**两个自闭合标签**
`<br>`
`<img src="logo.gif" alt="Murach Logo">`

### 如何编码 HTML 元素的属性

**如何编码带有属性的开始标签**
`<a href="contact.html" title="Click to Contact Us" class="nav_link">`

**如何编码布尔属性**
`<input type="checkbox" name="mailList" checked>`

### 如何编码 HTML 注释

```
`<!-- The text in a comment is ignored -->`
```

### 如何编码空格的字符实体

```
`&nbsp;`
```

### 描述

- HTML 文档包含指定网页内容的 HTML 元素。
- 默认情况下，块级元素显示在新行上，但内联元素会流向其前面元素的右侧。
- 属性由属性名称、等号和引号中的值组成。但要显示布尔属性为开启，可以只编码属性名称。
- 注释可用于描述或注释掉部分 HTML 代码。
- 字符实体提供特殊字符，例如非断行空格 (&nbsp;)。

块级元素显示在其自己的行上。相比之下，内联元素会流向前面元素的右侧，且不会开始新行。因此，如果你希望在内联元素之后开始新行，需要在其后使用 br 元素。

使用 HTML5 时，可以使用其任何前身（HTML 或 XHTML）的语法。在此图中，示例为 HTML，其语法不那么严格。例如，这些自闭合标签具有 HTML 语法：

```
<br>
<img src="logo.gif" alt="Murach Logo">
```

而这些具有 XHTML 语法：

```
<br />
<img src="logo.gif" alt="Murach Logo"/>
```

为保持一致性，你可能希望使用 XHTML 语法，因为这是 Visual Studio 生成的内容。但无论哪种方式代码都有效。不过，我们建议所有 HTML 代码都使用小写，尽管 HTML5 允许混合大小写。

顺便说一句，你可能已经注意到，在前两章中，我们使用开始标签中的名称来引用 HTML 元素。例如，我们引用 h1 和 img 元素。不过，为防止误读，我们将单字母元素名称放在括号中。因此，我们引用 <a> 元素和 <p> 元素。这将贯穿本书始终。

### 如何使用 HTML5 语义元素

默认情况下，Visual Studio 在创建新网页时使用 HTML5，图 3-5 展示了改善 HTML 页面结构的 HTML5 语义元素。使用它们，你可以至少在某些搜索引擎中提升网页的搜索引擎优化（SEO）。因此，如果你尚未使用它们，应尽快开始使用。

除了 SEO 改进之外，语义元素使应用 CSS 到这些元素更加容易，因为你不必编码 CSS 使用的 id 属性。相反，你可以直接将 CSS 应用到元素本身。你稍后将了解更多相关内容。

但是，请注意，旧版浏览器不会识别 HTML5 语义元素，这意味着你无法使用 CSS 对其应用格式。因此，如果你希望 CSS 在旧版浏览器中正常工作，需要在 HTML 文档的 head 部分中编码一个 script 元素，以提供 JavaScript shiv。你还需要使用 CSS 将语义元素标识为块级元素。稍后，你将了解如何同时完成这两项操作。

