

在探索 System.Xml.Serialization 命名空间之前，请花点时间考虑一下术语特性的各种用法。

## 源代码风格特性

至此，你已看到将特性应用于 XML 文档特定部分的示例。Visual Basic 有其自身风格的特性，C# 和其他各种 .NET 语言也是如此。这些特性是指对源代码的注释，用于指定其他应用程序无需原始源代码即可使用的信息或元数据。我们将此类特性称为源代码风格特性。

在 System.Xml.Serialization 命名空间的上下文中，源代码风格特性可用于更改为类的数据成员生成的元素名称，或为类的数据成员生成 XML 特性而非 XML 元素。为演示这一点，我们将使用这些特性更改 FilmOrder 类，以更改输出的 XML。

要重命名为数据成员生成的 XML，将使用源代码风格特性。此源代码风格特性指定，在序列化 FilmOrder 时，name 数据成员表示为 XML 元素 <Title>。指定此内容的实际源代码风格特性如下：

```
<XmlElementAttribute("Title")> Public Name As String
```

更新后的 FilmOrder（包含在 FilmOrderAttributes 项目中）还包含其他源代码风格特性：

- <XmlAttributeAttribute("ID")> 指定 FilmId 将序列化为名为 ID 的 XML 特性。
- <XmlAttributeAttribute("Qty")> 指定 Quantity 将序列化为名为 qty 的 XML 特性。

完整修改后的 FilmOrder 定义如下：

```
Imports System.Xml.Serialization
Public Class FilmOrder
    <XmlElementAttribute("Title")> Public Name As String
    <XmlAttributeAttribute("ID")> Public FilmId As Integer
    <XmlAttributeAttribute("Qty")> Public Quantity As Integer
    Public Sub New()
    End Sub
    Public Sub New(ByVal name As String, _
        ByVal filmId As Integer, _
        ByVal quantity As Integer)
        Me.Name = name
        Me.FilmId = filmId
        Me.Quantity = quantity
    End Sub
End Class
```

请注意，需要包含 System.Xml.Serialization 命名空间以引入所使用的源代码风格特性。

Sub Main() 中的序列化代码不变：

```
Dim serializer As XmlSerializer = _
    New XmlSerializer(GetType(FilmOrder))
Dim MyMovieOrder As FilmOrder = _
    New FilmOrder("Grease", 101, 10)
serializer.Serialize(Console.Out, MyMovieOrder)
Console.ReadLine()
```

此代码生成的控制台输出反映了与类关联的源代码风格特性：

```
<?xml version="1.0" encoding="IBM437"?>
<FilmOrder xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns:xsd="http://www.w3.org/2001/XMLSchema" Id="1001" Qty="10">
 <Title>Grease</Title>
</FilmOrder>
```

将此与不包含特性的早期版本进行比较。

该示例仅演示了 System.Xml.Serialization 命名空间中 XmlAttributeAttribute 和 XmlElementAttribute 类公开的源代码风格特性。此命名空间中还存在多种其他源代码风格特性，它们也控制序列化生成的 XML 形式。

## SYSTEM.XML 文档支持

System.Xml 命名空间实现了多种支持基于标准的 XML 处理的对象。此命名空间支持的 XML 特定标准包括 XML 1.0、文档类型定义 (DTD) 支持、XML 命名空间、XML 架构、XPath、XQuery、XSLT、DOM 级别 1 和 DOM 级别 2（核心实现），以及 SOAP 1.1、SOAP 1.2、SOAP 契约语言和 SOAP 发现。System.Xml 命名空间公开了 30 多个独立类，以便实现这种级别的 XML 标准合规性。

要生成和导航 XML 文档，有两种访问样式：

- 基于流 — System.Xml 公开了多种用于从流读取 XML 和向流写入 XML 的类。这种方法通常是消耗或读取 XML 文档的快速方式，因为它表示一系列串行读取或写入。这种方法的局限性在于，它不将 XML 数据视为由节点、元素和特性等具体实体组成的文档。流可用的一个示例是从套接字或文件接收 XML 文档时。
- 基于文档对象模型 (DOM) — System.Xml 公开了一组对象，用于将 XML 文档作为数据来访问。数据使用 XML 文档树中的实体（节点、元素和特性）来访问。这种 XML 生成和导航样式很灵活，但可能无法产生与基于流的 XML 生成和导航相同的性能。DOM 是编辑和操作文档的绝佳技术。例如，DOM 公开的功能可以简化合并支票账户、储蓄账户和经纪账户。

## XML 流式解析器

