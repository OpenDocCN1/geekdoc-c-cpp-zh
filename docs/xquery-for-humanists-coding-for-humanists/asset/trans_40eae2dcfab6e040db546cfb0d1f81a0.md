

(:~
 : 此主模块的主体对我们的 CSV 文件调用 local:csv-to-xml()。
 :)
let $uri := "books.csv"
return
local:csv-to-xml($uri)

此表达式实现了我们的目标。以下是结果的摘录：

```
<csv>
<row>
<Author>J. Walls</Author>
<Title>The Glass Castle</Title>
<ISBN>074324754X</ISBN>
<Binding>Paperback</Binding>
<Year_Published>2006</Year_Published>
</row>
<!-- removed for excerpt -->
<row>
<Author>L. Bossidy, R. Charan, C. Burck</Author>
<Title>Execution</Title>
<ISBN>9780609610572</ISBN>
<Binding>Hardcover</Binding>
<Year_Published>2002</Year_Published>
</row>
<!-- removed for excerpt -->
</csv>
```

如您所见，我们已成功处理多个作者。我们仍有改进空间。我们可能应该添加一个函数，允许用户指示 CSV 的第一行是否包含标题。我们可以考虑 CSV 格式的其他变体，例如制表符等其他分隔符。为了限制函数需要处理的变体范围，您可以假设 CSV 通过 CSV 验证工具满足一些基本规则。10 如果我们要进一步迎接这一挑战，下一步将是将其转换为模块，并开始针对大量不同的 CSV 进行测试。在探索针对现实世界 CSV 数据测试时代码在哪些地方会出错时，我们将添加或重写现有函数以处理这些边缘情况。但我们将在此结束这一挑战。我们的主要目的是引导您完成编写更实质性程序的过程。

如果我们想从 XQuery 生成 CSV 数据，以便可以在由 Excel 或 OpenRefine 等工具创建的电子表格中查看数据，该怎么办？

想象一下，我们已编辑了最初从 CSV 导入的图书数据（存储为 `books.xml`），现在需要将其转换为 CSV 以反馈到 OpenRefine 进行进一步丰富。我们的方法是反转上面执行的操作。图书数据已经是制表符格式且保持一致，因此我们可以简单地使用 XPath 检索每个 `<row>` 元素及其子元素。我们将使用第一行中元素的名称来确定 CSV 的列名；我们将通过将列名中的下划线替换为空格来撤销空格转下划线的转换。然后，我们将使用每个 `<row>` 元素的子元素作为单元格。我们将每行准备为一个数组，将所有行传递给 `local:rows-to-csv()` 函数，该函数将用逗号连接每行中的单元格（用一对引号括起包含逗号的任何单元格），并用换行符连接这些行。

```
xquery version "3.1";
```

```
(:~
: This module will generate CSV files.
:
: @author Joe Wicentowski
: @version 1.0
:)
```

```
(:~
: This function takes rows of data as arrays and
produces CSV.
:
: @param $rows A sequence of rows, each expressed as an
: array of cells
: @return The CSV
:);
declare function local:rows-to-csv($rows as array(*)) {
let $cell-separator := ',', (: comma :)
let $row-separator := '&#10;', (: newline :)
let $rows-sequence :=
for $row in $rows
return
string-join($row?*, $cell-separator)
let $csv := string-join($rows-sequence, $row-separator) return
$csv
};
```

```
(:~
: The body of this main module prepares rows for
: local:rows-to-csv().
:)
```

```
let $books := fn:doc("books.xml")//row
let $column-names := $books[1]/*/name() ! replace
(.., '_', ' ')
let $header-row := array ( $column-names )
let $body-rows :=
for $book in $books
return
array {
for $cell in $book/*
return
if (contains($cell, ',')) then
'"' || $cell || '"'
else
$cell
})
let $all-rows := ($header-row, $body-rows)
return
local:rows-to-csv($all-rows)
```

这将生成与上面原始数据结构相同的 CSV 格式数据。如果我们要从不太表格化的数据生成 CSV，我们肯定需要调整查询主体中的代码，以提供每行的数据。如果我们发现自己正在更改 `$cell-separator` 变量的值，以便为不同应用程序提供 CSV（这些应用程序需要不同的分隔符，如制表符，或有不同的转义分隔符规则），我们可以向 `local:rows-to-csv()` 函数添加一个参数来传递 `$cell-separator` 值并正确转义，而无需在函数中将这些值“硬编码”。

如果您需要设置处理器的序列化选项以确保正确生成 CSV，请将以下内容添加到查询中：

