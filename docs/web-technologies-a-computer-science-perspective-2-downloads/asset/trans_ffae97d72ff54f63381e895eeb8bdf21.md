

```xml
<xsl:template match="/">
<html>
<head>
<title>
EmptyElement
</title>
</head>
<body>
<ul>
<li> </li>
...
</ul>
</body>
</html>
</xsl:template>
```

图 7.27 说明空白字符效果的 XSLT 模板规则。

XSLT 的 text 元素可用于此目的。该元素的内容必须是字符数据（字符引用和实体引用可以出现在元素内，但所有实体引用都必须扩展为字符数据）。实例化 text 元素会将包含该元素字符数据的文本节点添加到结果树中。text 元素的一个关键特性是，如果它仅包含空白字符，则这些空白字符会保留在样式表树中。因此，如果图 7.27 示例中 `ul` 的内容为

```xml
<ul>
<li> </li>
<li><xsl:text> </xsl:text></li>
</ul>
```

则输出将包含

```xml
<ul><li></li>
 </li></ul>
```

text 元素（以及 value-of）还可用于关闭 XML 特殊字符的转义。默认情况下，当结果树作为 XML 文档输出时，XML 处理器会转义文本节点中出现的任何小于号（<）或和号（&）字符（某些其他字符，如大于号（>），也可能被转义）。然而，这种默认行为阻止将诸如 &nbsp; 之类的实体引用写入结果 XML 文档。相反，如果结果树中的普通文本节点包含这串字符，则会输出诸如 &amp;nbsp; 之类的字符串来表示它。浏览器会将其显示为 &nbsp;，而不是非断行空格。

要覆盖此默认行为，text 和 value-of 元素提供 disable-output-escaping 属性。如果为此属性指定值 yes，则在将结果树转换为 XML 文档时，text 或 value-of 元素的字符数据内容将不会被转义。因此，要创建一个 `li` 元素，使其在结果 XML 文档中包含对非断行空格字符的引用，我们可以编写

```xml
<li>
<xsl:text
disable-output-escaping="yes">&amp;nbsp;</xsl:text>
</li>
```

此 XSLT 片段对应的 XML 输出为

```xml
<li>&nbsp;</li>
```

按预期工作。请仔细注意其工作原理：在输入到样式表树时，XSLT 处理器将引用 &amp; 转换为和号字符，因此存储在样式表树中的文本节点包含六字符字符串 &nbsp;。如果未禁用输出转义，则这将被输出为 &amp;nbsp;。另一方面，如果在输入 XSLT 文档中尝试使用

```xml
<li>
<xsl:text
disable-output-escaping="yes">&nbsp;</xsl:text>
</li>
```

则会发生 XSLT 处理错误。这是因为 nbsp 实体未为 XSLT 定义（它作为 XHTML DTD 的一部分定义，这就是为什么我们可以在 XHTML 文档中引用它的原因）。

## 7.9.4 XML 结果文档格式化

迄今为止 XSLT 生成的 XML 文档难以阅读，主要原因是 XSLT 文档中包含的空白字符已丢失。此外，我们尚未学习如何向 XML 结果文档添加 XML 声明和/或文档类型声明。本节将解决这些不足之处。

虽然可以通过在 XSLT 文档中插入 text 元素来保留空白字符，但这样做会使 XSLT 文档本身更难以阅读。相反，如果我们希望保留 XSLT 文档中大部分或全部空白字符，可以采用以下方法。XSL 建议要求所有 XSL 应用程序识别所有元素上的 xml:space 属性。此属性的值可以指定为 preserve 或 default。如果为某个元素（无论是 XSLT 还是非 XSLT）指定 preserve，则该元素及其后代元素内的空白字符将被保留（除非后代元素通过为其 xml:space 属性指定 default 来为其自身及其后代元素覆盖此设置）。因此，只需将以下属性规范添加到 XSLT 文档的 transform（根）元素中

```xml
xml:space="preserve"
```

即可导致 XSLT 处理器保留文档中的所有空白字符，这可以大大改善 XSL 结果文档的格式。例如，对图 7.17 和图 7.22 的 XSLT 文档进行此简单更改（生成文件 RSStoHTML3.xsl）后，生成的输出中的 ul 元素变为（我为了可读性换行了 a 元素，但所有其他空白字符均由 XSLT 处理器生成）：

