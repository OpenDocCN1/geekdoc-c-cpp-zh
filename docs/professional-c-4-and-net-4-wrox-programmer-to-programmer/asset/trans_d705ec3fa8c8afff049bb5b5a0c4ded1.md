

```
writer.WriteElementString("title", "Case of the Missing Cookie");
writer.WriteStartElement("author");
writer.WriteElementString("name", "Cookie Monster");
writer.WriteEndElement();
writer.WriteElementString("price", "9.99");
writer.WriteEndDocument();
writer.Flush();
writer.Close();
}
```

代码下载 XMLReaderSample.sln

在这里，你正在写入一个名为 booknew.xml 的新 XML 文件，添加新书的数据。请注意，XmlWriter 会用新文件覆盖现有文件。你将在本章后面学习如何将新元素或节点插入到现有文档中。你正在使用 Create 静态方法实例化 XmlWriter 对象。在此示例中，一个表示文件名的字符串作为参数传递，同时还传递了一个 XmlWriterSettings 类的实例。

XmlWriterSettings 类具有控制 XML 生成方式的属性。CheckedCharacters 属性是一个布尔值，如果 XML 中的字符不符合 W3C XML 1.0 建议，则会引发异常。Encoding 类设置用于生成 XML 的编码；默认值为 Encoding.UTF8。Indent 属性是一个布尔值，用于确定元素是否应缩进。IndentChars 属性设置为用于缩进的字符串。默认值为两个空格。NewLine 属性用于确定换行符。在前面的示例中，NewLineOnAttributes 设置为 true。这将把每个属性放在单独一行，这可以使生成的 XML 稍微容易阅读一些。

WriteStartDocument() 添加文档声明。现在你开始写入数据。首先是 book 元素；接下来，添加 genre、publicationDate 和 ISBN 属性。然后写入 title、author 和 price 元素。请注意，author 元素有一个名为 name 的子元素。

单击按钮时，将生成 booknew.xml 文件，其内容如下：

```
<?xml version="1.0" encoding="utf-8"?>
<book>
 genre="Mystery"
 publicationDate="2001"
 ISBN="123456789">
 <title>Case of the Missing Cookie</title>
 <author>
 <name>Cookie Monster</name>
 </author>
 <price>9.99</price>
</book>
```

元素的嵌套通过注意开始和结束写入元素和属性的时机来控制。当你将 name 子元素添加到 authors 元素时，可以看到这一点。请注意 WriteStartElement() 和 WriteEndElement() 方法调用的排列方式，以及该排列如何在输出文件中生成嵌套元素。

除了 WriteElementString() 和 WriteAttributeString() 方法之外，还有几种其他专用的写入方法。WriteData() 输出一个 CDATA 节点 (<![CDATA[]]>)，写出其作为参数的文本。WriteComment() 以正确的 XML 格式写出注释。WriteChars() 写出 char 缓冲区的内容。其工作方式与你之前查看过的 ReadChars() 方法类似；两者都使用相同类型的参数。WriteChars() 需要一个缓冲区（字符数组）、写入的起始位置（整数）以及要写入的字符数（整数）。

使用基于 XmlReader 和 XmlWriter 的类读取和写入 XML 出人意料地灵活且简单。接下来，你将学习如何通过 XmlDocument 和 XmlNode 类在 System.Xml 命名空间中实现 DOM。

## 在 .NET 中使用 DOM

.NET 中的 DOM 实现支持 W3C DOM 第 1 级和核心 DOM 第 2 级规范。DOM 是通过 XmlNode 类实现的，该类是一个抽象类，表示 XML 文档的一个节点。

还有一个 XmlNodeList 类，它是节点的有序列表。这是一个动态的节点列表，对任何节点的任何更改都会立即反映在列表中。XmlNodeList 支持索引访问或迭代访问。

XmlNode 和 XmlNodeList 类构成了 .NET Framework 中 DOM 实现的核心。下表列出了一些基于 XmlNode 的类。

