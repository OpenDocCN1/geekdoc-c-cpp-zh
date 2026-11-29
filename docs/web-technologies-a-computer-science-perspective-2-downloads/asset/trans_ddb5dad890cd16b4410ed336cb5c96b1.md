

![](img/c6d57da9075e1512a2e36abf96b9b0f2_434_0.png)

图 7.29 应用 XSLT 转换后，图 7.28 中 XML 文档的浏览器渲染效果。

如果图 7.12 的 XSLT 文档位于 URL HelloWorld.xsl，那么当 Mozilla 1.4 或 IE6 加载图 7.28 的 XML 文档时，浏览器会将 XSLT 文档应用于 XML 文档，然后显示生成的 XHTML 文档，仿佛它被加载到了浏览器中，而不是 XML 文档。Mozilla 中的最终结果如图 7.29 所示；通过查看浏览器标题栏，您可以判断浏览器并非只是显示 XML 文档中的字符数据。但是，如果您查看文档的源代码，您将只看到原始 XML 文档，而不是生成的 XHTML。

或者，可以使用 xml-stylesheet 处理指令将 CSS 样式表应用于 XML 文档。例如，如果 HelloWorld.css 是样式表的 URL

```
/* HelloWorld.css */
message { display: block;
          margin: 8px;
          font-weight: bolder }
```

和 XML 文档

```
<?xml version="1.0" encoding="UTF-8"?>
<!-- HelloWorldStyledCSS.xml -->
<?xml-stylesheet type="text/css" href="HelloWorld.css"?>
<message>Hello World!</message>
```

被加载到 Mozilla 1.4 中，则浏览器将如图 7.30 所示为 XML 文档设置样式。

![](img/c6d57da9075e1512a2e36abf96b9b0f2_434_1.png)

图 7.30 使用 CSS 设置样式的 XML 文档的浏览器渲染效果。

## 7.11 案例研究

迄今开发的博客应用程序在博客条目仅包含纯文本时工作良好。但是，如果博主想要在其条目中添加一些标记，例如简单的格式或超链接，该怎么办？虽然这很好，但我们希望限制可使用的 HTML 元素，以免博主输入的标记意外破坏查看博客页面。例如，不应允许博主在元素上声明 id 属性，因为这些属性可能会意外与页面其他地方定义的 id 属性冲突。

在本章中，我们将开发一个名为 TextCooker 的类，用于处理条目的文本，允许某些 XHTML 元素保留在文本中，并转义其他元素的 XML 特殊字符。对于允许的元素，大多数属性将被删除。该类还将识别一个特殊的非 HTML 元素 displayquote。该元素将被替换为带有 dquote 样式类的 span，该类生成一个浮动注释（图 3.42）。displayquote 的文本也将在 span 外部重复，因此用户只需输入一次文本，但它会出现两次：一次作为正常条目的一部分，一次作为显示的引用。

例如，如果博主在添加条目表单（图 5.30）上输入以下文本

```
<p>
An <a href="http://www.example.com" id="test">anchor</a>
is <displayquote>a simple test</displayquote>,
but it's better than nothing. Now we can <b>bold</b>
and <italicize/>, but not <u>underline</u>.
</p>
<p>
If this is a separate paragraph, then &lt;i&gt;&p&gt; tags are working.
</p>
```

并且用户单击预览按钮，则预览窗口应包含图 7.31 所示的文档。

我们将要求博主输入有效的 XML 标记（当然）。这样，最终生成的页面应该是有效的 XML，我们将能够使用本章描述的一种 XML 技术来处理博主输入的标记。（在功能更完善的应用程序中，我们可能会提供图形工具来标记文本，而不是让博主手动完成。但这超出了我们的范围。）

既然我们大致知道想要完成什么，那么让我们转向开发代码。对上一章开发的应用程序的主要更改是用于烹饪条目文本的方法。该方法的先前版本位于 Entry 类中，如下所示

```
/**
 * Cook text: for now, escape all XML special characters.
 * To DO: Process certain tags in the text.
 */
public String cookText(String rawText) {
    return WebUtil.escapeXML(rawText);
}
```

![](img/c6d57da9075e1512a2e36abf96b9b0f2_436_0.png)

图 7.31 包含各种标记的博客条目预览，有些标记功能正常，其他标记已转换为纯文本。

此代码的新版本将是

```
private String cookText(String rawText)
throws Exception
{
return (new TextCooker()).cook(rawText);
}
```

