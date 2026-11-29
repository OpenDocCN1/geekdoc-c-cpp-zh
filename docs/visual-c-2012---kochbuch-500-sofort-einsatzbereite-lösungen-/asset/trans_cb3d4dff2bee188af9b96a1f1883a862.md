

```csharp
pageSetupDialog1.PageSettings.Margins.Top =
    (int)(pageSetupDialog1.PageSettings.Margins.Top * 2.54);
pageSetupDialog1.PageSettings.Margins.Right =
    (int)(pageSetupDialog1.PageSettings.Margins.Right * 2.54);
pageSetupDialog1.PageSettings.Margins.Bottom =
    (int)(pageSetupDialog1.PageSettings.Margins.Bottom * 2.54);
}
```

显示对话框：

```csharp
if (pageSetupDialog1.ShowDialog() == DialogResult.OK)
```

在 ListBox 中呈现结果：

```csharp
listBox1.Items.Clear();
```

调用后，页边距将再次以正确的 1/100 英寸单位提供。

```csharp
listBox1.Items.Add("Links = " +
    (pageSetupDialog1.PageSettings.Margins.Left / 2.54).ToString() + " mm");
listBox1.Items.Add("Oben = " +
    (pageSetupDialog1.PageSettings.Margins.Top / 2.54).ToString() + " mm");
listBox1.Items.Add("Rechts = " +
    (pageSetupDialog1.PageSettings.Margins.Right / 2.54).ToString() + " mm");
listBox1.Items.Add("Unten = " +
    (pageSetupDialog1.PageSettings.Margins.Bottom / 2.54).ToString() + " mm");
}
```

### 测试

调用页面设置对话框并输入以下值：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1020_0.png)

ListBox 中的结果显示各种舍入误差，但在大多数情况下可以忽略不计：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1020_1.png)

## R340 显示 Windows 打印机窗口

如果您启动了一个大型打印作业，显示相关的打印机窗口以向用户通报打印进度可能很有意义。

通过 Shell API 的 SHInvokePrinterCommand 函数，此功能可供您使用。

### 界面

只需一个 Windows 窗体和一个按钮。

### 源代码

```csharp
using System.Drawing.Printing;
using System.Runtime.InteropServices;

public partial class Form1 : Form
{

// Deklaration der API-Konstante:
public const uint PRINTACTION_OPEN = 0;

// Einbinden der API-Funktion:
[DllImport("shell32.dll", CharSet = CharSet.Unicode)]
public static extern bool SHInvokePrinterCommand(IntPtr hwnd, UInt32 uAction,
    String lpBuf1, String lpBuf2, Int32 fModal);

private void button1_Click(object sender, EventArgs e)
{

// Fenster für den Standard-Drucker anzeigen:
PrintDocument pd = new PrintDocument();
SHInvokePrinterCommand(this.Handle, PRINTACTION_OPEN,
    pd.PrinterSettings.PrinterName, "", 1);
}
}
```

### 测试

启动后，只需单击按钮即可打开窗口：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1022_0.png)

## R341 打印文本文件

基本上，.NET 中的打印是事件驱动的。每个打印过程都需要一个 `PrintDocument` 对象，其 `Print` 方法调用 `PrintPage` 事件过程，在其中必须实现打印单页的实际代码。

在以下示例中，将在默认打印机上打印一个文本文件。

### 界面

一个带有两个 `Buttons` 的表单足以供我们测试。

### 源代码

```csharp
using System.Drawing.Printing;
using System.IO;
// für Dateioperationen

public partial class Form1 : Form
{
    ...
    private Font fnt;
    private StreamReader reader;
    ...
}
```

为了展示替代方案，这次我们不从工具箱拖放 `PrintDocument` 对象，而是通过手写代码自行创建：

```csharp
private PrintDocument doc;
```

启动活动：

```csharp
protected override void OnLoad(System.EventArgs e)
{
    fnt = new Font("Arial", 12);
}
```

我们也不应忘记注册 PrintPage 事件处理：

```csharp
this.doc.PrintPage += new
    System.Drawing.Printing.PrintPageEventHandler(this.doc_PrintPage);
    base.OnLoad(e);
}
```

### 打印：

