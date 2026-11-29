

传递给 characters() 的数据，Java String 类具有一个构造函数，它按相同顺序接受三个参数，并生成包含相应字符的 String 对象。StringBuffer 类提供了类似的三参数 append() 方法；有关使用此方法的示例，请参见图 7.10。

请注意，元素中的所有字符数据不一定会在单次调用中传递给 characters()。相反，数据可能会分多次传递，每次调用包含任意数量的字符。在实践中，如果字符数据包含实体引用（例如 &lt;），则倾向于出现这种情况。解析器将实体引用所代表的字符传递给 characters()，而不是表示引用本身的字符。例如，在如下标记中

```
<p>A &lt; character must be escaped.</p>
```

SAX 解析器可能会三次调用 characters()：首先处理两个字符 A，然后处理字符 <，最后处理 p 元素中的其余字符数据。但 &lt; 字符串本身不会传递给 characters()。

虽然大部分字符数据是通过对 characters() 的调用传递给应用程序的，但有一个例外需要注意。当验证性解析器遇到元素中不允许包含字符数据的内容空白字符时——解析器会调用 ignorableWhitespace() 而不是 characters()。ignorableWhitespace() 接受与 characters() 相同的三个参数，并且与 characters() 类似，不能保证所有相关字符数据都会在单次 ignorableWhitespace() 调用中传递。此类空白是“可忽略”的，因为它没有语义目的；它仅为了格式化 XML 文档而被允许。非验证性解析器在遇到可忽略空白时，可以选择调用 ignorableWhitespace() 或 characters()；JAXP 解析器在有选择时始终调用 characters()。

如您所料，DefaultHandler 还定义了一个什么都不做的 endElement() 方法。每当遇到结束标记时，就会调用 endElement()。此外，当遇到空元素标记时，会在为该标记调用 startElement() 方法后立即调用 endElement()。endElement() 的参数与 startElement() 的前三个参数相同，并且具有相同的语义。

图 7.10 中的 PrintElementsHelper 类说明了 endElement() 和 characters() 方法的用法。如果将此类的实例传递给 XMLReader 的 setContentHandler() 方法，则 XMLReader 解析的 XML 文档中每个 Link 元素的字符数据将打印到 System.out。例如，如果在图 7.1 的 XML 文档上运行，将生成以下输出：

Link data: http://www.example.com/
Link data: http://www.example.org/
Link data: http://www.example.net/

/* Helper class containing SAX event handler methods */
private static class PrintElementsHelper extends DefaultHandler {

    //** Whether or not we are in a link element */
    boolean inLink = false;

    /** Character data collected for the current link element */
    StringBuffer charData;

    /** Constructor (allows for superclass initialization) */
    PrintElementsHelper() {
        super();
    }

    /** Process the start of an element */
    public void startElement(String namespaceURI, String localName,
            String qName, Attributes atts)
            throws SAXException {
        if (qName.equals("link")) {
            inLink = true;
            charData = new StringBuffer();
        }
        return;
    }

    /** Process character data */
    public void characters(char chars[], int firstChar, int nChars)
            throws SAXException {
        if (inLink) {
            charData.append(chars, firstChar, nChars);
        }
        return;
    }

    /** Process the end of an element. If link, output
     * collected character data. */
    public void endElement(String namespaceURI, String localName,
            String qName)
            throws SAXException {
        if (qName.equals("link")) {
            System.out.println("Link data: " + charData.toString());
            inLink = false;
        }
        return;
    }
}

图 7.10 打印 XML 文档中 Link 元素内包含的字符数据的 DefaultHandler 实例。此类是 SAXPrintLinks.java 的一部分。

请注意，此类假设 startElement() 和 endElement() 的 qName 参数非空，可以通过确保已启用本节前面所述的 namespace-prefixes SAX 特性来保证。

此前，我们了解到，当解析器接收到格式不正确的 XML 文档时，会抛出 SAXException。如果验证性解析器读取 XML 文档并检测到验证错误（例如元素的内容错误），则解析器会调用事件处理类（传递给 setContentHandler() 的 DefaultHandler 子类）的 error() 方法。此方法的签名为：

