

- onabort
- onblur
- oncanplay
- oncanplaythrough
- onchange
- onclick
- oncontextmenu
- ondblclick
- ondrag
- ondragend
- ondragenter
- ondragleave
- ondragover
- ondragstart
- ondrop
- ondurationchange
- onemptied
- onended
- onerror
- onfocus
- onformchange
- onforminput
- oninput
- oninvalid
- onkeydown
- onkeypress
- onkeyup
- onload
- onloadeddata
- onloadedmetadata
- onloadstart
- onmousedown
- onmousemove
- onmouseout
- onmouseover
- onmouseup
- onmousewheel
- onpause
- onplay
- onplaying
- onprogress
- onratechange
- onreadystatechange
- onscroll
- onseeked
- onseeking
- onselect
- onshow
- onstalled
- onsubmit
- onsuspend
- ontimeupdate
- onvolumechange
- onwaiting

在 HTML5 中，Web 开发者可以为任何 HTML 元素添加自定义属性，前提是属性名以字符 "data-" 开头，并且连字符后面至少跟有一个字母或数字。只要单个元素中没有重复的属性名，就可以向 HTML 元素添加任意数量的 data 属性。Data 属性的值遵循与其他属性相同的限制：特殊符号需要使用字符实体，但其他标记不会被解析为 HTML。例如，以下 HTML 元素（列表项）包含额外的 data 属性，客户端脚本可使用这些属性来对列表进行排序，或在响应用户操作时突出显示特定项目。

```
<li class="book-title"
    data-borrower="Vonnegut, K."
    data-status="overdue">Venus On The Half-Shell</li>
```

Data 属性的用途是提供关于元素内容的额外信息，这些信息可由客户端脚本访问。当 HTML 源代码本身由服务器上运行的脚本生成时，这将成为一个强大的工具，因为它允许将数据库记录中的信息直接合并到 HTML 元素中。在早期版本的 HTML 中，这也是可能的，因为附加到 HTML 元素的任何属性都会成为表示该元素的 DOM 对象的属性。但是，在 HTML5 中，这种技术被正式化，以便页面可以包含带有 data 属性的 HTML 元素，并仍能通过语法检查器和验证服务。

## 块级元素

网页由构成它的块级元素赋予结构。文档中的标题和段落是块级元素，文档本身也是。有多种不同类型的块级元素：块引用、列表和表格，仅举几例。有些块级元素可以嵌套在其他块级元素内，有些则不能。除在非常特殊的情况下，块级元素绝不应位于内联元素内部。

每个块级元素在网页上占据一个矩形区域，与前后内容之间留有一定空白。浏览器的默认行为是为每个块级元素提供尽可能多的宽度。作为文档 body 元素的第一级子元素的块级元素占据浏览器窗口的完整宽度，减去分配给 body 元素的任何内边距。作为其他块级元素子元素的块级元素，其宽度由父元素的宽度所允许。

HTML5 中的一大变化是添加了多个用于标记新内容类型的块级元素。HTML5 引入了分区元素 <div></div>，作为组织和引用其他文档元素集合的通用容器。HTML5 规范为特定类型的分区引入了新的块级元素，例如 section、header 和 footer 元素。这些内容将在后面讨论。

## 标题

文档的主要部分由标题引入和分隔。HTML 支持六级标题，从 h1 到 h6。这对于大多数网页来说已经足够，因为超文本作品的大部分结构在于将页面绑定到网站中的链接。可以使用列表和表格元素生成额外结构。所有标题标签都是容器，并要求相应的结束标签。

一级标题 h1 是最高或最重要的标题级别，而 h6 是最不重要的。习惯上将一级标题作为主页 body 中的第一个元素，以充当页面的内部标题。标题应按其自然层级顺序使用，如同大纲一样。但是，跳过标题级别是完全可以的，例如在 h1 元素后跟随 h3。

每个网页应该在页面顶部附近恰好有一个一级标题，这有另一个充分的理由：它是搜索机器人在窗口标题之后寻找的最重要元素。尽量不要打破这条规则。即使一级标题似乎会损害页面设计，您仍然可以通过使用 CSS display 属性使其对人类不可见，从而在页面顶部放置一个：

```
<h1 style="display: none;"> ... </h1>
```

示例 2.9 是一个说明六种不同标题级别的 HTML 页面。图 2.9 显示了在浏览器中的效果。

### 示例 2.9：HTML 标题元素

