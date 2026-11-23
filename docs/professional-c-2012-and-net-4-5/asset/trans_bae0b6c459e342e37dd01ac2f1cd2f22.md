

```
settings.ValidationType = ValidationType.Schema;
settings.ValidationEventHandler +=
new System.Xml.Schema.ValidationEventHandler(settings_ValidationEventHandler);
XmlReader reader = XmlReader.Create("books.xml", settings);
while (rdr.Read())
{
if (rdr.NodeType == XmlNodeType.Text)
richTextBox1.AppendText(rdr.Value + "\\r\\n");
}
```

创建 XmlReaderSettings 对象后，架构 books.xsd 会被添加到 XmlSchemaSet 对象中。XmlSchemaSet 的 Add 方法有四个重载。一个接受 XmlSchema 对象。XmlSchema 对象可用于即时创建架构，而无需在磁盘上创建架构文件。另一个重载接受另一个 XmlSchemaSet 对象作为参数。第三个重载接受两个字符串值：目标命名空间和 XSD 文档的 URI。如果目标命名空间参数为 null，则使用空命名空间。第四个重载将目标命名空间和目标命名空间 URI 作为第一个参数，但它使用基于 XmlReader 的对象来读取架构。XmlSchemaSet 在处理要验证的文档之前会预处理架构。

引用架构后，ValidationType 属性被设置为 ValidationType 枚举值之一。这些有效值为 DTD、Schema 或 None。如果所选值设置为 None，则不会发生任何验证。

由于使用的是 XmlReader 对象，如果文档存在验证问题，则直到读取器读取该属性或元素时才会发现。当验证失败确实发生时，会引发 XmlSchemaValidationException。此异常可以在 catch 块中处理；但是，处理异常可能会使控制数据流变得困难。为帮助解决此问题，XmlReaderSettings 类上提供了 ValidationEventHandler。这样，可以在不引发异常的情况下处理验证失败。还有一个 ValidationWarnings 枚举，它不会引发异常。ValidationEvent 传入一个包含 Severity 属性的 ValidationEventArgs 对象。该属性确定事件是由错误还是警告引起的。如果事件是由错误引起的，则导致事件引发的异常也会一并传入。还有一个 message 属性。例如，该消息会在 MessageBox 中显示。

## 使用 XmlWriter 类

XmlWriter 类允许你将 XML 写入流、文件、StringBuilder、TextWriter 或另一个 XmlWriter 实例。与 XmlTextReader 类似，它以向前只读、非缓存的方式执行此操作。XmlWriter 高度可配置，使你可以指定诸如是否缩进内容、缩进量、属性值中使用的引号字符以及是否支持命名空间等内容。与 XmlReader 类似，此配置是通过使用 XmlWriterSettings 对象来完成的。

下面是一个简单示例，演示如何使用 XmlTextWriter 类：

```
private void button9_Click(object sender, EventArgs e)
{
XmlWriterSettings settings = new XmlWriterSettings();
settings.Indent = true;
settings.IndentChars = "\\t";
XmlWriter writer = XmlWriter.Create("newbook.xml", settings);
writer.WriteStartDocument();
//Start creating elements and attributes
writer.WriteStartElement("book");
writer.WriteAttributeString("genre", "Mystery");
writer.WriteAttributeString("publicationdate", "2001");
writer.WriteAttributeString("ISBN", "123456789");
writer.WriteElementString("title", "Case of the Missing Cookie");
writer.WriteStartElement("author");
writer.WriteElementString("name", "Cookie Monster");
writer.WriteEndElement();
writer.WriteElementString("price", "9.99");
writer.WriteEndElement();
writer.WriteEndDocument();
//clean up
writer.Flush();
writer.Close();
}
```

在此示例中，你正在写入名为 newbook.xml 的新 XML 文件，添加新书的数据。请注意，XmlWriter 会用新文件覆盖现有文件。你将在本章后面学习如何将新元素或节点插入现有文档。你正在使用 Create 静态方法实例化 XmlWriter 对象。在此示例中，表示文件名的字符串作为参数传递，同时还传递了一个 XmlWriterSettings 类的实例。

XmlWriterSettings 类具有控制 XML 生成方式的属性。CheckedCharacters 属性是一个布尔值，如果 XML 中的字符不符合 W3C XML 1.0 建议，则会引发异常。Encoding 属性设置用于生成 XML 的编码；默认值为 Encoding.UTF8。Indent 属性是一个布尔值，用于确定是否应缩进元素。IndentChars 属性设置为用于缩进的字符串。默认值为两个空格。NewLine 属性用于确定换行符。在此示例中，你将 Indent 设置为 true，将 NewLine 设置为 \r\n。这会将每个属性放在单独的行上，这可以使生成的 XML 稍微容易阅读一些。

