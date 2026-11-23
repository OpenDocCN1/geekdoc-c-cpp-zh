

既然 Painters.xml 文件已就位，下一步是使用 ASP.NET DataList 控件，并将此 DataList 控件连接到 <asp:XmlDataSource> 控件，如下所示：

```
<%@ Page Language="vb" AutoEventWireup="false" CodeBehind="Default.aspx.vb" Inherits="XmlWeb_Default" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
<title>Using XmlDataSource</title>
</head>
<body>
<form id="form1" runat="server">
<div>
    <asp:DataList ID="PainterList" runat="server"
    DataSourceID="PainterData">
    <ItemTemplate>
    <p>
    <%# XPath("@name") %><br />
    <%# XPath("Painting/Title") %><i><%# XPath("Painting/Year") %></i><br />
    </p>
    </ItemTemplate>
    </asp:DataList>
    <asp:XmlDataSource ID="PainterData" runat="server"
    DataFile="~/Painters.xml" XPath="Artists/Painter" />
</div>
</form>
</body>
</html>
```

这是一个简单的示例，但它展示了使用 XmlDataSource 控件的强大功能和易用性。请注意本示例中的两个属性。第一个是 DataFile 属性。该属性指向 XML 文件的位置。由于该文件位于 Web 应用程序的根目录中，因此仅为 ~/Painters.xml。XmlDataSource 控件中包含的下一个属性是 XPath 属性。XmlDataSource 控件使用 XPath 在 XML 数据中进行筛选。在此示例中，XmlDataSource 控件获取 <Painter> 元素集中的所有内容。值 Artists/Painter 表示 XmlDataSource 控件导航到指定 XML 文件中的 <Artists> 元素，然后导航到其中的 <Painter> 元素。

接下来，DataList 控件必须将 DataSourceID 指定为 XmlDataSource 控件。在 DataList 控件的 <ItemTemplate> 部分中，可以通过使用 XPath 命令从 XML 文件中检索特定值。XPath 命令用于筛选 XML 文件中的数据。第一个检索到的值是 <Painter> 元素中包含的元素属性 (name)。检索元素的属性时，需在属性名称前加上 @ 符号。在此示例中，只需指定 @name 即可获取艺术家的姓名，接下来的两个 XPath 命令会深入 XML 文件，生成指定的 XPath 命令。在浏览器中运行此代码时，将生成图 9-3 所示的结果。

![](img/855329d412afe94041d9d66af91073f1_413_0.png)

除了处理诸如 Painters.xml 之类的静态 XML 文件外，XmlDataSource 文件还可以处理动态的、可通过 URL 访问的 XML 文件。当今互联网上一种流行的 XML 格式是博客（或网络日志）。博客可以在浏览器中查看（参见图 9-4），也可以通过 RSS 聚合器查看，或者仅作为纯 XML 查看。

![](img/855329d412afe94041d9d66af91073f1_414_0.png)

图 9-4

既然知道了博客中 XML 的位置，就可以将此 XML 与 XmlDataSource 控件一起使用，并在 DataList 控件中显示部分结果。本示例的代码如下所示：

```
<%@ Page Language="vb" AutoEventWireup="False"
    CodeBehind="Default.aspx.vb" Inherits="ViewingRss.Default" %>
<%@Import Namespace="System.Xml" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Viewing RSS Title</title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <asp:DataList ID="RssList" runat="server"
            DataSourceID="RssData">
            <HeaderTemplate>
                <table border="1" cellpadding="3">
            </HeaderTemplate>
            <ItemTemplate>
                <tr>
                    <td>
                        <%# XPath("title") %><br />
                    </td>
                </tr>
                <tr>
                    <td>
                        <%# "published on " + XPath("pubDate") %><br />
                    </td>
                </tr>
                <tr>
                    <td>
                        <%# XPath("description").ToString().Substring(0,100) %>
                    </td>
                </tr>
            </ItemTemplate>
            <AlternatingItemTemplate>
                <tr style="background-color: #0e0e0e;">
                    <td>
                        <br />
                        <%# XPath("title") %><br />
                    </td>
                </tr>
                <tr>
                    <td>
                        <%# "published on " + XPath("pubDate") %><br />
                    </td>
                </tr>
                <tr>
                    <td>
                        <%# XPath("description").ToString().Substring(0,100) %>
                    </td>
                </tr>
            </AlternatingItemTemplate>
            <FooterTemplate>
                </table>
            </FooterTemplate>
        </asp:DataList>
    </div>
    </form>
</body>
</html>
```

