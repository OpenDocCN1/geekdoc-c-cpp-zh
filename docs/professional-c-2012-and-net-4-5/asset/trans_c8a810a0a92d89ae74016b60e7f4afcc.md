

使用 Visual Studio，可以通过在“服务资源管理器”中选择“性能计数器”，然后从上下文菜单中选择“创建新类别”来创建新的性能计数器类别。这将启动性能计数器生成器（请参见图 20-7）。将性能计数器类别的名称设置为 Wrox 性能计数器。下表显示了示例应用程序的所有性能计数器。

注意 要使用 Visual Studio 创建性能计数器类别，必须以提升模式启动 Visual Studio。

![](img/9fdff676649c44eb6299d9627f96c2c3_606_0.png)

图 20-7

| 性能计数器 | 说明 | 类型 |
|---|---|---|
| 按钮单击次数 | 按钮单击总次数 | NumberOfItems32 |
| 每秒按钮单击次数 | 每秒按钮单击次数 | RateOfCountsPerSecond32 |
| 鼠标移动事件次数 | 鼠标移动事件总次数 | NumberOfItems32 |
| 每秒鼠标移动事件次数 | 每秒鼠标移动事件次数 | RateOfCountsPerSecond32 |

性能计数器生成器将配置写入性能数据库。也可以通过使用 System.Diagnostics 命名空间中 PerformanceCounterCategory 类的 Create 方法动态完成此操作。以后可以使用 Visual Studio 轻松为其他系统添加安装程序。

以下代码片段演示了如何以编程方式添加性能类别。使用 Visual Studio 提供的工具，只能创建不针对运行应用程序的不同进程具有不同值的全局性能类别。以编程方式创建性能类别使您能够监视来自不同应用程序的性能计数，如下所示。

首先，定义了类别名称的 const，以及包含性能计数名称的 SortedList<TKey, TValue>（代码文件 PerformanceCounterDemo/MainWindow.xaml.cs）：

```csharp
private const string performanceCategoryName =
    "My Performance Counters";
private SortedList<string, string> perfCountNames;
```

perfCountNames 变量的列表在方法 InitializePerformanceCountNames 中填充。排序列表的值定义为 Tuple<string, string>，以定义性能计数器的名称和说明：

```csharp
private void InitializePerformanceCountNames()
{
    perfCountNames = new SortedList<string, string>();
    perfCountNames.Add("clickCount", Tuple.Create("# of button Clicks",
        "Total # of button clicks"));
    perfCountNames.Add("clickSec", Tuple.Create("# of button clicks/sec",
        "# of button clicks per second"));
    perfCountNames.Add("mouseCount", Tuple.Create("# of mouse move events",
        "Total # of mouse move events"));
    perfCountNames.Add("mouseSec", Tuple.Create("# of mouse move events/sec",
        "# of mouse move events in one second"));
}
```

接下来，在方法 OnRegisterCounts 中创建性能计数器类别。在验证类别不存在的检查之后，将创建 CounterCreationData 数组，并用性能计数器的类型和名称填充它。接下来，PerformanceCounterCategory.Create 创建新类别。PerformanceCounterCategoryType.MultiInstance 定义计数不是全局的，而是可以为不同实例存在不同值：

```csharp
private void OnRegisterCounts(object sender, RoutedEventArgs e)
{
    if (!PerformanceCounterCategory.Exists(
        performanceCategoryName))
    {
        var counterCreationData = new CounterCreationData[4];
        counterCreationData[0] = new CounterCreationData
        {
            CounterName = perfCountNames["clickCount"].Item1,
            CounterType = PerformanceCounterType.NumberOfItems32,
            CounterHelp = perfCountNames["clickCount"].Item2,
        };
        counterCreationData[1] = new CounterCreationData
        {
            CounterName = perfCountNames["clickSec"].Item1,
            CounterType = PerformanceCounterType.RateOfCountsPerSecond32,
            CounterHelp = perfCountNames["clickSec"].Item2,
        };
        counterCreationData[2] = new CounterCreationData
        {
            CounterName = perfCountNames["mouseCount"].Item1,
            CounterType = PerformanceCounterType.NumberOfItems32,
            CounterHelp = perfCountNames["mouseCount"].Item2,
        };
        counterCreationData[3] = new CounterCreationData
        {
            CounterName = perfCountNames["mouseSec"].Item1,
            CounterType = PerformanceCounterType.RateOfCountsPerSecond32,
            CounterHelp = perfCountNames["mouseSec"].Item2,
        };
        var counters = new CounterCreationDataCollection(counterCreationData);

        var category = PerformanceCounterCategory.Create(
            performanceCategoryName,
            "Sample Counters for Professional C#",
            PerformanceCounterCategoryType.MultiInstance,
            counters);

        MessageBox.Show(String.Format("category {0} successfully created",
            category.CategoryName));
    }
}
```