```csharp
private void button1_Click(object sender, EventArgs e)
{
    try
    {
        reader = new StreamReader("Test.txt"); // Lesezugriff auf Textdatei
        doc.Print(); // Druckvorgang starten
        reader.Close();
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

### PrintPage 事件（在每页开始时触发）：

```csharp
private void doc_PrintPage(object sender, PrintPageEventArgs e)
{
    float max = 0; // Zeilen pro Seite
    float y = 0; // y-Position
    int i = 0; // Zeilenzähler
    float left = e.MarginBounds.Left; // linke Randbreite
    float top = e.MarginBounds.Top; // obere Randbreite
    string line = null; // Zwischenspeicher für eine Zeile
}
```

### 确定每页最大行数：

```csharp
max = e.MarginBounds.Height / fnt.GetHeight(e.Graphics);
```

### 打印页面的每一行：

```csharp
while (i < max)
{
    line = reader.ReadLine(); // nächste Zeile aus Datei lesen
    if ((line == null)) // wenn Dateiende noch nicht erreicht ist
    {
```

### 计算新的垂直打印位置：

```csharp
y = top + i * fnt.GetHeight(e.Graphics);
```

### 打印下一行：

```csharp
e.Graphics.DrawString(line, fnt, Brushes.Black, left, y, new StringFormat());
i++;
}
```

```csharp
else i = (int)max + 1; // Abbruch erzwingen, wenn Dateiende erreicht ist
}
Falls mehr Zeilen, dann nächste Seite drucken:
if ((line == null))
    e.HasMorePages = true;
else
    e.HasMorePages = false;
}
}
```

### 测试

单击打印按钮，连接的默认打印机很快就会开始工作。

> 注意：在我们的示例中假设没有行超过页面宽度！

### 备注

- 要打印的文本文件 Test.txt 在本例中位于项目的 \bin\Debug 子目录中。通过使用文件对话框，您可以自由确定位置。
- 源代码可以以多种方式改进，例如通过控制页面宽度或插入打印预览，参见例如：
- ▶ R342 打印 TextBox 的内容

## R342 打印 TextBox 的内容

使用 .NET 打印功能绘制图形相对简单。然而，文本输出（DrawString 方法）则相当麻烦，因为您在 .NET 类库中找不到怀旧的 Print "Hallo" 方法，而是必须自己像素级地处理所有细节，如打印位置、换行、行高等。

### 界面

除了一个文本框（TextBox）（MultiLine = True）外，您还需要一个 PrintDialog 和一个 PrintDocument 组件。

将 printDialog1 的 Document 属性连接到 printDocument1。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1025_0.png)

### 源代码

```csharp
public partial class Form1 : Form
{
    ...

    Die "Drucken"-Schaltfläche:
    private void button1_Click(object sender, EventArgs e)
    {
        if (printDialog1.ShowDialog() == DialogResult.OK)
        {
            try
            {
                printDocument1.Print();
            }
            catch
            {
                MessageBox.Show("Fehler beim Drucken", "Fehler");
            }
        }
    }

    Der obligate PrintPage-Eventhandler erledigt, wie nicht anders zu erwarten ist, das eigentliche
    Drucken:
    private void printDocument1_PrintPage(object sender,
        System.Drawing.Printing.PrintPageEventArgs e)
    {
        Graphics g = e.Graphics;
        Rectangle printRec = e.MarginBounds;
        Font fnt = textBox1.Font;
Umrandung drucken:
    g.DrawRectangle(Pens.Black, printRec);
    float x = printRec.X, y = printRec.Y;
Zeilenhöhe bestimmen:
    float lineH = g.MeasureString("X", fnt).Height;
Layoutformat festlegen (deaktiviert Textumbruch während des Formatierens):
    StringFormat sf = new StringFormat(StringFormatFlags.NoWrap);
Alle Zeilen durchlaufen:
    for (int i = 0; i < textBox1.Lines.Length; i++)
    {
    RectangleF rectf = new RectangleF(x, y, printRec.Width, lineH);
Zeile drucken:
    g.DrawString(textBox1.Lines[i], fnt, Brushes.Black, rectf, sf);
    y += lineH;
    }
}
}
```

### 测试

启动程序，输入一些文本并启动打印过程。

### 备注

只有当文本框的内容适合单页打印时，程序才能令人满意地工作。否则，需要实现页面控制，这需要大得多的工作量。

## R343 全面配置打印机

这个相当详尽的"配方"的目标是全面展示各个打印机组件的交互，以及通过代码或对话框进行配置。总共十个示例页面说明了设计打印输出的各种可能性。