ViewingRSS 的代码片段

本示例表明，DataFile 指向用于检索 XML 的 URL。XPath 属性会从 RSS 源中筛选出所有 <item> 元素。DataList 控件会创建一个 HTML 表，并从 RSS 源中提取特定数据元素，例如 <title>、<pubDate> 和 <description> 元素。为了使内容更清晰，仅显示每篇文章的前 100 个字符。

在浏览器中运行此页面，将产生与图 9-5 类似的结果。

![](img/855329d412afe94041d9d66af91073f1_415_0.png)

图 9-5

此方法也适用于 XML Web 服务，即使是那些可以使用 HTTP-GET 传递参数的服务。只需按以下方式设置 DataFile 值：

```
DataFile=http://www.someserver.com/GetWeather.asmx?ZipCode=63101
```

## XmlDataSource 控件的命名空间问题

使用 XmlDataSource 控件时存在一个重大问题：在使用该控件的 XPath 功能时，它无法理解带有命名空间限定的 XML。XmlDataSource 控件无法处理包含命名空间的任何 XML 数据，因此从 XML 中移除任何前缀和命名空间非常重要。

为了简化此操作，XmlDataSource 控件包含 TransformFile 属性。该属性接受你的 XSLT 转换文件，该文件可应用于从 XmlDataSource 控件提取的 XML。这意味着你可以使用 XSLT 文件，以这种方式转换 XML，从而完全从整个 XML 文档中移除前缀和命名空间。此 XSLT 文档的示例如下所示：

```
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="1.0"
xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
<xsl:output method="xml" version="1.0" encoding="UTF-8" indent="yes"/>
<xsl:template match="*">
<!-- Remove any prefixes -->
<xsl:element name="{local-name()}">
<!-- Work through attributes -->
<xsl:for-each select="@*">
<!-- Remove any attribute prefixes -->
<xsl:attribute name="{local-name()}">
<xsl:value-of select="."/>
</xsl:attribute>
</xsl:for-each>
<xsl:apply-templates/>
</xsl:element>
</xsl:template>
</xsl:stylesheet>
```

现在，将此 XSLT 文档放置在应用程序中后，你可以使用 XmlDataSource 控件提取 XML 数据，并从该数据中剥离任何前缀和命名空间：

```
<asp:XmlDataSource ID="XmlDataSource1" runat="server"
DataFile="NamespacesFilled.xml" TransformFile="~/RemoveNamespace.xsl"
XPath="ItemLookupResponse/Items/Item"></asp:XmlDataSource>
```

## Xml 服务器控件

自 ASP.NET 诞生之初起，就一直存在一个名为 Xml 服务器控件的服务器控件。该控件对 XML 文档执行简单的 XSLT 转换操作。该控件易于使用：你只需使用 DocumentSource 属性指向要转换的 XML 文件，并使用 TransformSource 属性指向 XSLT 转换文件即可。

要查看此控件的实际效果，请使用前面所示的 Painters.xml 文件。按以下示例创建你的 XSLT 转换文件：

```
<?xml version="1.0" encoding="utf-8"?>
<xsl:stylesheet version="1.0"
xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
<xsl:template match="/">
<html>
<body>
<h1>List of Painters &amp; Paintings</h1>
<table border="1">
<tr bgcolor="LightGrey">
<th>Name</th>

