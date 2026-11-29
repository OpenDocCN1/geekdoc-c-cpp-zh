

## 编辑菜单

归功于 RichTextBox 的 Cut、Copy、Paste 方法，剪贴板访问轻而易举。

- 编辑|剪切:

```
private void ausschneidenToolStripMenuItem_Click(object sender, EventArgs e)
{
    richTextBox1.Cut();
}
```

- 编辑|复制:

```
private void kopierenToolStripMenuItem_Click(object sender, EventArgs e)
{
    richTextBox1.Copy();
}
```

- 编辑|粘贴:

```
private void einfügenToolStripMenuItem_Click(object sender, EventArgs e)
{
    richTextBox1.Paste();
}
```

- 编辑|删除:

```
private void löschenToolStripMenuItem_Click(object sender, EventArgs e)
{
    richTextBox1.Clear();
}
```

- 编辑|全选:

```
private void allesAuswählenToolStripMenuItem_Click(object sender, EventArgs e)
{
    richTextBox1.SelectAll();
}
```

## 字体菜单

文本对齐可使用 RichTextBox 的 SelectionAlignment 属性：

- 字体|左对齐:

```
private void linksToolStripMenuItem_Click(object sender, EventArgs e)
{
    richTextBox1.SelectionAlignment = HorizontalAlignment.Left;
}
```

- 字体/右对齐:

```
private void rechtsToolStripMenuItem_Click(object sender, EventArgs e)
{
    richTextBox1.SelectionAlignment = HorizontalAlignment.Right;
}
```

- 字体/居中:

```
private void zentriertToolStripMenuItem_Click(object sender, EventArgs e)
{
    richTextBox1.SelectionAlignment = HorizontalAlignment.Center;
}
```

- 字体|字体: 归功于 FontDialog 的复杂性，字体设置也并非不可逾越的障碍:

```
private void fontToolStripMenuItem_Click(object sender, EventArgs e)
{
    DialogResult bClick = fontDialog1.ShowDialog();
    if (bClick.Equals(DialogResult.OK)) richTextBox1.SelectionFont = fontDialog1.Font;
}
```

## 编程弹出菜单

编辑菜单的一些功能也应通过弹出菜单可执行：

- 编辑/剪切:

```
private void ausschneidenToolStripMenuItem_Click(object sender, EventArgs e)
{
    richTextBox1.Cut();
}
```

- 编辑/复制:

```
private void kopierenToolStripMenuItem_Click(object sender, EventArgs e)
{
    richTextBox1.Copy();
}
```

- 编辑/粘贴:

```
private void einfügenToolStripMenuItem_Click(object sender, EventArgs e)
{
    richTextBox1.Paste();
}
```

## 程序测试

如果说要在这里教导您如何使用典型的 Windows MDI 应用程序，那大概是多此一举了。请随意尝试所有功能，也可以对源代码进行一些修改：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1439_0.png)

## 打印文档

遗憾的是，RichTextBox 没有提供任何直接打印内容的方法。因此，仍需手动操作。

## 子窗口界面的补充

向 MDIChild 窗体的“文件”菜单添加“打印预览”、“打印”条目及一个分隔符，并将它们的 MergeAction 属性设置为 Insert，MergeIndex 分别设置为 7、8 和 9。

此外，还需要一个 PrintDocument 组件、一个 PrintDialog 组件和一个 PrintPreviewDialog 组件。通过它们的 Document 属性将 printDialog1 和 printPreviewDialog1 与 printDocument1 关联。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1440_0.png)

注意：将 printDialog1 的 AllowSomePages 属性设置为 True，这样在打印多页文档时就不必全部打印，而可以指定某个页码范围（从第 ... 页到第 ... 页）。

## 子窗体源代码的补充

一个全局变量存储当前页码：

```
private int plnr;
```

文件/打印预览:

```
private void druckvorschauToolStripMenuItem_Click(object sender, EventArgs e)
{
    printPreviewDialog1.ShowDialog();
}
```

文件/打印:

```
private void druckenToolStripMenuItem_Click(object sender, EventArgs e)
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
```

在打印开始时，将评估 `PrintDocument` 组件的 `BeginPrint` 事件。在这里决定是打印所有页面还是仅打印某个页面范围：

```
private void printDocument1_BeginPrint(object sender,
    System.Drawing.Printing.PrintEventArgs e)
{
    if (printDocument1.PrinterSettings.PrintRange ==
        System.Drawing.Printing.PrintRange.SomePages)
        pNr = printDocument1.PrinterSettings.FromPage;
    else pNr = 1;
}
```

