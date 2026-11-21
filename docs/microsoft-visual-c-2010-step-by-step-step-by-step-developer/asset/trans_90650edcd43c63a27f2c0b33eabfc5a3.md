

## 7. 检查 generateGraphData 方法的代码：

```csharp
private void generateGraph(byte[] data)
{
    int a = pixelWidth / 2;
    int b = a * a;
    int c = pixelHeight / 2;

    for (int x = 0; x < a; x++)
    {
        int s = x * x;
        double p = Math.Sqrt(b - s);
        for (double i = -p; i < p; i += 3)
        {
            double r = Math.Sqrt(s + i * i) / a;
            double q = (r - 1) * Math.Sin(24 * r);
            double y = i / 3 + (q * c);
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

该方法执行一系列计算来绘制相当复杂图表的点。（实际计算不重要——它只是生成一个看起来吸引人的图表。）在计算每个点时，它会调用 plotXY 方法来设置数据数组中与这些点对应的相应字节。图表的点围绕 X 轴反射，因此每次计算都会调用两次 plotXY 方法：一次用于 X 坐标的正值，一次用于负值。

## 8. 检查 plotXY 方法：

```csharp
private void plotXY(byte[] data, int x, int y)
{
    data[x + y * pixelWidth] = 0xFF;
}
```

这是一个简单的方法，用于设置数据数组中与作为参数传入的 X 和 Y 坐标对应的相应字节。值 0xFF 表示在呈现图表时，相应的像素应设置为白色。任何未设置的像素都显示为黑色。

## 9. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。

## 10. 当“图表演示”窗口出现时，单击“绘制图表”，然后等待。

请耐心等待。应用程序需要几秒钟来生成和显示图表。下图显示了图表。请注意下图中 Duration (ms) 标签中的值。在此示例中，应用程序花费了 4478 毫秒 (ms) 来绘制图表。

> 注意 该应用程序在具有 2 GB 内存和运行于 2.40 GHz 的 Intel® Core 2 Duo 桌面处理器 E6600 的计算机上运行。如果您使用不同的处理器或不同数量的内存，您的时间可能会有所不同。此外，您可能会注意到，最初显示图表似乎比报告的时间要长。这是因为初始化实际显示图表所需的数据结构所花费的时间（作为 graphBitmap 控件的 WritePixels 方法的一部分），而不是计算图表数据所花费的时间。后续运行没有这种开销。

![](img/d9ef2aad03011fc9c19e1bfdac39751d_643_0.png)

- 11. 再次单击“绘制图表”，并记录所花费的时间。重复此操作多次以获取平均值。

- 12. 在桌面上，右键单击任务栏的空白区域，然后在弹出菜单中单击“启动任务管理器”。

> 注意 在 Windows Vista 下，弹出菜单中的命令称为“任务管理器”。

- 13. 在 Windows 任务管理器中，单击“性能”选项卡。

- 14. 返回“图表演示”窗口，然后单击“绘制图表”。

- 15. 在 Windows 任务管理器中，记录生成图表时的 CPU 使用率最大值。您的结果可能会有所不同，但在双核处理器上，CPU 利用率可能会在 50–55% 左右，如下图所示。在四核机器上，CPU 利用率可能会低于 30%。

![](img/d9ef2aad03011fc9c19e1bfdac39751d_644_0.png)

- 16. 返回“图表演示”窗口，再次单击“绘制图表”。记录 Windows 任务管理器中的 CPU 使用率值。重复此操作多次以获取平均值。

- 17. 关闭“图表演示”窗口，并最小化 Windows 任务管理器。

您现在已拥有应用程序执行计算所需时间的基准。但是，从 Windows 任务管理器显示的 CPU 使用率可以清楚地看出，该应用程序没有充分利用可用的处理资源。在双核机器上，它仅使用了一半多一点的 CPU 算力，而在四核机器上，它仅使用了大约四分之一的 CPU。这种现象的发生是因为该应用程序是单线程的，在 Windows 应用程序中，单个线程只能占用多核处理器上的一个核心。为了将负载分散到所有可用核心上，您需要将应用程序划分为任务，并安排每个任务在不同核心上运行的单独线程中执行。

## 修改 GraphDemo 应用程序以使用并行线程

- 1. 返回 Visual Studio 2010，如果 GraphWindow.xaml.cs 文件尚未打开，请在“代码和文本编辑器”窗口中显示它。

- 2. 检查 generateGraphData 方法。

仔细想想，此方法的目的是填充数据数组中的项。它使用基于 x 循环控制变量的外部 for 循环遍历数组，此处以粗体突出显示：

```csharp
private void generateGraphData(byte[] data)
{
    int a = pixelWidth / 2;
    int b = a * a;
    int c = pixelHeight / 2;

    for (int x = 0; x < a; x++)
    {
        int s = x * x;
        double p = Math.Sqrt(b - s);
        for (double i = -p; i < p; i += 3)
        {
            double r = Math.Sqrt(s + i * i) / a;
            double q = (r - 1) * Math.Sin(24 * r);
            double y = i / 3 + (q * c);
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

此循环一次迭代执行的计算与其他迭代执行的计算无关。因此，将此循环执行的工作进行分区并在单独的处理器上运行不同的迭代是合理的。

- 3. 修改 generateGraphData 方法的定义，以接受两个名为 partitionStart 和 partitionEnd 的其他 int 参数，如下面粗体所示：

```csharp
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd)
{
    ...
}
```

- 4. 在 generateGraphData 方法中，将外部 for 循环更改为在 partitionStart 和 partitionEnd 的值之间迭代，如下面粗体所示：

```csharp
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd)
{
    ...
    for (int x = partitionStart; x < partitionEnd; x++)
    {
        ...
    }
}
```

- 5. 在“代码和文本编辑器”窗口中，将以下 using 语句添加到 GraphWindow.xaml.cs 文件顶部的列表中：

```csharp
using System.Threading.Tasks;
```

- 6. 在 plotButton_Click 方法中，注释掉调用 generateGraphData 方法的语句，并添加下面粗体所示的语句，该语句使用默认 TaskFactory 对象创建 Task 对象并启动它：

```csharp
...
Stopwatch watch = Stopwatch.StartNew();
// generateGraphData(data);
Task first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 4));
...
```

该任务运行 lambda 表达式指定的代码。partitionStart 和 partitionEnd 参数的值指示 Task 对象计算图表前半部分的数据。（完整图表的数据由 0 到 pixelWidth / 2 之间的值绘制的点组成）

- 7. 添加另一条语句，在另一个线程上创建并运行第二个 Task 对象，如下面粗体所示：

```csharp
...
Task first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 4));
Task second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4,
pixelWidth / 2));
...
```

此 Task 对象调用 generateGraph 方法并计算 pixelWidth / 4 到 pixelWidth / 2 之间的值的数据。

- 8. 添加以下语句，在继续之前等待两个 Task 对象完成工作：

```csharp
Task.WaitAll(first, second);
```

- 9. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。

- 10. 显示 Windows 任务管理器，如果当前未显示“性能”选项卡，请单击它。

- 11. 返回“图表演示”窗口，单击“绘制图表”。在 Windows 任务管理器中，记录生成图表时的 CPU 使用率最大值。当图表出现在“图表演示”窗口中时，记录生成图表所花费的时间。重复此操作多次以获取平均值。

- 12. 关闭“图表演示”窗口，并最小化 Windows 任务管理器。

这次您应该会发现应用程序运行速度比以前快得多。在我的计算机上，时间下降到了 2682 毫秒——时间减少了约 40%。此外，您应该会发现应用程序使用了更多核心的

