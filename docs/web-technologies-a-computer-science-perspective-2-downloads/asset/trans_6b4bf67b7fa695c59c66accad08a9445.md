

![](img/c6d57da9075e1512a2e36abf96b9b0f2_86_0.png)

图 2.10 使用 &nbsp; 引用显示 HTML 文件的两个不同宽度的浏览器窗口。

XHTML 空白字符（表 2.1）。这意味着我们可以强制浏览器显示多个连续空格，尽管 HTML 规定连续空白字符必须折叠为单个字符。例如，如果我们想在句末句号后跟两个空格，可以使用如下 HTML：

```
<p>
Hey, you.&nbsp; Yes.&nbsp; I am talking to you.
</p>
```

其输出效果比以下内容更美观：

```
<p>
Hey, you. Yes. I am talking to you.
</p>
```

如图 2.11 所示。

### 2.3.5 属性

在我们之前的“Hello World！”示例（图 2.1）中，我们了解到任何 XHTML 1.0 文档的 html 元素都必须包含 xmlns 属性规范。事实证明，每个

![](img/c6d57da9075e1512a2e36abf96b9b0f2_86_1.png)

图 2.11 使用（顶部）和未使用（底部）&nbsp; 的句子。

HTML 元素具有一组可为其指定的关联属性。元素属性的值通常会影响元素的显示方式或行为方式，或提供标识信息。例如，xmlns 属性标识文档的 XML 命名空间，这可以被视为标识信息。我们将在第 7 章了解更多关于命名空间的内容，并将在本章后面介绍几种其他常见的 HTML 属性。目前，我们只介绍属性的一些语法方面。

所有 XHTML 属性规范都采用与 xmlns 所示相同的形式：空白字符（表 2.1）将属性名称与等号（=）分隔，等号前后可选地带有空白字符；属性值（用引号括起来）跟在等号后面。可使用一对单引号或一对双引号来引用属性值。属性值字符串不能包含用于引用字符串的字符，但可以包含另一个引号字符。例如，这样的属性规范是合法的：

```
value = "Ain't this grand!"
```

是合法的，但

```
value = "He said, "She said", then sighed."
```

不是。但是，引用可以出现在属性值中，因此

```
value = "He said, &quot;She said&quot;, then sighed."
```

是有效的。文档解析时，&quot; 引用将转换为双引号。还要注意，与元素内容的情况一样，小于号（<）和和号（&）符号不能在属性值中直接表示自身，而必须使用引用来包含。为保险起见，你可能还应该为大于号（>）使用引用。

可以通过用空白字符分隔规范，在单个标记中包含多个属性规范。例如，对于搜索引擎和辅助软件等某些应用程序，识别文档字符数据所使用的人类语言可能很有用。做到这一点的标准方法是在 html 开始标记中包含 lang 和 xml:lang 属性规范。同时使用这两个属性，以便文档既能与理解 HTML 4.01 的软件兼容（HTML 4.01 不包含 xmlns:lang 属性，但由于前面描述的未识别名称特性会忽略它），又能与理解 XML 的软件兼容（XML 为包括 XHTML 在内的任意基于 XML 的语言定义了 xml:lang 属性）。包含这两个属性以及 xmlns 属性规范的 html 开始标记如下：

```
<html xmlns="http://www.w3.org/1999/xhtml" lang="en" xml:lang="en">
```

这将 en（英语）值分配给两个语言属性。多个属性规范可以按任何顺序出现，因此

```
<html xml:lang="en" xmlns="http://www.w3.org/1999/xhtml" lang="en">
```

与前一个开始标记等效。

最后，对属性值遵循某些限制是良好做法，以确保不同浏览器之间的兼容性。首先，属性值中不应出现换行符；换句话说，属性值应出现在单行上。事实上，在四个空白字符中，最好在属性值中仅使用空格字符。此外，避免包含任何前导或尾随空白字符，并避免属性值中出现多个相邻空白字符。如果遵循这些约定，属性值将被规范化。某些浏览器可能会规范化所有属性值，而其他浏览器可能不会，因此自己规范化值应能确保跨浏览器的一致性。

