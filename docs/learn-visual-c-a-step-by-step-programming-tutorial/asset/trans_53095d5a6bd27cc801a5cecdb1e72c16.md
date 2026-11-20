

![](img/da3db8c23c9184c7b36b2733f0aad18a_1106_0.png)

单击一个按钮，将出现一个消息框，告诉您单击了什么。以下是生成的消息：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1106_1.png)

停止应用程序并调整窗体大小。观察新按钮如何适应新的大小。这是在运行时添加控件的另一个优秀特性——它能适应您可能对窗体大小所做的任何更改。

## 使用 Visual C# 进行打印

任何严肃的 Visual C# 应用程序都会使用 **打印机** 来为用户提供可能需要的任何结果（文本或图形）的副本。打印是 Visual C# 中较为繁琐的编程任务之一。但幸运的是，它很简单，并且有几个对话框控件可以帮助完成这些任务。我们将在此介绍许多新主题。所有步骤都将回顾。打印中使用的对象位于 **Drawing.Printing** 命名空间中。对于任何带有打印功能的应用程序，请在代码窗口顶部添加此 using 声明：**using System.Drawing.Printing;**

要在 Visual C# 中执行打印，我们使用 **PrintDocument** 对象。该对象控制打印过程，并具有四个重要属性：

| 属性 | 说明 |
|---|---|
| DefaultPageSettings | 指示文档的默认页面设置。 |
| DocumentName | 指示打印文档时显示的名称。 |
| PrintController | 指示指导打印过程的打印控制器。 |
| PrinterSettings | 指示打印文档的打印机。 |

使用 **PrintDocument** 对象打印文档（可能包含文本和图形）的步骤如下：

- 声明 **PrintDocument** 对象 > 创建 **PrintDocument** 对象 > 设置所需的任何属性。
- 使用 **PrintDocument** 对象的 **Print** 方法打印文档。

前三个步骤很简单。要声明并创建名为 **myDocument** 的 **PrintDocument** 对象，请使用：**PrintDocument myDocument;**

```
myDocument = new PrintDocument();
```

所需的任何属性通常来自我们稍后将要检查的打印对话框。

最后一步提出了一个问题：**PrintDocument** 对象如何使用 **Print** 方法进行打印？打印是在与 **PrintDocument.PrintPage** 事件关联的常规 Visual C# 方法中完成的。这是您必须创建和编写的方法。该方法告诉 **PrintDocument** 对象文档的每一页包含什么内容。编写该方法后，您需要在代码中添加事件处理程序（我们刚刚学习了如何操作），以便 **PrintDocument** 对象在准备打印页面时知道去哪里。现在听起来可能令人困惑，但一旦您进行过一些打印操作，它就非常简单了。

用于打印页面的常规 Visual C# 方法（在此情况下为 **PrintPage**）必须采用以下形式：

```
private void PrintPage(object sender, PrintPageEventArgs e) {
.
.
}
```

在此方法中，您将‘构建’ **PrintDocument** 对象要打印的每一页。您会发现此方法中的代码很熟悉。

在 **PrintPage** 方法中，参数 `e`（类型为 **PrintPageEventArgs**）具有许多关于打印过程的信息属性。最重要的属性是 **图形对象**：`e.Graphics`

很熟悉！**PrintDocument** 为我们提供了一个图形对象，用于‘绘制’我们要打印的每一页。这是我们在第 8 章和第 9 章中用于绘制线条、曲线、矩形、椭圆、文本和图像的同一个图形对象。而且，我们在那里学到的所有方法都适用于此！接下来，我们将详细探讨如何执行此操作。但是，首先，让我们回顾如何建立和使用 **PrintDocument** 对象。

下图总结了打印过程：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1110_0.png)

**PrintDocument** 对象提供一个 **图形对象** 来‘绘制’每一页。每一页都在 **PrintPage** 事件处理程序中创建（由 **PrintDocument** 的 **Print** 方法调用）。

以下是一个带注释的代码段，用于建立 **PrintDocument** 对象（`myDocument`）并将其连接到名为 **PrintPage** 的方法，该方法通过图形对象提供要打印的页面：`// Declare the document`

```csharp
PrintDocument myDocument;
.
.
// Create the document and name it
myDocument = new PrintDocument();
myDocument.DocumentName = "My Document";
.
.
// You could set other properties here
.
.
// Add code handler
myDocument.PrintPage += new PrintPageEventHandler(this.PrintPage); // Print document
myDocument.Print();
// Dispose of document when done printing
myDocument.Dispose();
```

