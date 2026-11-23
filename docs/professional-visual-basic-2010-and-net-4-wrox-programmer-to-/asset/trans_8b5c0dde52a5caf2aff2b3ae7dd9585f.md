

以下三行代码完成了以下操作：

- 创建 XslCompiledTransform 对象
- 使用 Load 方法加载 XSLT 文件 (ConvertLegacyToNewStandard.xslt)
- 使用 Transform 方法将源 XML 文件 (MovieOrdersOriginal.xml) 转换为目标 XML 文件 (MovieOrdersModified.xml)。

请回顾，输入 XML 文档 (MovieOrdersOriginal.xml) 不符合电影供应商链联盟所需的格式。此源 XML 文件的内容如下：

```
<?xml version="1.0" encoding="utf-8" ?>
<FilmOrderList>
<multiFilmOrders>
<FilmOrder>
<name>Grease</name>
<filmId>101</filmId>
<quantity>10</quantity>
</FilmOrder>
</multiFilmOrders>
</FilmOrderList>
```

### 转换中的代码片段

前面 XML 文档展示的格式不符合电影供应商链联盟的格式。要被供应商集体接受，您必须按以下方式转换文档：

- 删除元素 <FilmOrderList>。
- 删除元素 <multiFilmOrders>。
- 将元素 <FilmOrder> 重命名为 <DvdOrder>。
- 重命名元素 <name>（电影名称不应包含在文档中）。
- 将元素 <quantity> 重命名为 <HowMuch，并将 HowMuch 设为 <DvdOrder> 的属性。
- 将元素 <filmId> 重命名为 FilmOrderNumber，并将 FilmOrderNumber 设为 <DvdOrder> 的属性。
- 在属性 FilmOrderNumber 之前显示属性 HowMuch。

转换执行的许多步骤本可使用替代技术实现。例如，您本可将源代码样式属性与序列化结合使用，以生成正确的 XML 属性和 XML 元素名称。如果您事先知道供应商联盟将制定标准，本可编写基于该标准进行序列化的类。关键在于您并不知情，而现在必须将一种标准（您的旧标准）转换为电影供应商联盟新采用的标准。最糟糕的做法是修改现有代码，然后强制所有使用该应用程序的用户升级。为应对新标准而添加额外的转换步骤，要简单得多。

便于转换的 XSLT 文件名为 convertLegacyToNewStandard.xslt。该文件的一部分实现如下：

```
<?xml version="1.0" encoding="utf-8"?>
<xsl:stylesheet version="1.0" xmlns:xslt="http://www.w3.org/1999/XSL/Transform">
<xsl:template match="FilmOrder">
<!-- rename FilmOrder to <DvdOrder>
<xsl:element name="DvdOrder">
<!-- Make element Quantity attribute HowMuch
Notice attribute HowMuch comes before attribute FilmOrderNumber -->
<xsl:attribute name="HowMuch">
<xsl:value-of select="Quantity"/>
<xsl:attribute name="FilmOrderNumber">
<xsl:value-of select="filmId"/>
</xsl:attribute>
</xsl:element>
<!-- end of DvdOrder element -->
</xsl:template>
</xsl:stylesheet>
```

### 转换中的代码片段

在前面的 XSLT 片段中，以下 XSLT 元素用于便于转换：

- `<xsl:template match="FilmOrder">` -- 此模板 XSLT 元素中的所有操作均在原始文档的 FilmOrder 节点上执行。
- `<xsl:element name="DvdOrder">` -- 源文档中对应 FilmOrder 元素的元素将在目标文档中命名为 DvdOrder。
- `<xsl:attribute name="HowMuch">` -- 名为 HowMuch 的属性将包含在先前指定的元素 <DvdOrder> 中。HowMuch 的此属性 XSLT 元素位于 FilmOrderNumber 的属性 XSLT 元素之前。此顺序是作为转换的一部分指定的，以遵循新标准。
- `<xsl:value-of select="Quantity"/>` -- 检索源文档中 <Quantity> 元素的值并将其放入目标文档。此 XSLT 元素-值实例提供与属性 HowMuch 关联的值。

