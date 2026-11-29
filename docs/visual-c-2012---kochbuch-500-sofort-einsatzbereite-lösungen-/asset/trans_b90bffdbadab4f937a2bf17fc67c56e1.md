

## 示例：将简单 XML 数据插入新创建的表中

```sql
INSERT INTO XmlDokumente (Beschreibung, Daten)
VALUES ('Erster Eintrag', '<Daten><Person>Müller</Person><Person>Mayer</Person></Daten>');
```

在上述示例中，我们使用一个格式正确的 XML 文档进行传递。但是，你也可以省略文档的根元素（XML 片段）。不过，如果你不遵守 XML 规则，例如忘记元素或元素重叠，就会出现麻烦。这里由内部 XML 解析器检查什么是允许的，什么是不允许的。

接下来的

```sql
SELECT * FROM XmlDokumente
```

... 将生成以下输出：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1154_0.png)

或者单击上述超链接后：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1154_1.png)

## R390 在 Web 应用程序中显示 XML 文档

在 Web 编程领域，通常需要以吸引人的形式准备和显示 XML 数据。在此方面，XML 控件可为你提供支持，它充当新建 HTML 文档的占位符。该文档在运行时由一个 XML 文件（实际数据）和一个 XSL 文件（XSLT 转换指令）生成。

## 创建 Web 项目

通过“文件/新建/网站”菜单项创建一个新 Web 项目。暂时保留文件系统存储位置。

接下来在设计视图中打开 Default.aspx 文件，并根据以下图示创建界面：

### 格式化输出 XML 文档

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1155_0.png)

将两个 XML 控件放入 HTML 表中，这样可以在运行时合理放置控件的输出。DocumentSource 和 TransformSource 属性应在生成相应文件后再设置。

### 生成 XML 数据

首先，你当然还需要一个提供数据的 XML 源文档。可通过“网站/添加新项/XML 文件”菜单项生成该文档。

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<Adressbuch>
<Adresse>
<Name>Erich Mielke</Name>
<Telefon>01308-123546</Telefon>
</Adresse>
<Adresse>
<Name>Anton Berger</Name>
<Telefon>01308-312313</Telefon>
</Adresse>
<Adresse>
<Name>Paul Schmidt</Name>
<Telefon>0800-6473443</Telefon>
</Adresse>
<Adresse>
<Name>Gerhard Rosengarten</Name>
<Telefon>03232-2342434</Telefon>
</Adresse>
</Adressbuch>
```

注意：在本示例中，我们使用两个不同的转换文件，同样可通过“网站/添加新项”菜单项生成。

### 转换文件 (EinfacheListe.xsl)

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<xsl:stylesheet version="1.0"
xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
<xsl:template match="/">
<html><body>
Eine Tabelle definieren:
<table border="0">
Für jeden Datensatz eine Zeile:
<xsl:for-each select="Adressbuch/Adresse">
<tr>
Zwei Spalten erzeugen:
<td><xsl:value-of select="Name"/></td>
<td><xsl:value-of select="Telefon"/></td>
</tr>
Und die nächste Zeile:
</xsl:for-each>
</table>
</body>
</html>
</xsl:template>
</xsl:stylesheet>
```

### 转换文件 (Tabellenansicht.xsl):

与前一个转换文件的流程类似，但在此情况下我们添加了一些 HTML 格式：

```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<xsl:stylesheet version="1.0"
xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
<xsl:template match="/">
<html>
<body>
<h1>Telefonbuch</h1>
<table border="1">
<tr bgcolor="#EEEEEE">
<th align="left">Name</th>
<th align="left">Telefonnummer</th>
</tr>
<xsl:for-each select="Adressbuch/Adresse">
<tr>
<td><xsl:value-of select="Name"/></td>
<td><xsl:value-of select="Telefon"/></td>
</tr>
</xsl:for-each>
</table>
</body>
</html>
</xsl:template>
</xsl:stylesheet>
```

