

```
<xsl:value-of select="*bookUtil:ShowText()"/>
</xsl:element>
</xsl:template>
</xsl:stylesheet>
```

这两个重要的新行已高亮显示。首先，你添加在将对象添加到 XsltArgumentList 时创建的命名空间。然后，当你想要进行方法调用时，使用标准的 XSLT 命名空间前缀语法并进行方法调用。

实现此目的的另一种方法是使用 XSLT 脚本。你可以在样式表中包含 C#、Visual Basic 和 JavaScript 代码。此方法的好处是，与当前非 .NET 实现不同，脚本在 XslTransform.Load() 调用时编译；这样，你执行的是已经编译好的脚本。

继续按此方式修改前面的 XSLT 文件。首先，将脚本添加到样式表中。你可以在 books2.xsl 中看到以下更改：

```xml
<?xml-stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
 xmlns:msxsl="urn:schemas-microsoft-com:xslt"
 xmlns:user="http://www.wrox.com">
```

```xml
<msxsl:script language="C#" implements-prefix="user">
string ShowText()
{
return "This came from the ShowText method!";
}
</msxsl:script>
```

```xml
<xsl:output method="xml" indent="yes"/>
<xsl:template match="/">
<xsl:element name="books">
<xsl:apply-templates/>
</xsl:element>
<xsl:template match="bookstore">
<xsl:apply-templates select="book"/>
<xsl:template match="book">
<xsl:element name="discbook">
<xsl:element name="booktitle">
<xsl:value-of select="title"/>
</xsl:element>
<xsl:element name="showtext">
<xsl:value-of select="user:ShowText()"/>
</xsl:element>
</xsl:element>
</xsl:template>
</xsl:stylesheet>
```

再次强调，更改已高亮显示。你设置脚本命名空间，添加代码（该代码是从 Visual Studio .NET IDE 复制粘贴过来的），并在样式表中进行调用。输出与前面示例的输出相同。

## 调试 XSLT

Visual Studio 2010 具有调试转换的功能。你可以逐行单步执行转换、检查变量、访问调用堆栈并设置断点，就像调试 C# 源代码一样。有两种方法可以调试转换：仅使用样式表和输入 XML 文件，或运行转换所属的应用程序。

### 不使用应用程序进行调试

在刚开始创建转换时，有时你并不想运行整个应用程序。你只想让样式表正常工作。Visual Studio 2010 允许你使用 XSLT 编辑器来实现这一点。

将 books.xsl 样式表加载到 Visual Studio 2010 XSLT 编辑器中。在以下行上设置断点：

```xml
<xsl:value-of select="title"/>
```

现在，选择 XML 菜单，然后选择 Debug XSLT。系统会要求你输入 XML 文档。这是你想要转换的 XML。在默认配置下，接下来你将看到图 33-4 中的内容。

![](img/70ec1e507fa16a933b9a183760a019c9_987_0.png)

图 33-4

现在转换已暂停，你可以探索调试源代码时可用的几乎所有相同的调试信息。请注意，调试器正在显示 XSLT、带有当前元素高亮显示的输入文档以及转换的输出。现在你可以逐行单步执行转换。如果你的 XSLT 包含任何脚本，你也可以在脚本中设置断点，并获得相同的调试体验。

### 与应用程序一起调试

如果你想同时调试转换和应用程序，那么在创建 XslCompiledTransform 对象时需要做一处小更改。构造函数有一个重载，其参数为布尔值。该参数为 enableDebug。默认值为 false，这意味着即使你在转换中设置了断点，如果运行调用转换的应用程序代码，断点也不会被命中。如果将参数设置为 true，则会生成 XSLT 的调试信息，断点将被命中。因此，在前面的示例中，创建 XslCompiledTransform 的代码行将更改为此：

```csharp
XslCompiledTransform trans = new XslCompiledTransform(true);
```

现在，当以调试模式运行应用程序时，XSLT 也会具有调试信息，你将在样式表中再次获得完整的 Visual Studio 调试体验。

总结一下，执行转换时需要牢记的关键点是记住使用适当的 XML 数据存储。如果不需要编辑功能，请使用 XPathDocument；如果数据来自 ADO.NET，请使用 XmlDataDocument；如果需要能够编辑数据，请使用 XmlDocument。在每种情况下，你处理的是相同的过程。

