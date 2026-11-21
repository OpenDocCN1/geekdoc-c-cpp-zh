

即使您当前未指定任何特定的任务创建选项并且使用默认任务计划程序，也应考虑使用 TaskFactory 对象；它可确保一致性，并且如果您将来需要自定义此过程，则需要修改的代码更少，以确保所有任务以相同方式运行。Task 类通过静态 Factory 属性公开 TPL 使用的默认 TaskFactory。您可以这样使用它：

```
Task task = Task.Factory.StartNew(doWork);
```

并行调用操作的应用程序的一个常见要求是同步任务。Task 类提供 Wait 方法，该方法实现简单的任务协调方式。它使您能够暂停当前线程的执行，直到指定任务完成，如下所示：

```
task2.Wait(); // Wait at this point until task2 completes
```

您可以使用 Task 类的静态 WaitAll 和 WaitAny 方法等待一组任务。这两个方法都接受包含一组 Task 对象的 params 数组。WaitAll 方法等待直到所有指定任务均已完成，而 WaitAny 方法等待直到至少一个指定任务完成。您可以这样使用它们：

```
Task.WaitAll(task, task2); // Wait for both task and task2 to complete
Task.WaitAny(task, task2); // Wait for either of task or task2 to complete
```

## 使用 Task 类实现并行

在下一个练习中，您将使用 Task 类将应用程序中处理器密集型代码并行化，并将看到这种并行化如何通过将计算分布到多个处理器内核来缩短应用程序运行所需的时间。

名为 GraphDemo 的应用程序包含一个 WPF 窗体，该窗体使用 Image 控件显示图表。该应用程序通过执行复杂计算来绘制图表的点。

> 注意 本章中的练习旨在在具有多核处理器的计算机上运行。如果您只有单核 CPU，则不会观察到相同的效果。另外，在练习之间不应启动任何其他程序或服务，因为这些可能会影响您看到的结果。

## 检查并运行 GraphDemo 单线程应用程序

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。

- 2. 打开 GraphDemo 解决方案，该解决方案位于您的文档文件夹中的 Microsoft Press\Visual CSharp Step By Step\Chapter 27\GraphDemo 文件夹中。

- 3. 在解决方案资源管理器的 GraphDemo 项目中，双击文件 GraphWindow.xaml 以在设计视图窗口中显示窗体。

窗体包含以下控件：

- 名为 graphImage 的 Image 控件。此图像控件显示应用程序呈现的图表。

- 名为 plotButton 的 Button 控件。用户单击此按钮以生成图表数据并在 graphImage 控件中显示它。

- 名为 duration 的 Label 控件。应用程序在此标签中显示生成和呈现图表数据所需的时间。

- 4. 在解决方案资源管理器中，展开 GraphWindow.xaml，然后双击 GraphWindow.xaml.cs 以在代码和文本编辑器窗口中显示窗体的代码。

窗体使用名为 graphBitmap 的 System.Windows.Media.Imaging.WriteableBitmap 对象来呈现图表。变量 pixelWidth 和 pixelHeight 分别指定 WriteableBitmap 对象的水平和垂直分辨率，变量 dpiX 和 dpiY 分别指定图像的水平和垂直密度（以每英寸点数为单位）。

```
public partial class GraphWindow : Window
{
    private static long availableMemorySize = 0;
    private int pixelWidth = 0;
    private int pixelHeight = 0;
    private double dpiX = 96.0;
    private double dpiY = 96.0;
    private WriteableBitmap graphBitmap = null;
}
```

- 5. 检查 GraphWindow 构造函数。它如下所示：

```
public GraphWindow()
{
    InitializeComponent();
    PerformanceCounter memCounter = new PerformanceCounter("Memory", "Available Bytes");
    availableMemorySize = Convert.ToInt64(memCounter.NextValue());
    this.pixelWidth = (int)availablePhysicalMemory / 20000;
    if (this.pixelWidth < 0 || this.pixelWidth > 15000)
    this.pixelWidth = 15000;
    this.pixelHeight = (int)availablePhysicalMemory / 40000;
    if (this.pixelHeight < 0 || this.pixelHeight > 7500)
        this.pixelHeight = 7500;
}
```

