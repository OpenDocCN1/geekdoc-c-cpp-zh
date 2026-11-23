

```
'position to first element
readMovieInfo.Read()
readMovieInfo.ReadStartElement("MovieOrderDump")
Do While (True)
    readMovieInfo.ReadStartElement("FilmOrderList")
    readMovieInfo.ReadStartElement("multiFilmOrders")
    'for each order
    Do While (True)               readMovieInfo.MoveToContent()
        movieId = readMovieInfo.GetAttribute("FilmId")
        readMovieInfo.ReadStartElement("FilmOrder")
        movieName = readMovieInfo.ReadElementString()
        quantity = readMovieInfo.ReadElementString()
        readMovieInfo.ReadEndElement() ' clear </FilmOrder>
        FranticallyFaxTheMovieSupplier(movieName, movieId, quantity)
        ' Should read next FilmOrder node
        ' else quits
        readMovieInfo.Read()
        If (FilmOrder <> readMovieInfo.Name) Then
            Exit Do
        End If
    Loop
    readMovieInfo.ReadEndElement() ' clear </multiFilmOrders>
    readMovieInfo.ReadEndElement() ' clear </FilmOrderList>
    ' Should read next FilmOrderList node
    ' else you quit
    readMovieInfo.Read() ' clear </MovieOrderDump>
    If ("FilmOrderList" <> readMovieInfo.Name) Then
        Exit Do
    End If
Loop
readMovieInfo.ReadEndElement() ' </MovieOrderDump>
End Sub
End Using
```

来自 FilmOrderReader2 的代码片段

值是使用 `ReadElementString` 和 `GetAttribute` 方法从 XML 文件中读取的。请注意，对 `GetAttribute` 的调用是在读取 `FilmOrder` 元素之前进行的。这是因为 `ReadStartElement` 方法会将下一次读取的位置推进到 XML 文件中的下一个元素。在调用 `GetAttribute` 之前调用 `MoveToContent` 可确保当前读取位置位于元素上，而非空白字符上。

在解析流时，已知存在名为 `name` 的元素，且该元素包含电影名称。与其解析开始标签、获取值并解析结束标签，不如使用 `ReadElementString` 方法来获取数据，这样更简单。

本示例的输出是一份传真（留作练习由你完成）。文档格式在解析时仍由 `XmlReader` 验证。

`XmlReader` 类还公开了提供更多关于 XML 文档中数据和解析状态的属性：`IsEmptyElement`、`EOF`、`HasAttributes` 和 `IsStartElement`。

符合 .NET CLR 规范的类型与 XML 类型并非 100% 可互换，因此自 .NET Framework 2.0 引入以来，`XmlReader` 中提供的新方法使得将这些 XML 类型转换为 .NET 类型的过程更加容易。

使用 ReadElementContentAs 方法，您可以轻松执行所需的强制转换：

```
Dim username As String =
    myReader.ReadElementContentAs(GetType(String), DBNull.Value)
Dim myDate As DateTime =
    myXmlReader.ReadElementContentAs(GetType(DateTime), DBNull.Value)
```

除了泛型 ReadElementContentAs 方法外，还为每种常见数据类型提供了特定的 ReadElementContentAs 方法；除这些方法外，还可以使用 ReadInnerXml 和 ReadOuterXml 检索与文档关联的原始 XML。同样，这只是 `XmlReader` 类功能的冰山一角，该类功能非常丰富。

## 处理异常

XML 是文本，可以使用 Read 和 ReadLine 等普通方法轻松读取。每个读取和遍历 XML 的类的一个关键特性是内置对错误检测和处理的支持。为了演示这一点，请考虑名为 Malformed.xml 的文件中发现的以下格式不正确的 XML 文档：

```
<?xml version="1.0" encoding="IBM437" ?>
<FilmOrder FilmId="1010", Qty="10">
<Name>Crash/Name>
</FilmOrder>
```

来自 FilmOrdersReader2 的代码片段

此文档可能不立即显示为格式不正确。通过封装您开发的方法（ReadMovieXml）的调用，您可以看到当 ReadXmlReader 检测到此文档中的格式不正确的 XML 时会引发哪种类型的异常，如 Sub Main() 所示。注释掉调用 MovieManage.xml 文件的行，并取消注释尝试打开 malformed.xml 文件的行：

```
Try
    ReadMovieXml("MovieManage.xml")
    ReadMovieXml("Malformed.xml")
Catch exXml As XmlException
    Console.Error.WriteLine("XML Error: " + exXml.ToString())
Catch ex As Exception
    Console.Error.WriteLine("Some other error: " + ex.ToString())
End Try
```

来自 FilmOrdersReader2 的代码片段

