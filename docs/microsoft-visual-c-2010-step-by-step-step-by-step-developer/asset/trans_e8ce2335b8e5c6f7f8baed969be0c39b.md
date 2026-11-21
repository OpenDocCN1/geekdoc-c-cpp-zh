

正在执行。例如，如果你运行上一个练习中的 GraphDemo 应用程序，单击 **绘制图表**，然后尝试通过单击并拖动标题栏来移动 Graph Demo 窗口，你会发现，直到用于生成图表的各种任务完成并且图表显示出来后，窗口才会移动。

在专业应用程序中，你应该确保即使应用程序的某些部分正忙于执行其他任务，用户仍然可以使用你的应用程序。这就是你需要同时使用线程和任务的地方。

在第 23 章中，你了解到 WPF 应用程序中构成图形用户界面的项目都在同一个用户界面（UI）线程上运行。这是为了确保一致性和安全性，并防止两个或多个线程可能损坏 WPF 用于呈现用户界面的内部数据结构。还要记住，你可以使用 WPF Dispatcher 对象为 UI 线程排队请求，这些请求可以更新用户界面。下一个练习重新介绍了 Dispatcher 对象，并展示了如何将其与任务结合使用以实现响应式解决方案，从而确保最佳可用吞吐量。

## 提高 GraphDemo 应用程序的响应能力

- 1. 返回 Visual Studio 2010，如果 GraphWindow.xaml.cs 文件尚未打开，请在“代码和文本编辑器”窗口中显示它。

- 2. 在 plotButton_Click 方法下方添加一个名为 doPlotButtonWork 的新方法。该方法不应接受任何参数，也不应返回结果。在接下来的几个步骤中，你将创建和运行生成图表数据的任务的代码移动到此方法中，并在单独的线程上运行此方法，从而让 UI 线程空闲下来以管理用户输入。

```
private void doPlotButtonWork()
{
}
```

- 3. 将 plotButton_Click 方法中除了创建 graphBitmap 对象的 if 语句之外的所有代码移动到 doPlotButtonWork 方法中。请注意，其中一些语句尝试访问用户界面项目；你将在本练习的后面修改这些语句以使用 Dispatcher 对象。plotButton_Click 和 doPlotButtonWork 方法应如下所示：

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
    if (graphBitmap == null)
    {
        graphBitmap = new WriteableBitmap(pixelWidth, pixelHeight, dpiX, dpiY,
        PixelFormats.Gray8, null);
    }
}
```

```
private void doPlotButtonWork()
{
 int bytesPerPixel = (graphBitmap.Format.BitsPerPixel + 7) / 8;
 int stride = bytesPerPixel * pixelWidth;
 int dataSize = stride * pixelHeight;

 Stopwatch watch = Stopwatch.StartNew();
 Task<byte[]> getDataTask = Task<byte[]>.Factory.StartNew(() =>
 getDataForGraph(dataSize));
 byte[] data = getDataTask.Result;

 duration.Content = string.Format("Duration (ms): {0}", watch.ElapsedMilliseconds);
 graphBitmap.WritePixels(new Int32Rect(0, 0, pixelWidth, pixelHeight), data,
 stride, 0);
 graphImage.Source = graphBitmap;
}
```

- 4. 在 plotButton_Click 方法中，在 if 块之后，创建一个名为 doPlotButtonWorkAction 的 Action 委托，该委托引用 doPlotButtonWork 方法，如下面的粗体所示：

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
 ...
 Action doPlotButtonWorkAction = new Action(doPlotButtonWork);
}
```

- 5. 在 doPlotButtonWorkAction 委托上调用 BeginInvoke 方法。Action 类型的 BeginInvoke 方法在新线程上执行与委托关联的方法（在此例中为 doPlotButtonWork 方法）。

> **注意** Action 类型还提供 Invoke 方法，该方法在当前线程上运行委托的方法。在这种情况下，这不是我们想要的行为，因为它会阻塞用户界面，并阻止其在方法运行时做出响应。