现在我们已经了解了 XHTML 语义（分配给空白字符和未识别元素及属性的“含义”）和具体语法的一些基础方面，准备继续学习许多基本 HTML 元素及其语义。

## 2.4 一些基本的 HTML 元素

本节介绍若干结构简单的 HTML 元素。虽然简单，但这些元素包括一些最基本的元素，例如用于创建超链接和显示图像的元素。我们将使用单个示例来说明本节描述的元素。此示例的 HTML body 元素如图 2.12 所示，显示此 HTML 渲染效果的浏览器如图 2.13 所示。本示例中引入的每个新元素将在 2.4.1–2.4.6 节中简要介绍。

### 2.4.1 标题：h1 及其同类

h1 和 h2 是 HTML 标题元素的示例。如图 2.13 和图 2.12 的示例所示，诸如以下的 HTML 标记：

```
<h1>
Some Common HTML Elements
</h1>
<h2>
Simple formatting elements
</h2>
```

可用于为 HTML 文档生成节标题。h1 表示顶级标题，h2 表示子标题，以此类推。HTML 共提供六个不同级别（h1 到 h6）。每个标题元素的内容显示在单独一行上。浏览器通常会以不同字体显示每个标题，其中 h1 最大且为粗体，而

```
<body>
<h1>
Some Common HTML Elements
</h1>
<h2>
Simple formatting elements
</h2>
<pre>
Use <pre> (for "preformatted") to
preserve white space and use
monospace type.
(But note that tags such as <br />still work!)
</pre>
<p>
A horizontal <span style="font-style:italic">separating line</span>
is produced using
</p>
<hr style="font-style:italic"/>
<strong>text</strong>:
</p>
<hr />
<h2>
Other elements
</h2>
<h2>
<!-- Notice that img must nest within a "block" element,
such as p -->
</p>
<img
src="http://www.w3.org/Icons/valid-xhtml10"
alt="Valid XHTML 1.0!" height="31" width="88"
style="float:right" />
See
<a href="http://www.w3.org/TR/html4/index/elements.html">the
W3C HTML 4.01 Element Index</a>
for a complete list of elements.
</p>
</body>
```

图 2.12 包含一些常见元素的 HTML 文档 body。

h6 可能看起来很像普通文本。这种默认格式可以在后面关于样式表的章节中描述的方式进行覆盖。

由于标题元素既带有一些语义（关于节级别），也带有默认格式，因此通常认为跳过标题级别是不良做法。例如，h1 元素后面应跟 h1 或 h2 元素，而不是更高编号的标题元素。

### 2.4.2 间距：pre 和 br

pre 元素用于覆盖浏览器的正常空白处理。因此，在示例中，诸如以下的 HTML 标记：

![](img/c6d57da9075e1512a2e36abf96b9b0f2_90_0.png)

图 2.13 一些常见 HTML 元素的浏览器渲染效果。

```
<pre>
Use pre (for "preformatted") to
preserve white space and use
monospace type.
(But note that tags such as <br />still work!)
</pre>
```

生成的输出与 HTML 源代码几乎完全相同。事实上，即使某行太长无法适应浏览器窗口宽度，大多数浏览器也不会对该文本执行换行。相反，浏览器会提供一个水平滚动条，用户可以操作它以查看所有文本。此外，大多数浏览器会使用等宽字体显示 pre 元素的内容。例如，这对于显示 Java 程序清单特别有用。

但是，使用 pre 的一个潜在困难是，浏览器仍将 pre 元素的内容视为 HTML。这意味着，例如，如果内容中出现小于号（<），它将被视为标记的开始。这就是为什么文本 still work!) 单独出现在一行上的原因：浏览器遇到字符串