## XML 和 ADO.NET

XML 是将 ADO.NET 与世界其他部分连接起来的粘合剂。ADO.NET 从一开始就设计为在 XML 环境中工作。XML 用于在数据存储与应用程序或网页之间传输数据。因为 ADO.NET 在远程处理场景中使用 XML 作为传输，所以数据可以被甚至不知道 ADO.NET 的应用程序和系统使用。由于 XML 在 ADO.NET 编程中的重要性，ADO.NET 开发者了解如何生成和使用 XML 文档非常重要。System.Xml 命名空间还包含可继续利用 ADO.NET 关系数据的类。

示例中使用的数据库来自 AdventureWorksLT 示例应用程序。示例数据库可从 codeplex.com/SqlServerSamples 下载。请注意，AdventureWorks 数据库有多个版本。大多数版本都可用，但 LT 版是简化版，对于本章的目的来说已足够。

### 将 ADO.NET 数据转换为 XML

第一个示例使用 ADO.NET、流和 XML，从数据库中提取一些数据到 DataSet，使用 DataSet 中的 XML 加载 XmlDocument 对象，并将 XML 加载到文本框中。要运行接下来的几个示例，你需要添加以下 using 语句：

```csharp
using System.Data;
using System.Xml;
using System.Data.SqlClient;
using System.IO;
```

连接字符串定义为模块级变量：

```csharp
string _connectionString = "Server = \\SQLEXpress; Database=Adventureworkslt;Trusted_Connection=Yes";
```

ADO.NET 示例在窗体中添加了 DataSet 对象。这样你就可以看到 ADO.NET DataSet 中的数据（因为它绑定到网格），以及加载到文本框中的生成 XML 文档中的数据。以下是第一个示例的代码。示例的第一步是创建标准 ADO.NET 对象以生成 DataSet 对象。创建数据集后，将其绑定到网格。

```csharp
private void button_Click(object sender, EventArgs e)
{
    XmlDocument doc = new XmlDocument();
    DataSet da = new DataSet("XMLProducts");
    SqlConnection conn = new SqlConnection(_connectionString);
    SqlDataAdapter da = new SqlDataAdapter(
        "SELECT Name, StandardCost FROM SalesLT.Product", conn);
    //fill the dataset
    //fill da.Products);
    dataGridView1.DataSource = da.Tables["Products"];
}
```

创建 ADO.NET 对象并绑定到网格后，你将实例化 MemoryStream 对象、StreamReader 对象和 StreamWriter 对象。StreamReader 和 StreamWriter 对象将使用 MemoryStream 来移动 XML：

```csharp
MemoryStream memStrm=new MemoryStream();
StreamReader strmRead=new StreamReader(memStrm);
StreamWriter strmWrite=new StreamWriter(memStrm);
```

你使用 MemoryStream 以便不需要将任何内容写入磁盘；不过，你也可以使用任何基于 Stream 类的对象，例如 FileStream。

下一步是生成 XML。你调用 DataSet 类的 WriteXml() 方法。该方法生成 XML 文档。WriteXml() 有两个重载：一个接受带有文件路径和名称的字符串，另一个添加 mode 参数。此 mode 是 XmlWriteMode 枚举，可能的值如下：

- IgnoreSchema
- WriteSchema
- DiffGram

如果不希望 WriteXml() 在 XML 文件开头写入内联架构，请使用 IgnoreSchema；如果需要架构，请使用 WriteSchema 参数。DiffGram 显示 DataSet 中编辑前后的数据。

```csharp
//Write the xml from the dataset to the memory stream
ds.WriteXml(xmlStream, XmlWriteMode.IgnoreSchema);
memStream.Seek(0, SeekOrigin.Begin);

//read from the memory stream into a XmlDocument object
XmlDocument xmlDoc = new XmlDocument();
xmlDoc.Load(memStream);

//get all of the products elements
XmlNodeList nodeList = doc.SelectNodes("//XMLProducts/Products");
textBox1.Text = "";

foreach (XmlNode node in nodeList)
{
    textBox1.Text += node.InnerXml + "\r\n";
}
```

图 33-5 显示了列表中的数据以及绑定的数据网格。

![](img/70ec1e507fa16a933b9a183760a019c9_989_0.png)