将上述文档保存在 Web 目录中。将两个 XML 控件的 DocumentSource 属性设置为 "~/.daten.xml"。TransformSource 分别指定转换文件的名称。

### 测试

运行时，你可能会看到以下界面：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1157_0.png)

如你所见，通过简单替换转换文件，可以实现完全不同的结果（当然，你也可以设置其他过滤条件，例如仅输出姓名等）。

## ADO.NET

为了让你能够立即无缝跟随随书提供的所有数据库示例，请注意以下事项：

注意：数据库（Nordwind.mdb 或 Northwind.mdf）通常位于项目目录中（只需将其拖放到解决方案资源管理器中即可）！请确保这些文件的属性设置如下：生成操作=内容，复制到输出目录=如果较新则复制。只有在目标平台设置为“x86”时，访问 Access 数据库才能正常工作（项目|项目名称... 属性|生成|目标平台=x86），因为没有相应的 x64 驱动程序。

## R391 访问 Access 数据库

在本入门示例中，我们将演示如何访问熟悉的示例数据库 Nordwind.mdb，并了解最重要的 ADO.NET 对象。

目标是在 ListBox 中显示所有来自伦敦的客户的公司名称。

### 界面

打开一个新的 Windows 窗体应用程序项目，并在启动窗体上放置两个按钮和一个 ListBox。

### 源代码

首先设置 OLE DB 提供程序类库的命名空间：

```csharp
using System.Data.OleDb;

public partial class Form1 : Form
{
 ...
}
```

在类级别首先引用一个 DataSet 对象：

```csharp
private DataSet ds;
```

“连接到数据库”按钮的事件处理程序（数据库位于应用程序目录中）：

```csharp
private void button1_Click(object sender, System.EventArgs e)
{
}
```

连接字符串：

```csharp
string conStr = "Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Nordwind.mdb";
```

创建 Connection 对象：

```csharp
OleDbConnection conn = new OleDbConnection(conStr);
```

创建一个空的 DataSet 对象：

```csharp
ds = new DataSet();
```

定义 SQL 查询：

```csharp
string selStr = "SELECT * FROM Kunden WHERE Ort = 'London'";
```

创建 DataAdapter 对象：

```csharp
OleDbDataAdapter da = new OleDbDataAdapter(selStr, conn);
```

现在尝试打开数据库连接并通过 DataAdapter 填充 DataSet（你来确定 DataSet 中表的名称，此处为“伦敦客户”）：

```csharp
try
{
    conn.Open();
    da.Fill(ds, "LondonerKunden");
    conn.Close();
    MessageBox.Show("Verbindung mit Nordwind.mdb erfolgreich!");
}
catch(Exception ex)
{
    MessageBox.Show(ex.Message);
}
```

在第二个事件处理程序（“显示数据”）中，只需从（与数据源断开连接的）DataSet 填充 ListBox。

从 DataSet 的 Tables 集合中选择 DataTable 对象：

遍历所有记录并添加到 ListBox：

```csharp
private void button2_Click(object sender, EventArgs e)
{
    DataTable dt = ds.Tables["LondonerKunden"];
    listBox1.Items.Clear();
    foreach (DataRow custRow in dt.Rows)
    listBox1.Items.Add(custRow["Firma"]);
}
```

### 测试

编译后，单击“连接到数据库”按钮。如果出现成功消息，则不仅建立了连接，而且还创建并填充了 DataSet。完成后，连接会立即断开！

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1160_0.png)

现在单击“显示数据”时，你仅使用已断开连接的 DataSet，因为与数据源的连接早已不存在。结果将列出所有位于伦敦的客户的公司名称：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1160_1.png)

### 备注

- 手动输入代码时最常见的错误之一是，在连接字符串中忘记 "... Data Source ..." 内部的空格。
- 将数据库 Nordwind.mdb 复制到项目中（参见第 1165 页）。
- 你无疑会问，为什么我们没有将“连接到数据库”和“显示数据”两个按钮合并为一个，因为那将……

