

打印或打印预览与在屏幕上显示之间存在一些重要差异。打印机无法滚动；相反，它们会输出页面。因此，你需要确保找到一种合理的方式将文档分页，并按需绘制每个页面。其中，这意味着计算文档的多少内容可以适应单个页面，因此你需要多少页面，以及文档的每个部分需要写入哪个页面。

尽管存在这些复杂性，打印过程却非常简单。从编程角度来看，你需要经历的步骤大致如下：

- 打印 — 你实例化一个PrintDocument对象并调用其Print()方法。该方法触发PrintPage事件以打印第一页。PrintPage接受一个PrintPageEventArgs参数，该参数提供有关纸张大小和设置的信息，以及用于绘制命令的Graphics对象。因此，你应该为该事件编写了一个事件处理程序，并实现了该处理程序以打印页面。此事件处理程序还应将PrintPageEventArgs的名为HasMorePages的布尔属性设置为true或false，以指示是否还有更多页面需要打印。PrintDocument.Print()方法将反复引发PrintPage事件，直到它看到HasMorePages已被设置为false。

- 打印预览 — 在这种情况下，你同时实例化一个PrintDocument对象和一个PrintPreviewDialog对象。你将PrintDocument附加到PrintPreviewDialog（使用属性PrintPreviewDialog.Document），然后调用对话框的ShowDialog()方法。该方法以模态方式显示对话框，该对话框是一个标准的Windows打印预览窗体，并显示文档的页面。在内部，页面通过反复引发PrintPage事件直到HasMorePages属性为false来再次显示。无需编写任何代码来处理打印预览窗体的可视用户界面——毕竟，打印每一页，因为绘制代码在两种情况下应该是相同的。（毕竟，无论什么被打印预览，都应该与打印版本看起来相同！）

## 实现打印和打印预览

既然已大致概述了此过程，在本节中你将看到这在代码层面上是如何工作的。你可以从www.wrox.com下载名为PrintingCapsEdit的项目代码，它由CapsEditor项目及以下代码片段中显示的更改组成。

你首先使用Visual Studio 2010设计视图向“文件”菜单添加两个新项：打印和打印预览。你还使用属性窗口将这些项命名为menuFilePrint和menuFilePrintPreview，并在应用程序启动时将它们设置为禁用（在打开文档之前无法打印任何内容）。你通过将以下代码添加到主窗体的LoadFile()方法来安排启用这些菜单项，该方法负责将文件加载到CapsEditor应用程序中：

```
private void loadFile(string FileName)
{
    StreamReader sr = new StreamReader(FileName);
    string nextLine;
    documentLines.Clear();
    int lineNo = 0;
    TextLineInfo nextLineInfo;
    while ((nextLine = sr.ReadLine()) != null)
    {
        nextLineInfo = new TextLineInfo();
        nextLineInfo.Text = nextLine;
        documentLines.Add(nextLineInfo);
        ++nLines;
    }
    sr.Close();
}
```

```
if (nLines > 0)
{
    documentHasData = true;
    menuFilePrint.Enabled = true;
    menuFilePrintPreview.Enabled = true;
}
else
{
    documentHasData = false;
    menuFilePrint.Enabled = false;
    menuFilePrintPreview.Enabled = false;
}
CalculateLineWidths();
CalculateDocumentSize();
Text = standardTitle + " - " + FileName;
Invalidate();
```

以上代码是添加到此方法的新代码。接下来，你向Form1类添加一个成员字段：

```
public partial class Form1 : Form
{
    private int pagesPrinted = 0;
}
```

此字段将用于指示当前正在打印哪一页。你将其设为成员字段，因为你需要在PrintPage事件处理程序的调用之间记住此信息。

接下来，你将找到处理打印或打印预览菜单选项选择的事件处理程序：

```
private void menuFilePrintPreview_Click(object sender, System.EventArgs e)
{
    this.pagesPrinted = 0;
    PrintPreviewDialog ppd = new PrintPreviewDialog();
    PrintDocument pd = new PrintDocument();
    pd.PrintPage += this.pd_PrintPage;
    ppd.Document = pd;
    pd.ShowDialog();
}
```

```
private void menuFilePrint_Click(object sender, System.EventArgs e)
{
    this.pagesPrinted = 0;
    PrintDocument pd = new PrintDocument();
    pd.PrintPage += new PrintPageEventHandler(this.pd_PrintPage);
    pd.Print();
}
```

你已经了解了打印涉及的步骤，可以看到这些事件处理程序只是在实现该过程。在两种情况下，你都实例化一个PrintDocument对象并将事件处理程序附加到其PrintPage事件。在打印的情况下，你调用PrintDocument.Print()，而对于打印预览，你将PrintDocument对象附加到PrintPreviewDialog并调用预览对话框的ShowDialog方法。PrintPage事件的实际工作在事件处理程序中完成。此处理程序如下所示：

```
private void pd_PrintPage(object sender, PrintPageEventArgs e)
{
    float yPos = 0;
    float leftMargin = e.MarginBounds.Left;
    float topMargin = e.MarginBounds.Top;
    string line = null;

    // Calculate the number of lines per page.
    linesPerPage = (int)(e.MarginBounds.Height / mainFont.GetHeight(e.Graphics));
    int lineNo = pagesPrinted * linesPerPage;
    // Print each line of the file.
    while (count < linesPerPage && lineNo < this.nLines)
    {
        line = this.documentLines[lineNo].Text;
        yPos = topMargin + (count * mainFont.GetHeight(e.Graphics));
        e.Graphics.DrawString(line, mainFont, Brushes.Blue, leftMargin, yPos, new StringFormat());
        count++;
        lineNo++;
    }
    // If more lines exist, print another page.
    if (this.nLines > lineNo)
        e.HasMorePages = true;
    else
        e.HasMorePages = false;
    pagesPrinted++;
}
```

代码下载 Printing.sln

在声明几个局部变量后，你首先要做的是计算一页可以显示多少行文本，这将是页面高度除以行高并向下取整。页面高度可以从PrintPageEventArgs.MarginBounds属性获取。这是一个已初始化为提供页面边界的RectangleF结构。行高从mainFont字段获取，该字段是用于显示文本的字体。在这里没有理由不为打印也使用相同的字体。请注意，对于PrintingCapsEditor示例，每页的行数始终相同，因此你或许可以在首次计算时缓存该值。但是，计算并不太困难，在更复杂的应用程序中，该值可能会改变，因此每次打印页面时重新计算它并不是不良做法。

你还初始化了一个名为lineNo的变量。这给出了文档中将作为本页第一行的行的基于零的索引。此信息很重要，因为原则上，pd_PrintPage()方法可能被调用以打印任何页面，而不仅仅是第一页。lineNo计算为每页行数乘以迄今已打印的页数。

接下来，你运行一个循环，逐行打印。当你发现已打印文档中所有文本行，或已打印适合本页的所有行时，该循环将终止，以先发生的条件为准。最后，你检查文档是否还有更多内容需要打印，并相应地设置PrintPageEventArgs的HasMorePages属性。你还递增pagesPrinted字段，以便下次调用PrintPage事件处理程序时知道打印正确的页面。

关于此事件处理程序需要注意的一点是，你不必担心绘制命令何时发送。你只需使用随PrintPageEventArgs提供的Graphics对象。Microsoft编写的PrintDocument类将在内部负责确保，如果你正在打印，则图形对象已连接到打印机；如果你正在打印预览，则图形对象已连接到屏幕上的打印预览窗体。