为避免向您展示会耗尽计算机可用内存并生成 OutOfMemory 异常的代码，此应用程序创建一个 PerformanceCounter 对象来查询计算机上的可用物理内存量。然后，它使用此信息来确定 pixelWidth 和 pixelHeight 变量的适当值。计算机上的可用内存越多，为 pixelWidth 和 pixelHeight 生成的值就越大（受这些变量各自 15,000 和 7500 的限制），并且随着本章练习的进行，您将越多地看到使用 TPL 的好处。但是，如果您发现应用程序仍然生成 OutOfMemory 异常，请增加用于生成 pixelWidth 和 pixelHeight 值的除数（20,000 和 40,000）。

如果您拥有大量内存，则为 pixelWidth 和 pixelHeight 计算的值可能会溢出。在这种情况下，它们将包含负值，并且应用程序稍后将因异常而失败。构造函数中的代码检查此情况，并将 pixelWidth 和 pixelHeight 字段设置为一对有用的值，这些值使应用程序能够在此情况下正确运行。

- 6. 检查 plotButton_Click 方法的代码：

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
    if (graphBitmap == null)
    {
        graphBitmap = new WriteableBitmap(pixelWidth, pixelHeight, dpiX, dpiY,
        PixelFormats.Gray8, null);
    }

    int bytesPerPixel = (graphBitmap.Format.BitsPerPixel + 7) / 8;
    int stride = bytesPerPixel * graphBitmap.PixelWidth;
    int dataSize = stride * graphBitmap.PixelHeight;
    byte [] data = new byte[dataSize];

    Stopwatch watch = Stopwatch.StartNew();
    generateGraphData(data);

    duration.Content = string.Format("Duration (ms): {0}", watch.ElapsedMilliseconds);
    graphBitmap.WritePixels(
        new Int32Rect(0, 0, graphBitmap.PixelWidth, graphBitmap.PixelHeight),
        data, stride, 0);
    graphImage.Source = graphBitmap;
}
```

当用户单击 plotButton 按钮时，此方法将运行。如果用户之前未通过单击 plotButton 按钮创建 graphBitmap 对象，则代码将实例化该对象，并指定每个像素表示一种灰色阴影，每像素 8 位。此方法使用以下变量和方法：

- bytesPerPixel 变量计算保存每个像素所需的字节数。（WriteableBitmap 类型支持一系列像素格式，全彩色图像每像素最多 128 位。）

- stride 变量包含 WriteableBitmap 对象中相邻像素之间的垂直距离（以字节为单位）。

- dataSize 变量计算保存 WriteableBitmap 对象数据所需的字节数。此变量用于以适当大小初始化 data 数组。

- data 字节数组保存图表的数据。

- watch 变量是一个 System.Diagnostics.Stopwatch 对象。Stopwatch 类型对于计时操作很有用。Stopwatch 类型的静态 StartNew 方法创建一个 Stopwatch 对象的新实例并启动它。您可以通过检查 ElapsedMilliseconds 属性来查询 Stopwatch 对象的运行时间。

- generateGraphData 方法使用要由 WriteableBitmap 对象显示的图表数据填充 data 数组。您将在下一步中检查此方法。

- WriteableBitmap 类的 WritePixels 方法将数据从字节数组复制到位图以进行呈现。此方法接受一个 Int32Rect 参数，该参数指定要在 WriteableBitmap 对象中填充的区域、用于复制到 WriteableBitmap 对象的数据、WriteableBitmap 对象中相邻像素之间的垂直距离，以及开始将数据写入 WriteableBitmap 对象的偏移量。

> 注意 您可以使用 WritePixels 方法有选择地覆盖 WriteableBitmap 对象中的信息。在此示例中，代码会覆盖整个内容。有关 WriteableBitmap 类的更多信息，请查阅随 Visual Studio 2010 安装的 .NET Framework 类库文档。

- Image 控件的 Source 属性指定 Image 控件应呈现的数据。此示例将 Source 属性设置为 WriteableBitmap 对象。