Entry 构造函数现在也将抛出 Exception。如果 rawText 不是有效的 XML，将生成异常。抛出异常允许向用户显示适当的错误消息，如我们稍后将看到的。

目前，让我们专注于 TextCooker 类。第一个问题是，我们应该使用哪种 XML 技术来实现这个类？虽然可以使用 XSLT 或 DOM 处理，但 SAX 特别适合这项任务。XSLT 和 DOM 都会创建输入的树形表示，这对于我们的应用程序来说是多余的。面向字符串的方法比面向树的方法要合适得多，而这正是 SAX 提供的。

因此，TextCooker 类以以下代码开始：

```
/** Result ("cooked") document. */
StringBuffer cookedText = new StringBuffer();

/* Method for "cooking" raw text. */
public String cook(String rawText)
throws Exception
{
SAXParserFactory saxFactory = SAXParserFactory.newInstance();
XMLReader parser = saxFactory.newSAXParser().getXMLReader();
parser.setContentHandler(new CookHelper());
String rootElement = "roots" + rawText + "/roots";
parser.parse(new InputSource(new StringReader(rawText)));
return cookedText.toString();
}
```

请记住，格式良好的 XML 文档必须有一个单一的根元素。这就是为什么我们将根元素包装在原始文本周围。我们将在后续处理中忽略这些标签。这段代码还说明了一种将 SAX 解析器应用于 String 而非 URL 或文件（如先前示例所示）的技术。除此之外，该代码与先前的 SAX 示例基本相同。

接下来，我们转向事件处理类 CookHelper（我已将其包含在 TextCooker.java 文件中）。该类以以下内容开始：

```
private class CookHelper extends DefaultHandler {
/* Whether or not we are in a displayquote element. */
boolean inQuote = false;

/* Character data collected for current displayquote element. */
StringBuffer charData;

CookHelper() {
super();
}
}
```

请注意，CookHelper 可以访问两个 StringBuffer：charData（由 CookHelper 声明）和 cookedText（由 TextCooker 声明）。cookedText 保存 cook() 方法最终将返回的文本。charData 用于收集 displayquote 元素内的所有字符，以便如前所述对生成的字符串进行重复：一次在 span 内，一次作为纯文本。

图 7.32 显示了 CookHelper 的 startElement() 方法，（请记住）解析器在遇到每个开始标签时会自动调用该方法。如果这是 b、i 或 p 元素的开始，则将开始标签添加到输出字符串中，但会丢弃任何属性。开始标签仅带 href 属性输出，并且该属性值中的任何 XML 特殊字符都会被转义。displayquote 开始标签通常会初始化 charData 以接收 displayquote 内的字符。但是，嵌套的 displayquote 将

```
public void startElement(String namespaceURI,
        String localName, String qname,
        Attributes atts)
        throws SAXException
{
    if (qname.equals("b") || qname.equals("i") ||
            qname.equals("p")) {
        cookedText.append("<" + qname + ">");
    }
    else if (qname.equals("a")) {
        cookedText.append(
                " <a href=\"" +
                WebTechUI1.escapeQuotes(
                        atts.getValue("href"))) +
                "\">");
    }
    else if (qname.equals("displayquote") && !inQuote) {
        inQuote = true;
        charData = new StringBuffer();
    }
    else if (qname.equals("root")) {
        // discard
    }
    // Unrecognized element: escape < and >
    else
        cookedText.append("&lt;" + qname);
    for (int i = 0; i < atts.getLength(); i++) {
        cookedText.append(
                " " + atts.getQName(i) + "=\"" +
                WebTechUI1.escapeXML(atts.getValue(i)) +
                "\"");
    }
    cookedText.append("&gt;");
    return;
}
```

图 7.32 CookHelper 类的 startElement() 方法。

而是将其视为文本。如前所述，根元素是为解析目的添加的，不会出现在输出字符串中。最后，任何其他开始标签都会通过转义标签的小于号和大于号字符转换为文本。标签内的所有属性的转义版本也将被输出。净结果是，当浏览器中显示此类标签的烹饪文本时，它应该完全按照博主输入的方式出现（除了博主输入时的空白字符）。

图 7.33 显示了 CookHelper 的 characters() 方法，SAX 解析器遇到的所有字符数据都会调用该方法。我们希望转义所有此类数据。这似乎可能是不必要的：如果字符数据中包含一个意外的小于字符，解析器不会抛出异常吗？在这种情况下会，但如果它包含 &lt;，则不会抛出异常。相反，这将被转换为小于字符并传递给 characters()。因此，我们必须应用转义，以便将此字符转换回

