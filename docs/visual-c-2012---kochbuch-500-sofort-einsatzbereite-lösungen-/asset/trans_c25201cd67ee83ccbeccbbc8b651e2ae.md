

```
wordapp.ActiveDocument.FormFields["Text3"].Result = textBox3.Text;
}
```

## 测试

启动程序，填写编辑字段，然后单击按钮。

通过调用 PrintOut 方法，也可以直接从程序中启动打印。可用选项在 Word 帮助的摘录中显示（不难看出，这些都是“打印”对话框的所有选项）：

```
SYNTAX: PrintOut (Background, Append, Range, OutputFileName, From, To, Item, Copies, Pages, PageType, PrintToFile, Collate, FileName, ActivePrinterMacGX, ManualDuplexPrint, PrintZoomColumn, PrintZoomRow, PrintZoomPaperWidth, PrintZoomPaperHeight)
```

不过，更好的做法是让最终用户自行处理打印（这样还可以更换打印机等）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1042_0.png)

## R346 使用 Microsoft Access 打印

通过 Microsoft Access 打印可谓“一举两得”。一方面，你可以将数据保存在 Access 数据库中；另一方面，该数据库还包含所需的报表。第三个优点是：你可以使用 Access 相当直观的报表生成器进行报表设计，无需借助额外工具。

### 引用程序集

要将 COM Interop 程序集引入项目，请单击菜单项“项目|添加引用”，并在“.NET”类别中选择 Microsoft.Office.Interop.Access。

### 界面

仅一个 Windows 窗体和一个按钮。

### 源代码

我们使用带别名的 using 语句，否则命名空间中的标识符会出现大量冲突。

```
using Access = Microsoft.Office.Interop.Access;
```

单击按钮后，我们启动报表输出（仅预览）：

```
private void button1_Click(object sender, EventArgs e)
{
    object n = System.Reflection.Missing.Value;
    var accessapp = new Access.Application();
}
```

成功创建 Access 实例后，即可开始使用 Access：

```
accessapp.OpenCurrentDatabase(Application.StartupPath + @"\Test.mdb");
accessapp.Visible = true;
accessapp.DoCmd.OpenReport("Mitarbeiter", Access.AcView.acViewPreview, n, n,
    Access.AcWindowMode.acWindowNormal, n);
}
```

首先打开所需的数据库，显示 Access 界面，并通过 DoCmd 对象显示所需的报表。

### 语法：

DoCmd.OpenReport(ReportName, View, FilterName, WhereCondition, WindowMode, OpenArgs)

如你所见，传递筛选条件或条件（相当于 SQL 中的 WHERE 子句）也不是问题。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1044_0.png)

## R347 显示打印机配置

在某些应用场景中，希望直接修改默认打印机的属性。使用 Windows 中熟悉的对话框，这也不是问题。

可以通过 Shell API 函数 SHInvokePrinterCommand 显示此对话框。示例展示了具体做法。

### 界面

仅一个 Windows 窗体和一个按钮。

### 源代码

```
using System.Drawing.Printing;
using System.Runtime.InteropServices;

public partial class Form1 : Form
{
```

声明 API 常量：

```
public const int PRINTACTION_PROPERTIES = 1;
```

导入 API 函数：

```
[DllImport("shell32.dll", CharSet = CharSet.Unicode)]
public static extern bool SHInvokePrinterCommand(IntPtr hwnd, UInt32 uAction,
String lpBuf1, String lpBuf2, Int32 fModal);
```

用法：

```
private void button1_Click(object sender, EventArgs e)
{
```

获取默认打印机并显示对话框：

```
PrintDocument pd = new PrintDocument();
SHInvokePrinterCommand(this.Handle, PRINTACTION_PROPERTIES,
pd.PrinterSettings.PrinterName, "", 1);
}
```

## 测试

启动后，只需单击按钮即可调用所需的对话框。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1045_0.png)

## R348 确定各种打印机属性

如果 .NET 类提供的信息仍然不够，也可以通过 Windows Management Instrumentation（简称 WMI）获取信息。

### 界面

向 Windows 窗体添加一个 ListBox。此外，还需添加对 System.Management 程序集的引用。

### 源代码