```
<!DOCTYPE html>
<html>
<head>
<title>Example 2.9</title>
<style type="text/css">
body { text-align: center; }
</style>
</head>
<body>
<h1>Level 1 Heading</h1>
<h2>Level 2 Heading</h2>
<h3>Level 3 Heading</h3>
<h4>Level 4 Heading</h4>
<h5>Level 5 Heading</h5>
<h6>Level 6 Heading</h6>
</body>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_69_0.png)

图 2.9：HTML 标题元素

图 2.9 基本上就是搜索机器人查看页面时所见的内容。说到机器人，有一个 HTML 元素可以为机器人的利益对标题进行分组。标题组元素 <hgroup></hgroup> 只能包含标题和其他标题组。它暗示包含的标题彼此相关。浏览器可能会也可能不会在视觉上指示该组。但是，使用 CSS，您可以使标题和标题组呈现您想要的任何外观。图 2.10 说明了这一点。它使用与示例 2.9 相同的 body 内容，但向文档 head 中的 style 元素添加了示例 2.10 中所示的选择器和规则。

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_69_1.png)

图 2.10：带有 CSS 样式的 HTML 标题

### 示例 2.10：标题样式的 CSS 语句

```
<!DOCTYPE html>
<html>
<head>
<title>Example 2.10</title>
<style type="text/css">
body { text-align: center; }
h1 { font-family: sans-serif; }
h2 { border: 2px solid black; padding: 10px; }
h3 { font: bold italic 18pt Comic Sans MS; }
h4 { color: white; background-color: darkgrey }
h5 { visibility: hidden; }
h6 { letter-spacing: 1.5em; }
</style>
</head>
<body>
<h1>Level 1 Heading</h1>
<h2>Level 2 Heading</h2>
<h3>Level 3 Heading</h3>
<h4>Level 4 Heading</h4>
<h5>Level 5 Heading</h5>
<h6>Level 6 Heading</h6>
</body>
</html>
```

请注意，图 2.10 中以前由五级标题占据的空间仍然存在，但文本不可见。这与将元素的 display 属性设置为 none 不同，后者实际上将高度、宽度和元素边距设置为 0。虽然示例 2.10 中每个级别只有一个标题，但如果页面上有更多标题，所使用的样式将应用于所有标题。例如，页面上的每个二级标题都将带有黑色边框。如果需要为一个且仅一个标题设置独特样式，则应向该标题添加 id 属性，或使用 style 属性在开始标签内直接设置元素的 CSS 属性。例如，此代码：

```
<h1 style="font-family: sans-serif;">Level 1 Heading</h1>
```

以与将规则放在文档 head 的 style 元素中相同的方式设置该一级标题的字体。但是，元素开始标签中的 CSS 样式信息会覆盖为相同属性之前设置的规则。如果您无法在编辑器中访问文档的 head（例如在编辑博客文章时），这很有用。第 3 章“样式元素”将更详细地介绍 CSS 的语法和用法。

## 段落、块引用和地址块

段落是用于表示内容的最常用 HTML 元素。块引用和地址块类似。blockquote 元素用于标记来自其他来源的引用。块引用通常由浏览器以更宽的左边距和右边距显示。address 元素旨在指定与文档相关联的联系信息，并且通常由浏览器以斜体字体呈现。地址元素和段落元素不允许包含其他块级元素。在 HTML2 中，段落元素可以有结束标签，也可以没有。在 HTML3 及更高版本中，段落元素是一个容器，省略结束标签是错误的。Web 作者应避免仅为了实现内容元素的垂直间距而向页面插入空段落元素或换行标签。如果页面设计要求段落前有更多或更少的空间，应增加或减少该段落的顶部外边距。blockquote 元素可以包含任何其他块级和内联元素，但如果这些元素是同一块引用的一部分，则应相互关联。搜索引擎机器人发现 blockquote 元素后，可以合理地得出结论：周围内容可能与引用相关，并包含指向来源的链接。将块引用用作替代段落样式（例如在问答列表中）是不恰当的。同样，任何网页上的 address 元素都应仅用于页面作者或负责页面内容的组织的联系信息。虽然这是一种常见做法，但 address 元素不应用于在商业目录中标记邮寄地址。示例 2.11 演示了这三个块级元素的正确用法。图 2.11 显示了此 HTML 在大多数浏览器中的显示效果。

### 示例 2.11：HTML 中的段落、块引用和地址块

```
<!DOCTYPE html>
<html>
<head>
```