实际打印基本上在 `PrintPage` 事件处理程序中进行：

```
private void printDocument1_PrintPage(object sender,
    System.Drawing.Printing.PrintPageEventArgs e)
{
    Graphics g = e.Graphics;
    Rectangle printRec = e.MarginBounds;
    Font fnt = richTextBox1.Font;
}
```

计算每页的行数：

```
SizeF sf = g.MeasureString("W", fnt);
int iMax = Convert.ToInt32(printRec.Height / sf.Height);
```

调用自定义的 `printPage()` 方法（见下文）以打印所有页面：

```
e.HasMorePages = printPage(g, printRec, richTextBox1.Lines, fnt, iMax, pNr);
if (e.HasMorePages)
{
    pNr++;
}
```

将打印指定范围内的页面（根据 `PrinterDialog` 中的设置）：

```
if (e.PageSettings.PrinterSettings.PrintRange ==
    System.Drawing.Printing.PrintRange.SomePages)
    if (pNr > e.PageSettings.PrinterSettings.ToPage) e.HasMorePages = false;
}
```

以下这款“自制”的 `printPage()` 方法用于打印单页。传递参数包括一个 `Graphics` 对象 (g)、作为 `Rectangle` 结构的打印区域 (`printRec`)、包含要打印文本的字符串数组 (`txtLines`)、字体 (`fnt`)、每页最大允许行数 (`Max`) 以及当前页码 (`pNr`)。

```
private bool printPage(Graphics g, Rectangle printRec, string[] txtlines,
    Font fnt, int lMax, int pNr)
{
    // Druckposition auf linke obere Ecke setzen:
    float x = printRec.X;
    float y = printRec.Y;
    // Zeilenhöhe ermitteln:
    float lineH = g.MeasureString("X", fnt).Height;
    // Seitennummer drucken:
    g.DrawString("Seite " + pNr.ToString(), fnt, Brushes.Black, x + printRec.Width - 100, y);
    y += 2 * lineH;
    // Das Layoutformat festlegen (die NoWrap-Option deaktiviert den Textumbruch während des Formatierens):
    StringFormat sf = new StringFormat(StringFormatFlags.NoWrap);
    // Alle Zeilen durchlaufen:
    for (int i = lMax + (pNr - 1); i < lMax + pNr; i++)
    {
        RectangleF rectf = new RectangleF(x, y, printRec.Width, lineH);
        if (i < txtlines.Length)
        {
            // Die Zeile drucken:
            g.DrawString(richTextBox1.Lines[i], fnt, Brushes.Black, rectf, sf);
            y += lineH;
        }
    }
    // Der Rückgabewert der Funktion ist false, sobald die letzte Zeile der Seite gedruckt ist:
    if (i > txtlines.Length - 1) return false;
    else return true;
}
```

## 测试

加载一个文档，首先在打印预览中确认一切是否按计划运行：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1443_0.png)

不必在意纸张消耗，测试多页文档的打印，并尝试输入页码范围：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1443_1.png)

注意：如果在页面范围中只能启用“全部”选项，说明您忘记将 PrintDialog 组件的 AllowSomePages 属性设置为 True！

## 关于 RichTextBox 的说明

RichTextBox 不仅可以处理 *.rtf 文件，还可以处理普通的 *.txt 文本文件。

```
richTextBox1.LoadFile(pfad, RichTextBoxStreamType.PlainText);
```

关于 RichTextBox 的众多其他功能（如搜索功能、彩色文本等），请参阅在线帮助。

由于本示例中未使用 RichTextBox 的特殊格式功能，您可以在不修改代码的情况下，用一个简单的文本框（MultiLine = True）替换该组件。

## R495 带随机访问文件的记账系统

对于快速直接访问，顺序文件并不合适，因为此类文件通常需要从头到尾逐条记录遍历，才能到达某个特定记录。随机访问文件虽然比顺序文件占用大得多的存储空间（如今这已不再是什么大问题），但它们允许显著更快的访问，尤其在处理海量记录集的应用（例如银行或航空公司的记账系统）中至关重要。

.NET Framework 原生仅支持顺序文件访问，因此我们必须在应用程序中自行实现直接访问（随机访问）功能。为此存在多种技术，最简单的一种是将数据存储为长度完全相等的记录（Records）。基于记录长度和记录编号，可以预先计算出记录的确切位置，从而立即将文件指针移动到该位置。

## 类概览

应用程序总共包含四个类：

- CRandomKunde 表示一个单独的记录

- CNewRandomFile 用于创建所需大小的新空随机访问文件