```
using System.Management;
public partial class Form1 : Form
{
    Mit dem Laden des Formulars erzeugen wir eine ManagementObjectSearcher-Instanz:
    private void Form1_Load(object sender, EventArgs e)
    {
        try
        {
            ManagementObjectSearcher mos = new ManagementObjectSearcher(
                "SELECT * FROM Win32_Printer"; // WHERE DEFAULT = 'True'
        }
        Alle Drucker werden als Collection zurückgegeben:
        foreach (ManagementObject mo in mos.Get())
        {
        }
        Name ausgeben:
        listBox1.Items.Add("DeviceID: " + mo["DeviceID"].ToString());
        Alle definierten Eigenschaften ausgeben:
        foreach (PropertyData pd in mo.Properties)
        {
            if (pd.Value != null)
            listBox1.Items.Add("
                + pd.Name + ", " +
                Convert.ToString(pd.Value));
        }
        catch (Exception ex)
        {
        }
    }
}
```

### 测试

根据打印机数量，显示可能需要几秒钟。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1047_0.png)

注意：如果只想查询当前默认打印机，请使用以下查询 "SELECT * FROM Win32_Printer WHERE DEFAULT = "True""。

### 备注

最有趣的属性之一可能是 PrinterStatus，返回值的含义可参考以下代码片段：

```
...
    foreach (ManagementObject mo in mos.Get())
    {
        listBox1.Items.Add("DeviceID: " + mo["DeviceID"].ToString());
    }
...
    switch (mo["PrinterStatus"].ToString())
    {
        case "1": listBox1.Items.Add("Status: Other"); break;
        case "2": listBox1.Items.Add("Status: Unknown"); break;
        case "3": listBox1.Items.Add("Status: Idle"); break;
        case "4": listBox1.Items.Add("Status: Printing"); break;
        case "5": listBox1.Items.Add("Status: Warmup"); break;
        case "6": listBox1.Items.Add("Status: Stopped"); break;
        case "7": listBox1.Items.Add("Status: Offline"); break;
    }
...
```

## R349 使用 Internet Explorer 打印文档

如果你打算打印 HTML 或 XML 文档，无需重新发明轮子。只需将 Internet Explorer 集成到应用程序中，并让它来完成工作。

### 界面

一个 Windows 窗体、一个 WebBrowser 控件和一个按钮。

### 源代码

```
public partial class Form1 : Form
{
}
Mit Klick auf den Button weisen wir dem WebBrowser-Control ein XML-Dokument zu:
private void button1_Click(object sender, EventArgs e)
{
    webBrowser1.DocumentText =
        "<html><body><span style=\"font-family: Arial\"><strong>Drucktest mittels" +
        " WebBrowser-Control.</br></body></html>";
}
```

注意：在分配 DocumentText 属性后立即尝试打印新文档不会成功。只有在触发 DocumentCompleted 事件后，打印功能才可用。

```
private void webBrowser1_DocumentCompleted(object sender,
    WebBrowserDocumentCompletedEventArgs e)
{
    webBrowser1.Print();
}
```

### 测试

程序启动后，单击按钮以启动打印过程：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1048_0.png)

注意：如果不想显示 WebBrowser，可以通过 Visible 属性将其隐藏。

## R350 暂停打印机

如果已发送打印作业并需要暂停，用户可以在打印机窗口中快速响应，或者你可以使用 WMI 暂时让相关设备停止工作。

遗憾的是，使用自带工具（.NET 类）无法直接访问打印机。

### 界面

带有两个按钮的 Windows 窗体。

> 注意：将 System.Management 程序集引入项目。

### 源代码

```
using System.Management;

public partial class Form1 : Form
{
    Abrufen des Standarddruckers per WMI und Aufruf der Pause-Methode (dies geht nur per Invoke):
    private void button1_Click(object sender, EventArgs e)
    {
        ManagementObjectSearcher mos = new ManagementObjectSearcher(
            "SELECT * FROM Win32_Printer WHERE DEFAULT = 'True'");
        foreach (ManagementObject mo in mos.Get())
            mo.InvokeMethod("Pause", null);
    }

    Natürlich wollen wir auch das Fortsetzen (Resume) ermöglichen:
    private void button2_Click(object sender, EventArgs e)
    {
        ManagementObjectSearcher mos = new ManagementObjectSearcher(
            "SELECT * FROM Win32_Printer WHERE DEFAULT = 'True'");
        foreach (ManagementObject mo in mos.Get())
            mo.InvokeMethod("Resume", null);
    }
}
```