```
declare namespace output=
"http://www.w3.org/2010/xslt-xquery-serialization";
declare option output:method "text";
declare option output:media-type "text/csv";
```

虽然解析各种变体的 CSV 并非易事，但我们已展示了在 XQuery 中编写基本 CSV 解析器的可能性。创建正确的 CSV 文件更容易，但这需要定制我们的 CSV 生成器，将我们的数据结构“映射”到 CSV 的表格形式。我们希望 EXPath 标准将出现以简化跨平台的 CSV 读写，但与此同时，XQuery 为我们提供了应对所需的工具。

## 12.3 XQuery 与 XSLT

在本最后一小节中，我们将转向与 XSLT 进行互操作。将 XQuery 和 XSLT 一起使用、在两者之间传递 XML 文档是非常常见的。使用 XML 时，什么时候更适合使用 XQuery，什么时候应该使用 XSLT？

如前一章所述，XSLT 代表可扩展样式表转换语言（eXtensible Stylesheet Transformation Language）。XSLT 是比 XQuery 更古老的标准；它基本上自 XML 诞生之初就已存在。在 XML 的早期，它是普通用户可用的唯一基于 XML 的编程语言（实验性原型除外）。XSLT 1.0 内置于大多数 Web 浏览器中，尽管实现不够统一，但仍然受到支持。曾经有一段时间，一些技术人员认为 XSLT 可能会扮演 JavaScript 在浏览器中目前所扮演的角色，但那个时代已经过去了。尽管 XSLT 仍然可用，但没有主要浏览器将其支持更新到 XSLT 2.0 版本（更不用说目前是候选推荐标准的 XSLT 3.0）。具有讽刺意味的是，如果您想在浏览器中使用现代 XSLT，如今最好的选择是 Saxon-JS，它使用 JavaScript 实现 XSLT 语言。

如果不在浏览器中，XSLT 在数字人文领域有什么自然的用武之地？其最佳用例之一是数字版本的制作。正如名称所暗示的那样，XSLT 擅长将 XML 从一种结构转换为另一种结构。在数字版本制作中，常见的模式是使用 TEI 等格式创建和维护版本，同时创建 EPub、HTML、PDF 等衍生格式的其他版本。可以使用 XSLT 样式表来创建这些格式。TEI 等社区会生成现成的 XSLT 样式表库。例如，在使用典型的基于 XSLT 的方法制作 TEI 版本时，每当您在源 TEI 中对底层版本进行添加或删除时，您将使用 XSLT 重新生成这些衍生格式以在 Web 上分发。

当然，您也可以使用 XQuery 编写这些转换。XQuery 与 XSLT 之间的差距在过去几年中显著缩小，两种语言在许多方面正在趋同。XQuery 3.1 和 XSLT 3.0 共享 XPath 3.1——假设您在 XSLT 3.0 中启用了对 XPath 3.1 的支持，您应该能够以微小的更改将任何 XSLT 函数移植到 XQuery。在第八章中，我们演示了如何编写 typeswitch 表达式来模拟 XSLT 模板。如果您精通 XQuery，可能希望继续使用 XQuery 而不是学习 XSLT，尽管两种语言之间有许多相似之处。

话虽如此，您通常会想使用 XSLT，因为有人已经制作了您需要的样式表。何必重复造轮子？您可以使用 XQuery 中的 fn:transform() 函数应用 XSLT 样式表。（正如我们最近看到的添加到 XQuery 的其他功能一样，特别是像这样在 3.1 版本中添加的函数，许多 XQuery 处理器长期以来一直支持其自身的 XSLT 转换函数，并非所有处理器都全部或部分采用了此函数。请查阅您处理器的文档以确认。）假设您有一个 XSLT 样式表，它将上面 CSV 文件转换中使用的 XML 格式的图书目录转换为 HTML 表：

```
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="2.0">
<xsl:template match="/">
<table>
<tr>
<th>Title</th>
<th>Author</th>
</tr>
</table>
<xsl:apply-templates/>
</table>
</xsl:template>
<xsl:template match="row">
<tr>
<td><xsl:value-of select="Title"/></td>
<td><xsl:value-of select="Author"/></td>
</tr>
</xsl:template>
</xsl:stylesheet>
```

如果您将包含图书目录的 XML 文件存储为 books.xml，并将 XSLT 存储为 books.xsl，则可以按以下方式执行转换：

```
xquery version "3.1";

let $stylesheet := doc("books.xsl")
```

