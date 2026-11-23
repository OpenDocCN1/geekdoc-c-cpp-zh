

```
nLines = 0;
TextLineInformation newlineInfo;
while ((newline = sr.ReadLine()) != null)
{
    nextLineInfo = new TextLineInformation();
    nextLineInfo.Text = newline;
    documentLines.Add(nextLineInfo);
    ++nLines;
}
sr.Close();
documentHasData = (nLines>0) ? true : false;
CalculateLineWidths();
CalculateLineHeights();
Text = standardTitle + " - " + FileName;
Invalidate();
}
```

code download CapsEditor.sh

此函数的大部分只是标准文件读取（参见第 29 章，“操作文件和注册表”）。请注意，在读取文件时，你会逐行将行添加到 documentLines ArrayList 中，因此该数组最终将按顺序包含每行的信息。读取文件后，你会设置 documentHasData 标志，该标志指示是否有实际内容可显示。你的下一项任务是确定所有内容的显示位置，然后确定显示这些内容所需的客户区大小。你将检查设置窗体 Text 属性（以包含标题栏文本）并调用 Invalidate() 所需的代码。Invalidate() 是由 Microsoft 提供的重载方法，因此下一节将先讨论其用法，然后再检查 CalculateLineWidths() 和 CalculateDocumentSize() 方法的代码。

## Invalidate() 方法

Invalidate() 是 System.Windows.Forms.Form 的成员。它将客户端窗口的一个区域标记为无效（因此需要重绘），并确保引发 Paint 事件。Invalidate() 有几个重载：你可以传递一个矩形，精确指定窗口中需要重绘的区域（以页坐标）。如果不传递任何参数，它只会将整个客户区标记为无效。

如果你知道有东西需要绘制，为什么不直接调用 OnPaint() 或其他方法来执行绘制呢？答案是，一般来说，直接调用绘制例程被视为不良编程实践——如果你的代码决定需要进行绘制，你应该调用 Invalidate()。原因如下：

- 绘制几乎总是基于 GDI+ 的应用程序将执行的最耗处理器的任务，因此在其他工作中间进行绘制会阻塞其他工作。在示例中，如果你直接从 Load() 方法调用一个方法来执行绘制，那么 LoadFile() 方法将不会返回，直到该绘制任务完成。在此期间，你的应用程序无法响应任何其他事件。但是，通过调用 Invalidate()，你只是让 Windows 在将来某个时间点重绘窗体，当它轮到这么做时。Windows 会检查排队等待处理的事件。其内部工作原理是，存在一组称为消息队列中的消息。Windows 会定期检查队列，如果队列中有事件，则它会选取一个并调用相应的事件处理程序。虽然 Paint 事件可能是队列中唯一的事件（因此无论如何都会立即调用 OnPaint()），但在更复杂的应用程序中，可能有其他事件应该优先于你的 Paint 事件。特别是，当用户决定退出应用程序时，这将由称为 WM_QUIT 的消息标记。

- 如果你有一个更复杂的多线程应用程序，那么你可能希望只有一个线程来处理所有绘制。使用 Invalidate() 将所有绘制路由通过消息队列，是确保无论是哪个线程请求了绘制操作，都由同一线程执行所有绘制的好方法。（负责消息队列的任何线程都将是调用 `Application.Run()` 的线程。）

- 还有一个与性能相关的原因。假设几个不同的屏幕部分绘制请求在大约同一时间到达。也许你的代码刚刚修改了文档，并希望确保显示更新后的文档，而与此同时，用户刚刚将遮挡了客户区一部分的另一个窗口移开。通过调用 `Invalidate()`，你给了 Windows 一个注意到这种情况的机会。然后，Windows 可以在适当的情况下合并 Paint 事件，合并无效区域，这样绘制只需执行一次。

- 执行绘制的代码可能是你应用程序中最复杂的部分之一，尤其是当你拥有非常复杂的用户界面时。几年后不得不维护你代码的人会感谢你，因为你将所有绘制代码都保持在一个地方，并尽可能地简单——如果你不从程序的其他部分有太多进入路径，这更容易实现。

总而言之，将所有绘制都保留在 `OnPaint()` 例程或从该方法调用的其他方法中是良好的做法。但是，你需要权衡利弊；如果你只想替换屏幕上的一个字符，并且非常清楚这不会影响你绘制的其他任何内容，那么你可能会决定不值得承受经过 `Invalidate()` 的开销，而直接编写一个单独的绘制例程。

