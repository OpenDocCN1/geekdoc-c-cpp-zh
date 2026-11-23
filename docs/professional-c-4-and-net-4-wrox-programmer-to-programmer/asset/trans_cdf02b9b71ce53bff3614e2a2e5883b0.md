

这一次，您可以在文本框中看到所评估图书的总费用（参见图 33-3）。

现在假设您需要添加一个折扣节点。您可以使用 InsertAfter 方法轻松完成此操作。代码如下：

```csharp
private void button3_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    doc.Load("books.xml");
    XPathNavigator nav = doc.CreateNavigator();
    if (nav.CanEdit)
    {
        XPathNodeIterator iter =
            nav.Select("//bookstore/book/price");
        while (iter.MoveNext())
        {
            iter.Current.InsertAfter("<disc>5</disc>");
        }
    }
    doc.Save("newbooks.xml");
}
```

![](img/70ec1e507fa16a933b9a183760a019c9_982_0.png)

### 图 33-3

在这里，您在 price 元素之后添加 <disc>5</disc> 元素。首先，会选中所有 price 节点。使用 XPathNodeIterator 遍历这些节点，并插入新节点。修改后的文档将以新名称 newbooks.xml 保存。新版本如下所示：

```xml
<?xml version="1.0"?>
<!--This file represents a fragment of a book store inventory database-->
<bookstore>
<book genre="autobiography" publicationdate="1991" ISBN="1-861003-11-0">
<title>The Autobiography of Benjamin Franklin</title>
<author>
<first-name>Benjamin</first-name>
<last-name>Franklin</last-name>
</author>
<price>8.99</price>
<disc>5</disc>
</book>
<book genre="novel" publicationdate="1967" ISBN="0-201-63361-2">
<title>The Confidence Man</title>
<author>
<first-name>Herman</first-name>
<last-name>Melville</last-name>
</author>
<price>11.99</price>
<disc>5</disc>
</book>
<book genre="philosophy" publicationdate="1991" ISBN="1-861001-57-6">
<title>The Gorgias</title>
<author>
<name>Plato</name>
</author>
<price>9.99</price>
<disc>5</disc>
</book>
</bookstore>
```

节点可以插入到所选节点之前或之后。节点也可以被修改，并且可以被删除。如果您需要对大量节点进行更改，使用从 XmlDocument 创建的 XPathNavigator 可能是您的最佳选择。

## System.Xml.Xsl 命名空间

System.Xml.Xsl 命名空间包含 .NET Framework 用于支持 XSL 转换的类。此命名空间的内容可供任何其实现了 XPathNavigable 接口的类的存储区使用。在 .NET Framework 中，当前包括 XmlDocument、XmlDataDocument 和 XPathDocument。同样，与 XPath 一样，您应使用最合适的存储区。如果您计划创建自定义存储区（例如使用文件系统的存储区）并希望能够执行转换，请务必在您的类中实现 XPathNavigator 接口。

XSLT 基于流式拉取模型。因此，您可以将多个转换串联在一起。如果需要，甚至可以在转换之间应用自定义读取器。这在设计上提供了很大的灵活性。

## 转换 XML

第一个示例将使用 XSLT 文件 books.xsl 将 books.xml 文档转换为用于显示的简单 HTML 文档。（此代码位于 XSLSample01 文件夹中。）您需要添加以下 using 语句：

```csharp
using System.IO;
using System.Xml;
using System.Xml.Xsl;
using System.Xml.XPath;
```