## 添加 PerformanceCounter 组件

对于 Windows 窗体或 Windows 服务应用程序，可以通过从工具箱或“服务资源管理器”拖放到设计器曲面来添加 PerformanceCounter 组件。

对于 WPF 应用程序，这不可能。但是，手动定义性能计数器的工作量并不大，这是通过方法 InitializePerformanceCounters() 完成的。在以下示例中，所有性能计数器的 CategoryName 都从 const 字符串 performanceCounterCategoryName 设置，CounterName 设置为排序列表。由于应用程序写入性能计数，因此必须将 ReadOnly 属性设置为 false。在编写仅用于显示目的而读取性能计数器的应用程序时，可以使用 ReadOnly 属性的默认值 true。PerformanceCounter 对象的 InstanceName 设置为应用程序名称。如果计数器配置为全局计数，则可能不设置 InstanceName。

```csharp
private PerformanceCounter performanceCounterButtonClicks;
private PerformanceCounter performanceCounterButtonClicksPerSec;
private PerformanceCounter performanceCounterMouseMoveEvents;
private PerformanceCounter performanceCounterMouseMoveEventsPerSec;

private void InitializePerformanceCounters()
{
    performanceCounterButtonClicks = new PerformanceCounter
    {
        CategoryName = performanceCounterCategoryName,
        CounterName = perfCountNames["clickCount"].Item1,
        ReadOnly = false,
        MachineName = ".",
        InstanceLifetime = PerformanceCounterInstanceLifetime.Process,
        InstanceName = this.InstanceName
    };
    performanceCounterButtonClicksPerSec = new PerformanceCounter
    {
        CategoryName = performanceCounterCategoryName,
        CounterName = perfCountNames["clickSec"].Item1,
        ReadOnly = false,
        MachineName = ".",
        InstanceLifetime = PerformanceCounterInstanceLifetime.Process,
        InstanceName = this.InstanceName
    };
    performanceCounterMouseMoveEvents = new PerformanceCounter
    {
        CategoryName = performanceCounterCategoryName,
        CounterName = perfCountNames["mouseCount"].Item1,
        ReadOnly = false,
        MachineName = ".",
        InstanceLifetime = PerformanceCounterInstanceLifetime.Process,
        InstanceName = this.InstanceName
    };
    performanceCounterMouseMoveEventsPerSec = new PerformanceCounter
    {
        CategoryName = performanceCounterCategoryName,
        CounterName = perfCountNames["mouseSec"].Item1,
        ReadOnly = false,
        MachineName = ".",
        InstanceLifetime = PerformanceCounterInstanceLifetime.Process,
        InstanceName = this.InstanceName
    };
}
```

要计算性能值，需要添加字段 clickCountPerSec 和 mouseMoveCountPerSec：

```csharp
public partial class MainWindow : Window
{
    // Performance monitoring counter values
    private int clickCountPerSec = 0;
    private int mouseMoveCountPerSec = 0;
}
```

向按钮的 Click 事件添加事件处理程序，向按钮的 MouseMove 事件添加事件处理程序，并将以下代码添加到处理程序中：

```csharp
private void OnButtonClick(object sender, RoutedEventArgs e)
{
    this.performanceCounterButtonClicks.Increment();
    this.clickCountPerSec++;
}
```

```csharp
private void OnMouseMove(object sender, MouseEventArgs e)
{
    this.performanceCounterMouseMoveEvents.Increment();
    this.mouseMoveCountPerSec++;
}
```

PerformanceCounter 对象的 Increment 方法将计数器递增 1。如果需要将计数器递增超过 1（例如，要添加有关发送或接收的字节计数的信息），可以使用 IncrementBy 方法。对于以秒显示值的性能计数，仅递增两个变量 clickCountPerSec 和 mouseMovePerSec。

要每秒显示更新的值，请向 MainWindow 的成员添加 DispatcherTimer：

```csharp
private DispatcherTimer timer;
```

此计时器在构造函数中配置并启动。DispatcherTimer 类是来自命名空间 System.Windows.Threading 的计时器。对于非 WPF 应用程序，可以使用第 21 章“线程、任务和同步”中讨论的其他计时器。计时器调用的代码是用匿名方法定义的：

```csharp
public MainWindow()
{
    InitializeComponent();
    InitializePerformanceCountNames();
    InitializePerformanceCounters();
    if (PerformanceCounterCategory.Exists(performanceCounterCategoryName))
    {