> 在非常复杂的应用程序中，你甚至可能编写一个完整的类来负责屏幕绘制。几年前，当 MFC 是 GDI 密集型应用程序的标准技术时，MFC 通过一个 `C++` 类 `C<ApplicationName>View` 遵循了此模型，该类负责绘制。但是，即使在这种情况下，这个类也具有一个成员函数 `OnDraw()`，它被设计为大多数绘制请求的入口点。

## 计算项目大小和文档大小

本节回到 CapsEditor 示例，并检查从 `LoadFile()` 调用的 `CalculateLineWidths()` 和 `CalculateDocumentSize()` 方法：

```
private void CalculateLineWidths()
{
    Graphics dc = this.CreateGraphics();
    foreach (TextLineInformation nextline in documentLines)
    {
        nextline.Width = (uint)dc.MeasureString(nextline.Text,
            mainFont).Width;
    }
}
```

此方法只是遍历每个已读取的行，并使用 `Graphics.MeasureString()` 方法来计算并存储字符串所需的水平屏幕空间。你存储该值是因为 `MeasureString()` 计算密集。如果 `CapsEditor` 示例不够简单，无法轻松计算出每个项目的高度和位置，那么此方法几乎肯定也需要以计算所有这些数量的方式来实现。

现在你知道屏幕上每个项目的大小，并且可以计算每个项目的位置，你就可以计算出实际文档大小了。高度是行数乘以每行的高度。宽度需要通过遍历行来找到最长的一行来计算。对于高度和宽度，你还希望为显示的文档周围预留一个小边距，以使应用程序看起来更美观。

以下是计算文档大小的方法：

```
private void CalculateDocumentSize()
{
    if (!documentHasData)
    {
        documentSize = new Size(100, 200);
    }
    else
    {
        documentSize.Height = (int)(nLines*lineHeight) + 2*(int)margin;
        uint maxLineLength = 0;
        foreach (TextLineInformation nextWord in documentLines)
        {
            uint templineLength = nextWord.width;
            if (templineLength > maxLineLength)
            {
                maxLineLength = templineLength;
            }
        }
        maxLineLength += 2*margin;
        documentSize.Width = (int)maxLineLength;
    }
    AutoScrollMinSize = documentSize;
}
```

code download CapsEditor.sln

此方法首先检查是否有任何数据可显示。如果没有，你会稍微作弊一下，使用硬编码的文档大小，其足以显示大红色的 <Empty Document> 警告。如果你想真正正确地做，你会使用 MeasureString() 来检查该警告实际上有多大。

计算出文档大小后，你通过设置 Form.AutoScrollMinSize 属性来告诉 Form 实例大小是什么。当你这样做时，幕后会发生一件有趣的事情。在设置此属性的过程中，客户区会被标记为无效并引发 Paint 事件，原因非常合理：更改文档大小意味着需要添加或修改滚动条，并且整个客户区几乎肯定会被重绘。为什么这很有趣？如果你回头看 LoadFile() 的代码，你会意识到该方法中对 Invalidate() 的调用实际上是多余的。设置文档大小根本不需要无效化。显式调用 Invalidate() 只是留在那里，以提醒你如果更改文档大小，应该这样做。事实上，在这种情况下，再次调用 Invalidate() 只会不必要地请求重复的 Paint 事件。然而，这反过来说明了调用 Invalidate() 如何给 Windows 提供优化性能的机会。实际上，第二个 Paint 事件不会被引发：Windows 会看到队列中已经有一个 Paint 事件，并会比较请求的无效区域，以查看是否需要合并它们。在这种情况下，两个 Paint 事件都将指定整个客户区，因此无需执行任何操作，Windows 会悄悄丢弃第二个 Paint 请求。当然，经历这个过程会占用一点处理器时间，但与实际进行绘制所需的时间相比，这段时间可以忽略不计。

## OnPaint()

现在你已经了解了 CapsEditor 如何加载文件，是时候看看绘制是如何完成的了：

```
protected override void OnPaint(PaintEventArgs e)
{
    base.OnPaint(e);
    Graphics dc = e.Graphics;
```