```xml
<ul>

<li>
<a title="Were you aware that example.com is not
href="http://www.example.org/">
Announcing a Sibling Site!</a>
</li>

<li>
<a title="Our new RSS feed is up. Visit us today!"
href="http://www.example.net/">
We're up!
</a>
</li>

</ul>
```

缩进仍然不够完美：li 元素的缩进比 ul 元素少，而它们应该缩进更多。如果我们仔细查看图 7.22 的 XSLT 标记，可以看到原因：生成的缩进与 XSLT 文档中模板的缩进相同。因此，我们可以通过简单修改这些 XSLT 模板的缩进来进一步改善输出缩进。

最后，XSLT 提供了一个 output 元素，可用于控制 XML 结果文档的多个方面。如果此元素出现在 XSLT 文档中，它通常是根元素 transform 的第一个子元素。以下是适用于生成不带 XML 声明的 XHTML 1.0 Strict 文档的 output 元素示例（RSStoXHTML3.xsl 文件包含此元素）：

```xml
<xsl:output
method="xml"
version="1.0"
encoding="UTF-8"
doctype-public="-//W3C//DTD XHTML 1.0 Strict//EN"
doctype-system="http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd"
omit-xml-declaration="yes"
/>
```

version 属性指定生成结果 XML 文档时应遵循的 XML 版本，encoding 指定生成文档时应使用的字符编码。如果输出中包含了 XML 声明（默认情况，在本示例中被覆盖），则这些值将包含在其中。doctype-public 和 doctype-system 属性分别指定文档类型声明中使用的公共标识符和系统标识符。此示例元素导致 XML 结果文档以以下内容开头（为可读性分成多行）：

```xml
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```

XSLT 还有许多其他编程类功能，例如条件和循环处理功能、排序、数字生成等等。但我们已介绍的基本功能足以执行许多有趣的转换，并应为你的进一步学习提供良好的基础。

## 7.10 在浏览器中显示 XML 文档

至此，我们已从服务器端视角介绍了几种核心 XML 技术——DOM、SAX、XPath 和 XSLT。Web 浏览器也为 XML 处理提供了不同级别的支持。由于此类浏览器支持并不统一，且此功能在 Web 上目前似乎并未广泛使用，因此我在此仅简要介绍浏览器对 XML 的支持。

首先，有一种标准机制，可通过 XML 处理指令将样式信息（CSS 或 XSLT）与 XML 文档关联。处理指令是一种特殊的 XML 标记，其语法与 XML 声明类似：标记以 `<?` 开头，以 `?>` 结尾。从语义上讲，XML 应用程序将处理指令视为对应用程序本身的指令，而不是文档中包含的标记和字符数据的一部分。每个处理指令都以一个名为处理指令 *目标* 的名称开头，并可能包含其他字符数据。

用于将样式信息与 XML 文档关联的处理指令的目标为 `xml-stylesheet`。图 7.28 给出了使用此处理指令将 XML 文档与 XSLT 文档关联的文档示例。该指令中的字符数据看起来像属性规范，尽管“属性”值的解析略有不同（例如，这些值中不允许大多数实体引用）。因此，处理指令中的“属性”被称为 *伪属性*。在大多数情况下，`xml-stylesheet` 中允许的伪属性与可能出现在 HTML `link` 元素（用于为其 `rel` 属性指定样式表）中的属性相同，每个伪属性的含义也与其关联的 `link` 属性相同（有关详细信息，请参阅 [W3C-XML-STYLE-1.0]）。因此，在图 7.28 的示例中，处理指令表示应从（相对）URL `HelloWorld.xsl` 加载 MIME 类型为 `text/xsl` 的文档。虽然 text/xsl 不是 IANA 注册的 MIME 类型（我撰写本文时），但 Mozilla 1.4 和 IE6 均将其识别为表示 XSLT 文档。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="HelloWorld.xsl"?>
<message>Hello World!</message>
```

图 7.28 包含 xml-stylesheet 处理指令的 XML 文档，该指令将 XML 文档与 XSLT 文档关联。