| 类名 | 说明 |
| :--- | :--- |
| XmlLinkedNode | 返回当前节点之前或之后的节点。向 XmlNode 添加 NextSibling 和 PreviousSibling 属性。 |
| XmlDocument | 表示整个文档。实现 DOM 第 1 级和第 2 级规范。 |
| XmlDocumentFragment | 表示文档树的一个片段。 |
| XmlAttribute | 表示 XmlElement 对象的属性对象。 |
| XmlEntity | 表示已解析或未解析的实体节点。 |
| XmlNotation | 包含在 DTD 或架构中声明的符号。 |

下表列出了扩展 XmlCharacterData 的类。

| 类名 | 说明 |
| :--- | :--- |
| XmlCDataSection | 表示文档的 CDATA 节点。 |
| XmlComment | 表示 XML 注释对象。 |
| XmlSignificantWhitespace | 表示带有空白的节点。仅当 PreserveWhitespace 标志为 true 时才创建节点。 |
| XmlWhitespace | 表示元素内容中的空白。仅当 PreserveWhitespace 标志为 true 时才创建节点。 |
| XmlText | 表示元素或属性的文本内容。 |

下表列出了扩展 XmlLinkedNode 的类。

| 类名 | 说明 |
| :--- | :--- |
| XmlDeclaration | 表示声明节点 (<?xml version='1.0' ?>)。 |
| XmlDocumentType | 表示与文档类型声明相关的数据。 |
| XmlElement | 表示 XML 元素对象。 |
| XmlEntityReferenceNode | 表示实体引用节点。 |
| XmlProcessingInstruction | 包含 XML 处理指令。 |

如你所见，.NET 提供了适合你可能遇到的几乎任何 XML 类型的类。因此，你最终拥有一组非常灵活且强大的工具集。本节不会详细介绍每个类，但你将看到几个示例，让你了解可以完成什么。

## 使用 XmlDocument 类

XmlDocument 及其派生类 XmlDataDocument（本章后面将讨论）是你将在 .NET 中用于表示 DOM 的类。与 XmlReader 和 XmlWriter 不同，XmlDocument 提供读取和写入功能以及对 DOM 树的随机访问。XmlDocument 类似于 MSXML 中的 DOM 实现。如果你有使用 MSXML 编程的经验，使用 XmlDocument 会感到很自在。

本节介绍一个示例，该示例创建一个 XmlDocument 对象，从磁盘加载文档，并使用 title 元素中的数据加载文本框。这与你在“使用 XmlReader 类”部分构建的示例之一类似。这里的区别在于，你将选择要使用的节点，而不是像在基于 XmlReader 的示例中那样遍历整个文档。

以下是创建 XmlDocument 对象的代码。请注意与 XmlReader 示例相比，它看起来有多简单：

```
private void button1_Click(object sender, System.EventArgs e)
{
    //doc is declared at the module level
    //change path to match your path structure
    _doc.Load("books.xml");

    //get only the nodes that we want.
    XmlNodeList nodeList = doc.GetElementsByTagName("title");
    foreach (XmlNode node in nodeList)
    {
        textBox1.Text = "";
        textBox1.Text += node.OuterXml + "\r\n";
    }
}
```

代码片段 frmXMLDOM.cs

请注意，你还需要在模块级别为本节中的示例添加以下声明：

```
private XmlDocument doc=new XmlDocument();
```

如果你只想做这些，使用 XmlReader 加载文本框将是一种更高效的方法，因为你只需遍历文档一次即可完成。这正是 XmlReader 设计用于处理的工作类型。但是，如果你想修改节点，使用 XmlDocument 是更好的方法。

以下是使用 XPath 语法从文档中检索一组节点的示例：

```
private void button2_Click(object sender, EventArgs e)
{
    //doc is declared at the module level
    //change path to match your path structure
    doc.Load("books.xml");

    //get only the nodes that we want.
    XmlNodeList nodeList = _doc.SelectNodes("//bookstore/book/title");
    foreach (XmlNode node in nodeList)
    {
        //iterate through the XmlNodeList
        textBox1.Text += node.OuterXml + "\r\n";
    }
}
```

代码片段 frmXMLDOM.cs