XmlReader 类公开的方法和属性会引发类型为 System.Xml.XmlException 的异常。事实上，System.Xml 命名空间中的每个错误都会引发类型为 XmlException 的异常。尽管这是关于使用 XmlReader 实例的错误的讨论，但所回顾的概念适用于 System.Xml 命名空间中类生成的所有错误。XmlException 扩展了基本的 Exception，以包含有关 XML 文件中错误位置的更多信息。

子程序 ReadMovieXml 处理 Malformed.xml 时显示的错误如下：

```
XML Error: System.Xml.XmlException: The ',' character, hexadecimal value 0x2C,
cannot begin a name. Line 2, position 49.
```

前面的片段表明，元素 <FilmOrder FilmId="101", Qty="10"> 中的属性由逗号分隔。此逗号无效。删除它并再次运行代码会产生以下输出：

```
XML Error: System.Xml.XmlException: This is an unexpected token. Expected
EndElement. Line 5, position 27.
```

同样，您可以识别出精确的错误。在此示例中，您没有结束元素 </FilmOrder>，但有开始元素 <FilmOrder>。

XmlException 类提供的属性（例如 LineNumber、LinePosition 和 Message）在查找错误时提供了有用的精度级别。XmlReader 类在解析 XML 文档方面也公开了精度级别。这种精度通过 XmlReader 的 LineNumber 和 LinePosition 等属性公开。

## 文档对象模型 (DOM)

文档对象模型 (DOM) 是 XML 文件的逻辑视图。在 DOM 中，XML 文档包含在名为 XmlDocument 的类中。文档中的每个节点都可以使用 XmlNode 访问和管理。节点还可以使用专门设计用于处理特定节点类型的类（如 XmlElement、XmlAttribute 等）来访问和管理。XML 文档通过 XmlWriter、TextWriter、Stream 等类以及文件（由类型为 String 的文件名指定）公开的各种方法从 XmlDocument 中提取。XML 文档通过同一类公开的各种加载机制被 XmlDocument 使用。

DOM 风格的解析器与流式解析器在移动方面有所不同。使用 DOM 时，可以向前和向后遍历节点，并可以将节点添加到文档、从文档中删除节点以及更新节点。然而，这种灵活性会带来性能代价。使用流式解析器读取或写入 XML 速度更快。

System.Xml 公开的 DOM 特定类包括以下内容：

- XmlDocument — 对应整个 XML 文档。文档使用 Load 或 LoadXml 方法加载。Load 方法从文件（文件名指定为类型 String）、TextReader 或 XmlReader 加载 XML。可以使用 LoadXml 结合包含 XML 文档的字符串来加载文档。Save 方法用于保存 XML 文档。XmlDocument 公开的类反映了对 XML 文档的 Save 操作。例如，此类实现了以下创建方法：CreateAttribute、CreateDataSection、CreateComment、CreateDocumentFragment、CreateAttributeType、CreateElement、CreateEntityReference、CreateNavigator、CreateNode、CreateProcessingInstruction、CreateSignificantWhitespace、CreateTextNode、CreateWhitespace 和 CreateXmlDeclaration。可以检索文档中包含的元素。其他方法支持检索、导入、克隆、加载和写入节点。

- XmlNode — 对应 DOM 树中的节点。这是其他节点类型类的基类。提供了一组强大的方法和属性来创建、删除和替换节点。节点的内容可以以多种方式遍历：FirstChild、LastChild、NextSibling、ParentNode 和 PreviousSibling。

- XmlElement — 对应 DOM 树中的元素。此类公开的功能包含用于操作元素属性的各种方法。

- XmlAttribute — 对应 DOM 树中元素（XmlElement）的属性。属性包含数据和从属数据列表，因此它是比 XmlNode 或 XmlElement 更简单的对象。XmlAttribute 可以检索其所有者文档（属性，OwnerDocument）、检索其所有者元素（属性，OwnerElement）、检索其父节点（属性，ParentNode）以及检索其名称（属性，Name）。XmlAttribute 的值可通过名为 Value 的读写属性获得。鉴于 XmlDocument、XmlNode、XmlElement 和 XmlAttribute 公开了大量多样的方法和属性（此处列出的远不止这些），显然可以使用这些类生成和操作任何符合 XML 1.0 或 1.1 规范的文档。除了这些面向 XML 流的类之外，这些类还在 XML 文档中提供了更灵活的移动，并允许对 XML 文档进行任何编辑。

DOM 与使用 XML 序列化和反序列化的数据之间也可以进行类似的比较。使用序列化时，节点类型（例如属性或元素）和节点名称在编译时指定。序列化过程生成的 XML 没有即时修改。

