

## 跳转到文档开头:

```vb
Public Sub GotoStart()
    oVC.JumpToFirstPage()
End Sub
```

## 跳转到文档末尾:

```vb
Public Sub GoToEnd()
    oVC.JumpToLastPage()
    oVC.JumpToEndOfPage()
End Sub
```

## 将文件另存为 PDF:

```vb
Public Sub SaveAsPDF(ByVal filename As String)
    Dim args(1) As Object
    args(0) = MakePropertyValue("FilterName", "writer_pdf_Export")
    args(1) = MakePropertyValue("FilterName", args)
    oDoc.storeToURL(ConvertToURL(filename), args)
End Sub
```

## 关闭文档:

```vb
Public Sub CloseDocument()
    oDoc.Close(True)
End Sub
```

以下内部函数源自网络¹，可简化对 OpenOffice 对象的访问：

## 创建对象属性:

```vb
Private Function MakePropertyValue(ByVal cName, ByVal uValue) As Object
    Dim oPropertyValue As Object
    oPropertyValue = oStarOffice.Bridge_GetStruct("com.sun.star.beans.PropertyValue")
    oPropertyValue.Name = cName
    oPropertyValue.value = uValue
    MakePropertyValue = oPropertyValue
End Function
```

## 将路径转换为 URL:

```vb
Private Function ConvertToURL(ByVal strFile As String) As String
    strFile = Replace(strFile, "\\", "/")
    strFile = Replace(strFile, ":", "|")
    strFile = Replace(strFile, " ", "%20")
    strFile = "file:///" & strFile
    ConvertToURL = strFile
End Function
```

## 创建特殊服务对象:

```vb
Private Function CreateUnoService(ByVal strServiceName) As Object
    Dim oServiceManager As Object
    oServiceManager = CreateObject("com.sun.star.ServiceManager")
    CreateInstance = oServiceManager.createInstance(strServiceName)
End Function
```

¹ http://www.kalitch.com/fr/clients/doc/VB_API00_en.html

在构造函数中，我们创建中央 ServiceManager 对象：

```vb
Public Sub New()
    oStarOffice = CreateObject("com.sun.star.ServiceManager")
End Sub
End Class
```

## 编译

> 注意：最后编译类库以创建所需的程序集。

## C# 应用程序

至此，我们对 VB 地区的简短探索就结束了，又回到了我们熟悉的编程语言。

## 引用 VB 程序集

在 Solution 中选择 C# 项目，并添加对上面创建的 VB 类库的引用（添加引用|项目）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_620_0.png)

接下来，我们就能享受该程序集的全部功能，只需导入命名空间即可。

## 界面

界面仅包含一个按钮和一个 FileSaveDialog。

## 源代码

为了不将示例局限于简单的 "Hello World"，我们希望以格式化方式输出 XML 文件的内容。

> 注意：所需的 XML 文件位于书籍的示例数据中。

```
Import der beiden benötigten Namespaces:
using OOWLib; // unsere VB-Library
using System.Xml.Linq;
...
public partial class Form1 : Form
{
}

Eine Instanz für die Elemente der XML-Datei:
private XElement ArtikelListe;

public Form1()
{
    InitializeComponent();
}

Hier laden wir die XML-Beispieldaten:
ArtikelListe = XElement.Load("Artikel.xml");
}

Mit dem Klick auf die Schaltfläche beginnen die hektischen Aktivitäten:
private void button1_Click(object sender, EventArgs e)
{
}

Eine Instanz des Writers erstellen¹:
cOOWriter oow = new cOOWriter();

Ein neues Dokument anlegen:
oow.NewDocument();

Formatvorlage Überschrift1 auswählen und Textausgabe:
oow.SetStyle("Überschrift 1");
oow.InsertString("Lagerdaten");
```

## 新段落和标准格式:

```
oow.NewParagraph();
oow.SetStyle("Standard");
```

## 换行:

```
oow.NewLine();
```

以下是针对 XML 数据中所有 Article 元素的循环:

```
foreach (XElement Artikel in ArtikelListe.Elements())
{
```

## 粗体:

```
oow.Bold = true;
```

## 文本输出:

