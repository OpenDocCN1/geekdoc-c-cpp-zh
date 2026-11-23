
要将数据加载到列表框中，需使用 XPathNodeIterator.Current 属性。这会基于 XPathNodeIterator 所指向的节点创建一个新的 XPathNavigator 对象。在此示例中，你正在为文档中的一个 book 节点创建 XPathNavigator。

下一个循环获取此 XPathNavigator，并通过发出另一种 select 方法（即 SelectDescendants 方法）来创建另一个 XPathNodeIterator。这会为你提供一个 XPathNodeIterator，其中包含 book 节点的所有子节点及子节点的子节点。

然后，你对 XPathNodeIterator 执行另一个 MoveNext 循环，并使用元素名称和元素值加载文本框。图 34-2 显示了运行代码后屏幕的外观。请注意，novel 是列出的唯一图书。

如果你想要计算这些图书的总费用怎么办？XPathNavigator 包含 Evaluate 方法，正是为此而设。Evaluate 有三个重载。第一个重载包含一个字符串，即 XPath 函数调用。第二个重载使用 XPathExpression 对象作为参数，第三个重载使用 XPathExpression 和 XPathNodeIterator 作为参数。以下代码与前面的示例类似，只不过这次会遍历文档中的所有节点。末尾的 Evaluate 方法调用会计算所有图书的总费用：

```csharp
private void button2_Click(object sender, EventArgs e)
{
    //modify to match your path structure
    XPathDocument doc = new XPathDocument("books.xml");
    //create the XPath navigator
    XPathNavigator nav = ((XPathNavigable)doc).CreateNavigator();
    //create the XPathIterator of book nodes
    XPathNodeIterator iter = nav.Select("/bookstore/book");
    textBox1.Text = "";
    while (iter.MoveNext())
    {
        XPathNodeIterator newIter =
            iter.Current.SelectDescendants(XPathNodeType.Element, false);
        while(newIter.MoveNext())
        {
            textBox1.Text += newIter.Current.Name + ": " + newIter.Current.Value +
            "\r\n";
        }
    }
    textBox1.Text += "=====================================" + "\r\n";
    textBox1.Text += "Total Cost - " + nav.Evaluate("sum(/bookstore/book/price)");
}
```

这次，你将在文本框中看到计算出的图书总费用（参见图 34-3）。

现在假设你需要添加一个折扣节点。你可以使用 InsertAfter 轻松地完成此操作。代码如下：

```csharp
private void button3_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    doc.Load("books.xml");
    XPathNavigator nav = doc.CreateNavigator();
    if (nav.CanEdit)
    {
        XPathNodeIterator iter = nav.Select("/bookstore/book/price");
        while (iter.MoveNext())
        {
            iter.Current.InsertAfter("<disc>5</disc>");
        }
    }
    doc.Save("newbooks.xml");
}
```

![](img/9fdff676649c44eb6299d9627f96c2c3_1073_0.png)