BeginInvoke 方法接受参数，你可以使用这些参数在方法完成时安排通知，以及传递给委托方法的任何数据。在此示例中，你不需要在方法完成时收到通知，且该方法不接受任何参数，因此请为这些参数指定 null 值，如下面的粗体所示：

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
 ...
 Action doPlotButtonWorkAction = new Action(doPlotButtonWork);
 doPlotButtonWorkAction.BeginInvoke(null, null);
}
```

此时代码将能够编译，但如果你尝试运行它，单击 Plot Graph 时它将无法正确工作。这是因为 doPlotButtonWork 方法中的几条语句尝试访问用户界面项目，而该方法并未在 UI 线程上运行。你在第 23 章中遇到了这个问题，并且当时也看到了解决方案——使用 UI 线程的 Dispatcher 对象来访问 UI 元素。以下步骤将修改这些语句，以便从正确的线程使用 Dispatcher 对象访问用户界面项目。

- 6. 将以下 using 语句添加到文件顶部的列表中：

```
using System.Windows.Threading;
```

DispatcherPriority 枚举位于此命名空间中。当你使用 Dispatcher 对象安排代码在 UI 线程上运行时，将使用此枚举。

- 7. 在 doPlotButtonWork 方法开头，检查初始化 bytesPerPixel 变量的语句：

```
private void doPlotButtonWork()
{
    int bytesPerPixel = 0;
    plotButton.Dispatcher.Invoke(new Action(() =>
    {
        bytesPerPixel = (graphBitmap.Format.BitsPerPixel + 7) / 8;
    }, DispatcherPriority.ApplicationIdle);
    ...
}
```

回顾第 23 章，你可以通过任何 UI 元素的 Dispatcher 属性访问 Dispatcher 对象。此代码使用 plotButton 按钮。Invoke 方法期望一个委托和一个可选的调度程序优先级。在此例中，委托引用一个 lambda 表达式。该表达式中的代码在 UI 线程上运行。DispatcherPriority 参数指示此语句应仅在应用程序空闲且用户界面中没有其他更重要的事情正在进行时运行（例如用户单击按钮、键入文本或移动窗口）。

- 8. 检查 doPlotButtonWork 方法中的最后三条语句。它们如下所示：

```
private void doPlotButtonWork()
{
    ...
    duration.Content = string.Format("Duration (ms): {0}", watch.ElapsedMilliseconds);
    graphBitmap.WritePixels(new Int32Rect(0, 0, pixelWidth, pixelHeight), data,
    stride, 0);
    graphImage.Source = graphBitmap;
}
```

这些语句引用 duration、graphBitmap 和 graphImage 对象，它们都是用户界面的一部分。因此，你必须更改这些语句以在 UI 线程上运行。

- 9. 修改这些语句，并使用 Dispatcher.Invoke 方法运行它们，如下面的粗体所示：

```
private void doPlotButtonWork()
{
    ...
    plotButton.Dispatcher.Invoke(new Action(() =>
    {
        duration.Content = string.Format("Duration (ms): {0}", watch.ElapsedMilliseconds);
        graphBitmap.WritePixels(new Int32Rect(0, 0, pixelWidth, pixelHeight), data,
        stride, 0);
        graphImage.Source = graphBitmap;
    }), DispatcherPriority.ApplicationIdle);
}
```

此代码将这些语句转换为包装在 Action 委托中的 lambda 表达式，然后使用 Dispatcher 对象调用此委托。

- 10. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

- 11. 在 Graph Demo 窗口中，单击 Plot Graph，在图表出现之前快速将窗口拖动到屏幕上的另一个位置。你会发现窗口会立即响应，而不需要先等待图表出现。

- 12. 关闭 Graph Demo 窗口。

## 取消任务和处理异常

执行长时间运行操作的应用程序的另一个常见要求是，在必要时能够停止这些操作。但是，你不应简单地中止任务，因为这可能会使应用程序中的数据处于不确定状态。相反，TPL 实现了一种协作式取消策略。协作式取消使任务能够