```
oow.InsertString("Artikelnr : ");
oow.Bold = false;
oow.InsertString(Artikel.Element("ArtikelNr").Value);
oow.NewLine();
// Textausgabe
oow.Bold = true;
oow.InsertString("Artikelname : ");
oow.Bold = false;
oow.InsertString(Artikel.Element("Artikelname").Value);
oow.NewLine();
// Textausgabe
oow.Bold = true;
oow.InsertString("Lagerbestand : ");
oow.Bold = false;
oow.InsertString(Artikel.Element("Lagerbestand").Value);
oow.NewLine();
oow.NewLine();
}
```

最后，我们希望将生成的 Writer 文档另存为 PDF 文件：

```
if (saveFileDialog1.ShowDialog() == System.Windows.Forms.DialogResult.OK)
oow.SaveAsPDF(saveFileDialog1.FileName);
oow = null;
}
}
}
```

## 测试

单击按钮后，您应得到以下输出（前提是已安装 OpenOffice.org）：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_623_0.png)

PDF 格式导出也应该可以顺利实现。您可以使用 Acrobat Reader 验证成功。

## 备注

这个配方很好地说明了 MS 编程语言之间的互补性有多么有意义，以及两个 .NET 编程语言之间的数据交换是多么容易实现。

> 注意：即使使用上述示例能够很快获得可用结果，许多 OpenOffice 功能也只能以不便的方式访问（例如剪贴板）。

在这种情况下，可在以下位置找到帮助：

链接：http://forum.openoffice.org/en/forum/

## R195 通过 OLE 自动化访问 MS Access

由于 VBA 至今仍被用作 Microsoft Access 的编程语言，因此不幸的是，我们不得不接受与现代 .NET 编程语言（如 Visual Basic 或 Visual C#）相比，VBA 的功能相当有限。尤其是在分布式环境中，即 Intranet 和 Internet 应用程序，使用 VBA（如果有的话）只能非常不便地进行开发。

要从 C# 访问 Access 数据库，主要有两种替代方案：

- 自动化
- ADO.NET。

众所周知，Automation 允许一个应用程序几乎 "远程控制"另一个应用程序。如果您对 Access 特定的功能感兴趣，例如 Access 报表的打印或预览功能、显示和操作 Access 窗体或调用宏，则应使用 Automation。

在本示例中，我们将展示如何通过 OLE 自动化访问 Access 报表。为了不让事情过于简单，我们将通过一个 Access 窗体来调用该报表，其中需要输入区域限制。

> 注意：要跟踪本示例，您必须有 Microsoft Access 可用！

## 界面

创建新的 Windows 窗体应用程序。在主窗体上放置一个按钮。

通过菜单 [项目][添加引用 ...] 打开相应的对话框，在 COM 选项卡上设置对 Microsoft Access 15.0 Object Library 的引用：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_624_0.png)

## 源代码

为避免与命名空间 Microsoft.Office.Interop.Access 相关的不愉快问题（与标识符重叠），我们分配一个别名：

```csharp
using ACC = Microsoft.Office.Interop.Access;
using System.Runtime.InteropServices;
...
public partial class Form1 : Form
{
```

“访问 Access”按钮：

```csharp
private void button1_Click(object sender, EventArgs e)
{
```

我们的主例程负责打开数据库 Test.mdb 并显示窗体“调用报告”。此外还演示了控件的操作：

```csharp
ACC.Application oAccess = null;
ACC.Form oForm = null;
string dbPath = null; // 数据库路径到 Test.mdb
```

为自动化启动新的 Access 实例：

```csharp
oAccess = new ACC.Application();
```

确保 Access 可见：

```csharp
oAccess.Visible = true;
```

确定数据库路径（出于简单起见，数据库位于应用程序目录中）：

```csharp
dbPath = Application.StartupPath + "\\Test.mdb";
```

打开数据库（共享模式）：

```csharp
oAccess.OpenCurrentDatabase(filePath: dbPath, Exclusive: false);
```

关闭可能已打开的窗体：

```csharp
foreach (ACC.Form oFormWithinLoop in oAccess.Forms)
{
    oForm = oFormWithinLoop;
    oAccess.DoCmd.Close(ObjectType: ACC.AcObjectType.acForm,
                        ObjectName: oFormWithinLoop.Name,
                        Save: ACC.AcCloseSave.acSaveNo);
}
```