在此，你已在 price 元素之后添加了 `<disc>5</disc>` 元素。首先，会选中所有 price 节点。使用 XPathNodeIterator 遍历这些节点，并插入新节点。修改后的文档将以新名称 newbooks.xml 保存。新版本如下所示：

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
</book>
<book genre="novel" publicationdate="1967" ISBN="0-201-63361-2">
<title>The Confidence Man</title>
<author>
<first-name>Herman</first-name>
<last-name>Melville</last-name>
</author>
<price>11.99</price>
</book>
<book genre="philosophy" publicationdate="1991" ISBN="1-861001-57-6">
<title>The Gorgias</title>
<author>
<name>Plato</name>
</author>
<price>9.99</price>
</book>
</bookstore>
```

节点可以插入到选定节点之前或之后。节点也可以被更改和删除。如果你需要更改大量节点，使用从 XmlDocument 创建的 XPathNavigator 可能是你的最佳选择。

## System.Xml.Xsl 命名空间

System.Xml.Xsl 命名空间包含 .NET Framework 用于支持 XSL 转换的类。此命名空间的内容可供任何实现 XPathNavigable 接口的类的存储区使用。在 .NET Framework 中，当前包括 XmlDocument、XmlDataDocument 和 XPathDocument。与 XPath 一样，请使用最合理的存储区。如果你计划创建自定义存储区（例如使用文件系统的存储区），并且希望能够执行转换，请务必在你的类中实现 XPathNavigable 接口。

XSLT 基于流式拉取模型。因此，你可以将多个转换链接在一起。如果需要，甚至可以在转换之间应用自定义读取器。这提供了很大的设计灵活性。

![](img/9fdff676649c44eb6299d9627f96c2c3_1074_0.png)

图 34-3

## 转换 XML

你将查看的第一个示例使用 XSLT 文件 books.xsl，将 books.xml 文档转换为用于显示的简单 HTML 文档。（此代码位于 XSLSample01 文件夹中。）你需要添加以下 using 语句：

```csharp
using System.IO;
using System.Xml.Xsl;
using System.Xml.XPath;
```

执行转换的代码如下（代码文件 XslSample01.sln）：

```csharp
private void button1_Click(object sender, EventArgs e)
{
    XslCompiledTransform trans = new XslCompiledTransform();
    trans.Load("books.xsl");
    trans.Transform("books.xml", "out.html");
    webBrowser1.Navigate(AppDomain.CurrentDomain.BaseDirectory + "out.html");
}
```

转换不会比这更简单了。首先，会创建一个新的 XslCompiledTransform 对象。它加载 books.xsl 转换文档，然后执行转换。在此示例中，使用包含文件名的字符串作为输入。输出是 out.html。然后，此文件会加载到窗体上使用的 Web 浏览器控件中。你可以不使用文件名 books.xml 作为输入文档，而是使用基于 XPathNavigator 的对象。这可以是任何能够创建 XPathNavigator 的对象。

创建 XslCompiledTransform 对象并加载样式表后，即执行转换。Transform 方法可以接受 XPathNavigable 对象、Streams、TextWriters、XmlWriters 和 URI 的几乎任何组合作为参数。这为转换流程提供了很大的灵活性。你可以将一个转换的输出作为下一个转换的输入。

XsltArgumentLists 和 XslResolver 对象也包含在参数选项中。你将在下一节中了解 XsltArgumentList 对象，基于 XsltResolver 的对象用于解析当前文档外部的项目。这可能包括架构、凭据，或者当然，样式表。

books.xsl 文档是一个相当简单的样式表。它如下所示：

```xml
<xsl:stylesheet version="1.0"
    xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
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
</xsl:template>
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

XsltArgumentList 提供了一种方法，用于将带有方法的对象绑定到命名空间。完成此操作后，你可以在转换期间调用这些方法。示例如下：

```csharp
private void button3_Click(object sender, EventArgs e)
{
    // new XPathDocument
    XPathDocument doc = new XPathDocument("books.xml");
    // new XslTransform
    XslCompiledTransform trans = new XslCompiledTransform();
    trans.Load("booksarg.xsl");
    // new XsltArgumentList since we are creating a new xml document
    XsltArgumentList argList = new XsltArgumentList("argSample.xml", null);
    // create the XsltArgumentList and new BookUtils object
    XsltArgumentList argBook = new XsltArgumentList();
    BookUtils bu = new BookUtils();
    // add the argumentList about BookUtils
    argBook.AddExtensionObject("urn:XsltSample", bu);
    // new XPathNavigator
    XPathNavigator nav = doc.CreateNavigator();
    // do the transform
    trans.Transform(nav, argBook, xwl);
    xwl.Close();
    webBrowser1.Navigate(AppDomain.CurrentDomain.BaseDirectory + "argSample.xml");
}
```

以下是 BookUtils 类的代码，该类将从转换中调用（代码文件 BookUtils.cs）：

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

以下是转换的输出，已格式化以便于查看（代码文件 argSample.xml）：

```xml
<books>
<discbook>
<booktitle>The Autobiography of Benjamin Franklin</booktitle>
<showtext>This came from the ShowText method!</showtext>
</discbook>
<discbook>
<booktitle>The Confidence Man</booktitle>
<showtext>This came from the ShowText method!</showtext>
</discbook>
<discbook>
<booktitle>The Gorgias</booktitle>
<showtext>This came from the ShowText method!</showtext>
</discbook>
<discbook>
<booktitle>The Great Cookie Caper</booktitle>
<showtext>This came from the ShowText method!</showtext>
</discbook>
</books>
```
