

## 界面（主窗体 Form1）

按照下图设计界面：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1027_0.png)

将四个不可见的组件（位于图像底部）通过 Documents 属性与 printDocument1 关联。

文本框和图片框仅作为要打印的文本或图形的容器。

## 界面（打印预览 Form2）

使用以下界面，我们不会赢得任何美誉，这仅关乎基本原理的展示。您用于界面设计的组件取决于您的想象力。最重要的是 PrintPreview-Control。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1028_0.png)

## 源代码（Form1）

```csharp
using System.Drawing.Printing;
public partial class Form1 : Form
{
}
```

一个全局变量可帮助我们显示或打印正确的页面：

```csharp
private int page;
```

以下例程在标准对话框更改后更新组合框：

```csharp
private void aktualisieren()
{
    comboBox1.Text = printDocument1.PrinterSettings.PrinterName;
    comboBox2.Items.Clear();
    foreach (PaperSize ps in printDocument1.PrinterSettings.PaperSizes)
        comboBox2.Items.Add(ps);
    comboBox2.Text = printDocument1.DefaultPageSettings.PaperSize.ToString();
    if (printDocument1.DefaultPageSettings.Landscape)
        comboBox3.SelectedIndex = 0;
    else
        comboBox3.SelectedIndex = 1;
    comboBox4.Items.Clear();
    foreach (PrinterResolution res in printDocument1.PrinterSettings.PrinterResolutions)
        comboBox4.Items.Add(res);
    comboBox4.Text = printDocument1.DefaultPageSettings.PrinterResolution.ToString();
}
```