WriteStartDocument 添加文档声明。现在你开始写入数据。首先是 book 元素；接下来，添加 genre、publicationdate 和 ISBN 属性。然后写入 title、author 和 price 元素。请注意，author 元素有一个名为 name 的子元素。

单击按钮时，会生成 booknew.xml 文件，其内容如下：

```
<?xml version="1.0" encoding="utf-8"?>
<book
genre="Mystery"
publicationdate="2001"
ISBN="123456789">
<title>Case of the Missing Cookies</title>
<author>
<name>Cookie Monster</name>
</author>
<price>9.99</price>
</book>
```

元素的嵌套通过注意开始和结束写入元素及属性的时间来控制。当你将 name 子元素添加到 authors 元素时，可以看到这一点。请注意 WriteStartElement 和 WriteEndElement 方法调用的排列方式，以及该排列如何在输出文件中生成嵌套元素。

除了 WriteElementString 和 WriteAttributeString 方法之外，还有几种其他专用写入方法。WriteData 输出一个 CDATA 部分（<![CDATA[ ... ]]>），写出它作为参数接受的文本。WriteComment 以正确的 XML 格式写出注释。WriteChars 写出 char 缓冲区的内容。这与前面显示的 ReadChars 方法的工作方式类似；它们都使用同一组参数。WriteChars 需要一个缓冲区（字符数组）、写入的起始位置（整数）以及要写入的字符数（整数）。

使用基于 XmlReader 和 XmlWriter 的类读取和写入 XML 出人意料地灵活且简单。接下来，你将了解如何通过 XmlDocument 和 XmlNode 类在 System.Xml 命名空间中实现 DOM。

## 在 .NET 中使用 DOM

.NET 中的 DOM 实现支持 W3C DOM Level 1 和 Core DOM Level 2 规范。DOM 是通过 XmlNode 类实现的，该类是一个抽象类，表示 XML 文档的一个节点。

还有一个 XmlNodeList 类，它是节点的有序列表。这是一个动态节点列表，对任何节点所做的任何更改都会立即反映在列表中。XmlNodeList 支持索引访问或迭代访问。

XmlNode 和 XmlNodeList 类构成了 .NET Framework 中 DOM 实现的核心。下表列出了基于 XmlNode 的一些类。

| 类名 | 说明 |
| :--- | :--- |
| XmlLinkedNode | 返回紧邻当前节点之前或之后的节点。向 XmlNode 添加 NextSibling 和 PreviousSibling 属性。 |
| XmlDocument | 表示整个文档。实现 DOM Level 1 和 Level 2 规范。 |
| XmlDocumentFragment | 表示文档树的一个片段 |
| XmlAttribute | 表示 XmlElement 对象的属性对象 |
| XmlEntity | 表示已解析或未解析的实体节点 |
| XmlNotation | 包含在 DTD 或架构中声明的符号 |

下表列出了扩展 XmlCharacterData 的类。

| 类名 | 说明 |
| :--- | :--- |
| XmlCDataSection | 表示文档的 CDATA 部分 |
| XmlComment | 表示 XML 注释对象 |
| XmlSignificantWhitespace | 表示带有空白的节点。仅当 PreserveWhiteSpace 标志为 true 时才会创建节点。 |
| XmlWhitespace | 表示元素内容中的空白。仅当 PreserveWhiteSpace 标志为 true 时才会创建节点。 |
| XmlText | 表示元素或属性的文本内容 |

下表列出了扩展 XmlLinkedNode 的类。

| 类名 | 说明 |
| :--- | :--- |
| XmlDeclaration | 表示声明节点（例如，<?xml version='1.0' ?>） |
| XmlDocumentType | 表示与文档类型声明相关的数据 |
| XmlElement | 表示 XML 元素对象 |
| XmlEntityReferenceNode | 表示实体引用节点 |
| XmlProcessingInstruction | 包含 XML 处理指令 |

如你所见，.NET 提供了适用于你可能遇到的几乎任何 XML 类型的类，这意味着你最终拥有一组非常灵活且强大的工具集。本节无法详细介绍每个类，但你将看到几个示例，让你了解可以完成什么。