基于流的解析器以只向前的方式读取 XML 块，仅将当前节点保留在内存中。使用流解析器解析 XML 文档时，解析器始终指向文档中的当前节点（参见图 9-1）。

System.Xml 命名空间中包含以下访问 XML 流（读取 XML）和生成 XML 流（写入 XML）的类：

- XmlWriter — 此抽象类指定一个非缓存、只向前的流，用于写入 XML 文档（数据和架构）。

| <?xml version="1.0" encoding="utf-8" ?> | 每次调用 XmlReader.Read() |
| :--- | :--- |
| <FilmOrder Id="1001"> | 1 - XmlDeclaration |
| <name>Grease</name> | 2 - XmlAttribute (version) |
| <quantity>10</quantity> | 3 - XmlAttribute (encoding) |
| </FilmOrder> | 4 - XmlElement (FilmOrder) |
| | 5 - XmlAttribute (Id) |
| | 6 - XmlText (Grease) |
| | 7 - XmlText (Grease) |
| | 8 - XmlWhitespace (name) |
| | 9 - XmlWhitespace |
| | 10 - XmlElement (quantity) |
| | 11 - XmlText (10) |
| | 12 - XmlEndElement (quantity) |
| | 13 - XmlWhitespace |
| | 14 - XmlEndElement (FilmOrder) |

- XmlReader — 此抽象类指定一个非缓存、只向前的流，用于读取 XML 文档（数据和架构）。

与 XML 流式解析器相关的类图还涉及另一个类 XslTransform。此类位于 System.Xml.Xsl 命名空间中，并不是 XML 流式解析器。相反，它与 XmlWriter 和 XmlReader 配合使用。此类将在后面详细介绍。

System.Xml 命名空间除了架构图中显示的类之外，还公开了大量其他 XML 操作类。图中显示的类包括以下内容：

- XmlResolver — 此抽象类使用统一资源标识符 (URI) 解析外部 XML 资源。XmlUrlResolver 是 XmlResolver 的一个实现。
- XmlNameTable — 此抽象类为 XML 解析器访问元素或特性名称提供了一种快速方法。

## 写入 XML 流

可以在 .NET 中以编程方式创建 XML 文档。执行此任务的一种方法是将 XML 文档的各个组件（架构、特性、元素等）写入 XML 流。使用单向写入流意味着每个元素及其特性必须按顺序写入——即数据始终写入流的末尾。要实现此目的，请使用可写的 XML 流类（派生自 XmlWriter 的类）。此类可确保你生成的 XML 文档正确实现 W3C 可扩展标记语言 (XML) 1.0 规范和 XML 规范中的命名空间。

既然有了 XML 序列化，为什么还需要这样做？这里需要非常小心地将接口与实现分开。XML 序列化适用于特定类，例如前面示例中使用的 FilmOrder 类。此类是专有实现，而非数据交换的格式。对于这一特定情况，序列化 FilmOrder 时生成的 XML 文档碰巧就是用于订购一些电影时所用的 XML 格式。你可以使用源代码风格特性帮助其符合电影订单摘要的标准 XML 表示，但最终结构与该类绑定。

在不同的应用程序中，如果用于管理整个电影分发的软件想要生成电影订单，则它必须生成适当形式的文档。电影分发管理软件通过使用 XmlWriter 对象来实现此目的。

在回顾 XmlWriter 的细微差别之前，请注意，此类公开了 40 多个方法和属性。本节中的示例提供了概述，涉及这些方法和属性的一个子集。此子集可用于生成与电影订单对应的 XML 文档。

该示例构建生成与电影订单对应的 XML 文档的模块。它使用名为 FilmOrdersWriter 的 XmlWriter 实例，该实例实际上是磁盘上的一个文件。这意味着生成的 XML 文档直接流式传输到此文件。因为 FilmOrdersWriter 变量表示一个文件，所以你需要对文件执行一些操作。例如，你需要确保文件是

- 创建 — 使用 Create 方法创建 XmlWriter 实例 FilmOrdersWriter，并使用 XmlWriterSettings 对象为该对象分配所有属性。
- 打开 — 将 XML 流式传输到的文件 FilmOrdersProgrammatic.xml 通过将文件名传递给与 XmlWriter 关联的构造函数来打开。
- 生成 — 生成 XML 文档的过程将在本节末尾详细介绍。
- 关闭 — 使用 XmlWriter 的 Close 方法关闭文件（XML 流），或者简单地使用 Using 关键字，这可确保在 Using 语句结束时关闭该对象。