程序启动时，我们首先用可用打印机的名称填充 comboBox1 并更新显示：

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    foreach(String s in PrinterSettings.InstalledPrinters)
        comboBox1.Items.Add(s);
    aktualisieren();
}
```

显示标准打印对话框：

```csharp
private void Button2_Click(object sender, EventArgs e)
{
    printDialog1.ShowDialog();
    aktualisieren();
}
```

设置页面（注意单位换算错误）：

```csharp
private void Button3_Click(object sender, EventArgs e)
{
    pageSetupDialog1.PageSettings.Margins.Left =
        (int)(pageSetupDialog1.PageSettings.Margins.Left * 2.54);
    pageSetupDialog1.PageSettings.Margins.Top =
        (int)(pageSetupDialog1.PageSettings.Margins.Top * 2.54);
    pageSetupDialog1.PageSettings.Margins.Right =
        (int)(pageSetupDialog1.PageSettings.Margins.Right * 2.54);
    pageSetupDialog1.PageSettings.Margins.Bottom =
        (int)(pageSetupDialog1.PageSettings.Margins.Bottom * 2.54);
    pageSetupDialog1.ShowDialog();
    aktualisieren();
}
```

启动打印过程或打印预览：

```csharp
private void printDocument1_BeginPrint(object sender, PrintEventArgs e)
{
    page = 1;
    printDocument1.DocumentName = "Mein erstes Testdokument";
}
```

实际打印页面始终发生在 PrintDocument 对象的 PrintPage 事件中：

```csharp
private void printDocument1_PrintPage(object sender,
    System.Drawing.Printing.PrintPageEventArgs e)
{
```

一个用于视觉效果的随机数：

```csharp
Random rnd = new Random();
```

定义一个笔：

```csharp
Pen p = new Pen(System.Drawing.Color.Black, 1);
```

一个用于更轻松访问 Graphics 对象的变量：

```csharp
Graphics g = e.Graphics;
```

当前要打印的页面：

```csharp
int printpage = 0;
```

切换到毫米：

```csharp
g.PageUnit = GraphicsUnit.Millimeter;
```

考虑打印区域：

```csharp
switch (e.PageSettings.PrinterSettings.PrintRange)
{
    case PrintRange.SomePages:
        printpage = page + e.PageSettings.PrinterSettings.FromPage - 1;
        break;
    case PrintRange.AllPages:
        printpage = page;
        break;
}
```

打印相应页面（1 到 10）：

```csharp
switch (printpage)
{
    case 1:
```

一些矩形（10 x 10 毫米）：

```csharp
g.FillRectangle(new SolidBrush(Color.Blue), 30, 30, 100, 100);
g.FillRectangle(new SolidBrush(Color.Green), 40, 40, 100, 100);
g.FillRectangle(new SolidBrush(Color.Yellow), 50, 50, 100, 100);
g.FillRectangle(new SolidBrush(Color.Cyan), 60, 60, 100, 100);
g.FillRectangle(new SolidBrush(Color.Red), 70, 70, 100, 100);
break;
case 2:
```

第 2 页上的一些线条：

```csharp
g.DrawLine(new Pen(Color.Black, 10), 50, 100, 150, 200);
g.DrawLine(new Pen(Color.Black, 10), 50, 200, 150, 100);
break;
case 3:
```

## 输出原始大小的图形：

```csharp
g.DrawString("Grafik 100%", new Font("Arial", 10, FontStyle.Bold,
    GraphicsUnit.Millimeter), Brushes.Black, 70, 50);
g.DrawImage(pictureBox1.Image, 50, 100);
break;
case 4:
```

## 将图形缩放到 10 厘米宽：

```csharp
g.DrawString("Grafik 10cm breit", new Font("Arial", 10, FontStyle.Bold,
    GraphicsUnit.Millimeter), Brushes.Black, 70, 50);
g.DrawImage(pictureBox1.Image, 50, 100,
    pictureBox1.Image.Height * 100 / pictureBox1.Image.Width);
g.DrawRectangle(new Pen(Color.Black, 0.1f), 50, 100, 100,
    pictureBox1.Image.Height * 100 / pictureBox1.Image.Width);
break;
case 5:
```

## 显示页边距：

```csharp
g.DrawString("Seitenränder", new Font("Arial", 10, FontStyle.Bold,
    GraphicsUnit.Millimeter), Brushes.Black, 70, 50);
g.PageUnit = GraphicsUnit.Display;
g.DrawRectangle(new Pen(Color.Black), e.MarginBounds);
g.PageUnit = GraphicsUnit.Millimeter;
break;
case 6:
```

## 输出文本（左对齐）：

```csharp
RectangleF rect = new RectangleF();
rect = RectangleF.opImplicit(e.MarginBounds);
g.PageUnit = GraphicsUnit.Display;
g.DrawString(TextBox1.Text, new Font("Arial", 10, FontStyle.Bold,
    GraphicsUnit.Millimeter), Brushes.Black, rect);
g.PageUnit = GraphicsUnit.Millimeter;
break;
case 7:
```

## 输出文本（居中）：

```csharp
RectangleF rect1 = new RectangleF();
StringFormat format = new StringFormat();
format.Alignment = StringAlignment.Center;
rect1 = RectangleF.opImplicit(e.MarginBounds);
g.PageUnit = GraphicsUnit.Display;
g.DrawString(TextBox1.Text, new Font("Arial", 10, FontStyle.Bold,
    GraphicsUnit.Millimeter), Brushes.Black, rect1, format);
g.PageUnit = GraphicsUnit.Millimeter;
break;
case 8:
```

## 输出整个页面区域上的随机线条：

```csharp
g.DrawString("Zufallslinien ohne Clipping", new Font("Arial", 10,
    FontStyle.Bold, GraphicsUnit.Millimeter), Brushes.White, 70, 50);

g.PageUnit = GraphicsUnit.Display;
for (int i = 0; i < 500; i++)
    g.DrawLine(p, 0, 0, rnd.Next(e.PageBounds.Width),
        rnd.Next(e.PageBounds.Height));
break;
case 9:
```

注意：将输出与打印预览进行比较，您会发现打印预览未考虑物理页边距。

## 打印输出时考虑页边距：

```csharp
g.DrawString("Zufallslinien mit Clipping", new Font("Arial", 10,
    FontStyle.Bold, GraphicsUnit.Millimeter), Brushes.White, 70, 50);
g.PageUnit = GraphicsUnit.Display;
g.SetClip(e.MarginBounds);
for (int i = 0; i < 500; i++)
    g.DrawLine(p, 0, 0, rnd.Next(e.PageBounds.Width),
        rnd.Next(e.PageBounds.Height));
break;
case 10:
```

## 打印输出时考虑页边距并移动偏移量：

```csharp
g.PageUnit = GraphicsUnit.Display;
g.SetClip(e.MarginBounds);
g.TranslateTransform(e.MarginBounds.Left, e.MarginBounds.Top);
for (int i = 0; i < 500; i++)
    g.DrawLine(p, 0, 0, rnd.Next(e.PageBounds.Width),
        rnd.Next(e.PageBounds.Height));
break;
}
```

## 显示页码：

```csharp
g.DrawString("Seite: " + printpage, new Font("Arial", 10, FontStyle.Bold,
    GraphicsUnit.Millimeter), Brushes.Red, 10, 10);
```

## 准备下一页：

```csharp
page++;
```

## 考虑打印范围：

```csharp
switch (e.PageSettings.PrinterSettings.PrintRange)
{
    case PrintRange.SomePages:
        e.HasMorePages = (printpage < e.PageSettings.PrinterSettings.ToPage);
        break;
    case PrintRange.AllPages:
        e.HasMorePages = (page < 12);
        break;
}
}
```

## 更改当前打印机：

```csharp
private void comboBox1_SelectedIndexChanged(object sender, EventArgs e)
{
    printDocument1.PrinterSettings.PrinterName = comboBox1.Text;
    aktualisieren();
}
```

## 更改页面方向：

```csharp
private void comboBox3_SelectedIndexChanged(object sender, EventArgs e)
{
    printDocument1.DefaultPageSettings.Landscape = (comboBox3.SelectedIndex == 0);
    aktualisieren();
}
```

## 更改纸张大小：

```csharp
private void comboBox2_SelectedIndexChanged(object sender, EventArgs e)
{
    printDocument1.DefaultPageSettings.PaperSize =
        printDocument1.PrinterSettings.PaperSizes[comboBox2.SelectedIndex];
}
```

## 更改打印分辨率：

```csharp
private void comboBox4_SelectedIndexChanged(object sender, EventArgs e)
{
    printDocument1.DefaultPageSettings.PrinterResolution =
        printDocument1.PrinterSettings.PrinterResolutions[comboBox4.SelectedIndex];
}
```

## 显示打印预览（全屏）：

```csharp
private void Button1_Click(object sender, EventArgs e)
{
    printPreviewDialog1.WindowState = FormWindowState.Maximized;
    printPreviewDialog1.ShowDialog();
}
```

## 显示自定义打印预览：

```csharp
private void Button4_Click(object sender, EventArgs e)
{
    Form2 f2 = new Form2();
}
```