```
public void error(SAXParseException spe) throws SAXParseException {...}
```

其中 SAXParseException 是下文将讨论的 SAXException 的子类。DefaultHandler 提供的默认 error() 方法什么都不做。当发生验证错误时，导致解析器抛出异常的简单方法是用抛出其参数的方法覆盖默认方法：

```
public void error(SAXParseException spe) throws SAXParseException {
    throw spe;
}
```

然后解析器会将此 SAXParseException 抛给调用应用程序。

如果应用程序捕获 SAXParseException（或将捕获的 Exception 或 SAXException 强制转换为 SAXParseException），则可以通过调用 SAXParseException 的 getLineNumber() 和 getColumnNumber() 方法来获取 XML 文档中错误的大致位置信息。此外，任何 SAXException 对象（包括 SAXParseException）都可能包装另一个 Exception。如果是这种情况，调用 getException() 将返回表示包装 Exception 的非空值。如果存在此类包装异常，通常在该对象上调用 printStackTrace() 等调试辅助工具，比直接在 SAXException 对象上调用更有用。因此，大多数应用程序中，以下异常处理代码比图 7.8 中所示的代码更好：

```
catch (SAXParseException spe) {
    System.err.println("Parse error at line " +
    spe.getLineNumber() +
    ", character " +
    spe.getColumnNumber());
    if (spe.getException() != null) {
    spe.getException().printStackTrace();
    }
    else {
    spe.printStackTrace();
    }
}
catch (SAXException se) {
    if (se.getException() != null) {
    se.getException().printStackTrace();
    }
    else {
    se.printStackTrace();
    }
}
catch (Exception e) {
    e.printStackTrace();
}
```

最后，尽管图 7.8 示例中的 parse() 方法将 URI 作为其参数，但这并非 SAX 解析所独有。事实上，基于 DOM 的 DocumentBuilder 类也有一个接受表示 URI 的字符串参数的 parse() 方法。由于 XML 从一开始就设计用于通过 Web 传输数据，XML 解析器可以通过 URI 相对轻松地访问 XML 文档，这不足为奇。此外，XMLReader.parse() 方法的第二种形式将 org.xml.sax.InputSource 的实例作为其参数。InputSource 实例反过来可以从 java.io.InputStream 或 java.io.Reader 构造。因此，SAX 风格的处理可以轻松应用于各种 XML 输入源。事实上，在下一节中，我们将学习（其中包括）SAX 处理甚至可以应用于由 DOM 树表示的文档。

## 7.7 转换 XML 文档

SAX 解析器可以被视为一种机制，用于将 XML 文本文档转换为与原始文档中包含的标记和字符数据相对应的事件流。同样，DOM 解析器将 XML 文档转换为 DOM 树。事实上，JAXP 提供了标准化 API，用于在这三种表示形式（XML 文档、SAX 事件流或 DOM 树）之间相互转换。此外，JAXP 允许 Java 程序使用可扩展样式表语言（XSL）从一个 XML 文档中提取数据、处理该数据，并生成包含处理后数据的另一个 XML 文档。例如，可以使用 XSL 从 XML 文档中提取信息并将其嵌入 XHTML 文档中，以便可以使用 Web 浏览器查看该信息。

在本节中，我们将学习如何在 XML 表示形式（文本、DOM 和 SAX 事件）之间执行 JAXP 转换，并介绍用于 XSL 的 JAXP API。在后续章节中，我们将介绍 XSL 本身的两个关键组件：XPath 和 XSLT。

### 7.7.1 在 XML 表示形式之间转换

在前面的章节中，我们学习了如何使用 JAXP 工厂方法将文本格式的 XML 文档转换为 DOM 对象树。我们还了解到，可以通过 Java DOM API 方法（如 createElement()、appendChild() 等）修改 DOM 树。但我们没有学习如何“反转”解析操作并生成内部 DOM 树的文本表示。我们将通过展示如何将 DOM 树转换为 XML 文本文档，开始对 XML 转换的研究。

此任务可以在 JAXP 中完成，如图 7.11 的程序所示。该程序首先将文本 XML 文档读入 DOM Document 对象，然后修改该对象（请回顾，在 Java DOM API 中，getParentNode()