此代码假设方法 **PrintPage** 可用。让我们看看如何构建这样的方法。

## 打印文档的页面

**PrintDocument** 对象（在其 **PrintPage** 事件中）提供一个图形对象（e.**Graphics**）用于‘绘制’我们的页面。而且，我们正是使用熟悉的图形方法来执行此操作。对于打印文档中的每一页，我们绘制所需的文本信息（**DrawString** 方法）、任何线条（**DrawLine** 方法）、矩形（**DrawRectangle** 方法）或图像（**DrawImage** 方法）。

一旦页面完全绘制到图形对象上，我们就‘告诉’ **PrintDocument** 对象打印它。我们对要打印的每一页重复此过程。这确实需要您做一些工作。您必须知道文档有多少页以及每一页包含什么内容。我通常定义一个页码变量来帮助跟踪当前正在绘制的页面。

页面完成后，存在两种可能性：还有页面要打印，或者没有更多页面要打印。e.**HasMorePages** 属性（布尔值）用于指定存在哪种可能性。如果页面完成且仍有更多页面要打印，请使用：e.**HasMorePages** = **true**；

在这种情况下，**PrintDocument** 对象将返回到 **PrintPage** 事件以处理下一页。如果页面完成且打印已完成（没有更多页面），请使用：e.**HasMorePages** = **false**；

这告诉 **PrintDocument** 对象其工作已完成。此时，您应该释放 **PrintDocument** 对象。

让我们来看看单个页面的图形对象。打印页面的边界由 e.**MarginBounds** 属性定义（这些由 **PrinterSettings** 属性建立）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1113_0.png)

这成为我们在页面上定位项目的调色板。所有值均以英寸的 1/100 为单位。水平位置由 x 控制（从 0 向右增加），垂直位置由 y 控制（从 0 向下增加）。

每一页的过程是决定“放什么在哪里”，然后使用适当的图形方法定位所需信息。我们学过的任何图形方法都可以用于将信息放置到图形对象上。在此，我们将讨论限制在打印文本、线条、矩形和图像。

要将文本放置到图形对象（e.Graphics）上，请使用在第 9 章中介绍的 DrawString 方法。要使用字体对象 myFont 和画刷对象 myBrush 将字符串 myString 放置在位置 (x, y)，语法为：e.Graphics.DrawString(myString, myFont, myBrush, x, y); 使用此语句，您可以随意放置任何文本，使用任何字体、任何颜色和任何画刷样式。您只需进行所需的规格设置。打印页面上的每一行文本都需要一个 DrawString 语句。

在第 9 章中，我们还讨论了确定字符串大小的方法。这对于页面上文本的垂直和水平定位都很有帮助。要确定特定字体的高度（以像素为单位），请使用：myFont.GetHeight();

如果需要字符串的宽度和高度，请使用：

```
e.Graphics.MeasureString(myString, myFont);
```

此方法返回一个 SizeF 结构，包含两个属性：Width 和 Height（均以英寸的 1/100 为单位）。这两个属性对于对齐（左、右、中心、垂直）文本字符串很有用。

很多时候，您会在文档中使用线条来划分各个部分。要在图形对象上绘制线条，请使用 DrawLine 方法（来自第 8 章）：e.Graphics.DrawLine(myPen, x1, y1, x2, y2); 此语句将使用笔对象 myPen 从 (x1, y1) 绘制一条线到 (x2, y2)。

要绘制矩形（用于表格或图形区域），请使用 DrawRectangle 方法（来自第 8 章）：e.Graphics.DrawRectangle(myPen, x1, y1, x2, y2); 此语句将使用笔对象 myPen 绘制一个矩形，其左上角位于 (x1, y1)，右下角位于 (x2, y2)。

最后，DrawImage 方法（来自第 9 章）用于在页面上定位图像（myImage）对象。语法为：e.Graphics.DrawImage(myImage, x, y, width, height); myImage 的左上角将位于 (x, y)，并具有指定的宽度和高度。任何图像都将缩放以适应指定区域。

如果要使用 DrawImage 来打印托管图形对象的面板控件的内容，则必须确保图形是持久的，如第 9 章中所述。我们回顾这些步骤。对于名为 pnlExample 的面板，将 BackgroundImage 建立为空位图：pnlExample.BackgroundImage = new Bitmap(pnlExample.ClientSize.Width, pnlExample.ClientSize.Height, Imaging.PixelFormat.Format24bppRgb); 然后，建立