两个新的 XSLT 术语已进入您的词汇表：element 和 attribute。这两个 XSLT 元素名副其实。在 XSLT 中使用元素节点会在目标 XML 文档中放置一个元素，而属性节点会在目标 XML 文档中放置一个属性。ConvertLegacyOrder.xsl 标准 xsl 中的 XSLT 转换过长，此处不便逐一查阅。完整阅读此文件时，请记住，此 XSLT 文件包含在线文档，用于精确指定源文档的哪些方面正在转换为目标 XSLT 文档。例如，以下 XSLT 代码注释指示 XSLT 元素属性即将执行的操作：

```
<!-- Make element 'Quantity' attribute HowMuch
  Notice attribute HowMuch comes before FilmOrderNumber -->
  <xsl:attribute name="HowMuch">
  <xsl:value-of select="Quantity"/>
  </xsl:attribute>
```

### 转换中的代码片段

前面的示例跨越多页，但仅包含三行代码。这表明 XML 不仅仅是学习如何在 Visual Basic 和 .NET Framework 中使用它。除此之外，您还需要很好地理解 XSLT、XPath 和 XQuery。有关这些标准的更多详细信息，请参阅 Wrox 出版的 Professional XML。

## System.Xml.Xsl 中的其他类和接口

我们刚刚仔细了解了 XSLT 和 System.Xml.Xsl 命名空间，但远不止这些。System.Xml.Xsl 命名空间公开的其他类和接口包括以下内容：

- `IXsltContextFunction` -- 此接口在运行时访问 XSLT 样式表中定义的给定函数。
- `IXsltContextVariable` -- 此接口在运行时访问 XSLT 样式表中定义的给定变量。
- XsltArgumentList — 此类包含参数列表。这些参数是 XSLT 参数或 XSLT 扩展对象。XsltArgumentList 对象与 XslTransform 的 Transform 方法配合使用。参数使您能够将单个 XSLT 转换用于多种用途，并根据需要更改转换参数。
- XsltContext — 此类包含 XSLT 处理器的状态。此上下文信息使 XPath 表达式能够解析其各个组件（函数、参数和命名空间）。
- XsltException, XsltCompileException — 这些类包含转换数据时引发的异常相关信息。XsltCompileException 派生自 XsltException，由 Load 方法抛出。

## ASP.NET 中的 XML

大多数专注于 Microsoft 的 Web 开发者通常将 Microsoft SQL Server 或 Microsoft Access 用于数据存储需求。然而，今天大量数据以 XML 格式存储，因此在改进 Microsoft 的核心 Web 技术以便轻松处理此格式方面已取得相当大的进展。

### XmlDataSource 服务器控件

ASP.NET 包含一系列数据源控件，旨在弥合您的数据存储（例如 XML）与可用的数据绑定控件之间的差距。这些新数据控件不仅使您能够从各种数据存储中检索数据，还使您能够在数据绑定到 ASP.NET 服务器控件之前轻松操作数据（使用分页、排序、编辑和筛选）。

鉴于 XML 的重要性，ASP.NET 提供了一个专门用于检索和处理 XML 数据的数据源控件：XmlDataSource。此控件使您能够连接到 XML 数据，并将此数据与任何 ASP.NET 数据绑定控件配合使用。与 SqlDataSource 和 ObjectDataSource 控件一样，XmlDataSource 控件不仅使您能够检索数据，还能插入、删除和更新数据项。随着越来越多的用户转向 XML 数据格式（例如 Web 服务、RSS 源等），此控件是您 Web 应用程序的宝贵资源。

要演示 XmlDataSource 控件的实际效果，请先创建一个简单的 XML 文件并将其包含在您的应用程序中。以下代码反映了一个关于俄罗斯画家的简单 XML 文件：

```
<?xml version="1.0" encoding="utf-8" ?>
<Artists>
<Painter name="Vasily Kandinsky">
<Painting>
<Title>Composition No. 218</Title>
<Year>1919</Year>
</Painting>
</Painter>
<Painter name="Pavel Filonov">
<Painting>
<Title>Formula of Spring</Title>
<Year>1929</Year>
</Painting>
</Painter>
<Painter name="Pyotr Konchalovsky">
<Painting>
<Title>Sorrento Garden</Title>
<Year>1924</Year>
</Painting>
</Painter>
</Artists>
```