以下是执行转换的代码：

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XslCompiledTransform trans = new XslCompiledTransform();
    trans.Load("books.xsl");
    trans.Transform("books.xml", "out.html");
    webBrowser1.Navigate(AppDomain.CurrentDomain.BaseDirectory + "out.html");
}
```

代码下载 XslSample01.sln

转换不能再简单了。首先，创建一个新的 XslCompiledTransform 对象。它加载 books.xsl 转换文档，然后执行转换。在此示例中，使用带文件名的字符串作为输入。输出是 out.html。然后将此文件加载到窗体上使用的 Web 浏览器控件中。您可以使用基于 XPathNavigator 的对象，而不是使用文件名 books.xml 作为输入文档。这可以是任何能够创建 XPathNavigator 的对象。

创建 XmlCompiledTransform 对象并加载样式表后，将执行转换。Transform 方法可以接受 XPathNavigable 对象、Streams、TextWriters、XmlWriters 和 URI 的几乎任何组合作为参数。这在转换流程上提供了很大的灵活性。您可以将一个转换的输出作为下一个转换的输入。

参数选项中还包括 XsltArgumentList 和 XsltResolver 对象。我们将在下一节中介绍 XsltArgumentList 对象。基于 XsltResolver 的对象用于解析当前文档外部的项目。这可能是架构、凭据或当然是样式表等内容。

books.xml 文档是一个相当简单的样式表。该文档如下所示：

```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
<xsl:template match="/">
<html>
<head>
<title>Price List</title>
</head>
<body>
<table>
<xsl:apply-templates/>
</table>
</body>
</html>
<xsl:template match="bookstore">
<xsl:apply-templates select="book"/>
</xsl:template>
<xsl:template match="book">
<tr>
<td><xsl:value-of select="title"/></td>
<td><xsl:value-of select="price"/></td>
</tr>
</xsl:template>
</xsl:stylesheet>
```

## 使用 XsltArgumentList

XsltArgumentList 是一种将带有方法的对象绑定到命名空间的方法。完成此操作后，您可以在转换期间调用这些方法。以下是一个示例：

```csharp
private void button1_Click(object sender, EventArgs e)
{
//new XPathDocument
XPathDocument doc = new XPathDocument("books.xml");
XslTransform trans = new XslTransform();
XsltArgumentList xslArg = new XsltArgumentList();
//Create a new XslCompiledTransform
//new XslTextWriter since we are creating a new xml document
trans.Load("books.xsl");
//Create the XsltArgumentList and new BookUtils object
BookUtils bu = new BookUtils();
//This tells the argumentList about BookUtils
xslArg.AddExtensionObject("urn:XsltSample", bu);
//new XPathNavigator
XPathNavigator nav = doc.CreateNavigator();
//do the transform
trans.Transform(nav, xslArg, xw);
xw.Close();
webBrowser1.Navigate(AppDomain.CurrentDomain.BaseDirectory + "argSample.xml");
}
```

以下是 BooksUtil 类的代码。这是将从转换中调用的类：

```csharp
class BookUtils
{
public BookUtils() { }
public string ShowText()
{
return "This came from the ShowText method!";
}
}
```

以下是转换输出的样子；输出已格式化以便于查看（argSample.xml）：

```xml
<books>
    <disckbook>
        <booktitle>The Autobiography of Benjamin Franklin</booktitle>
        <showtext>This came from the ShowText method!</showtext>
    </disckbook>
    <disckbook>
        <booktitle>The Confidence Man</booktitle>
        <showtext>This came from the ShowText method!</showtext>
    </disckbook>
    <disckbook>
        <booktitle>The Gorgias</booktitle>
        <showtext>This came from the ShowText method!</showtext>
    </disckbook>
    <disckbook>
        <booktitle>The Great Cookie Caper</booktitle>
        <showtext>This came from the ShowText method!</showtext>
    </disckbook>
    <disckbook>
        <booktitle>A Really Great Book</booktitle>
        <showtext>This came from the ShowText method!</showtext>
    </disckbook>
</books>
```

在此示例中，您定义了一个新类 BookUtils。在此类中，您有一个相当无用的方法，它返回字符串 This came from the ShowText method！在 button1_Click() 事件中，您创建 XPathDocument 和 XslTransform 对象。在之前的示例中，您将 XML 文档和转换文档直接加载到 XslCompiledTransform 对象中。这一次，您将使用 XPathNavigator 加载文档。

接下来，您需要编写以下内容：

```csharp
XsltArgumentList argBook=new XsltArgumentList();
BookUtils bu=new BookUtils();
argBook.AddExtensionObject("urn:XslSample",bu);
```

这是您创建 XsltArgumentList 对象的地方。您创建 BookUtils 对象的实例，并在调用 AddExtensionObject() 方法时，传入扩展的命名空间以及您希望能够从中调用方法的对象。在进行 Transform() 调用时，您将传入 XsltArgumentList（argBook），以及您创建的 XPathNavigator 和 XmlWriter 对象。

以下是 booksarg.xsl 文档（基于 books.xsl）：

```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
    xmlns:bookUtils="urn:XslSample">
    <xsl:output method="xml" indent="yes"/>
    <xsl:template match="/">
        <xsl:element name="books">
            <xsl:apply-templates/>
        </xsl:element>
        <xsl:template match="bookstore">
            <xsl:apply-templates select="book"/>
        </xsl:template>
        <xsl:template match="book">
            <xsl:element name="disckbook">
                <xsl:element name="booktitle">
                    <xsl:value-of select="title"/>
                </xsl:element>
            </xsl:element>
            <xsl:element name="showtext">
```

