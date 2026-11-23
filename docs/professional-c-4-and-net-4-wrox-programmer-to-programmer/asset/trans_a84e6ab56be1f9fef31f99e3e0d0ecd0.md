

如果在创建 Timer 对象后需要更改时间间隔，可以使用 Change() 方法传递新值。

```csharp
private static void ThreadingTimer()
{
    var t1 = new System.Threading.Timer(
        TimeAction, null, TimeSpan.FromSeconds(2),
        TimeSpan.FromSeconds(3));
    Thread.Sleep(15000);
    t1.Dispose();
}

static void TimeAction(object o)
{
    Console.WriteLine("System.Threading.Timer {0:T}", DateTime.Now);
}
```

System.Timers 命名空间中 Timer 类的构造函数只需要一个时间间隔。间隔结束后应调用的方法由 Elapsed 事件指定。此事件需要 ElapsedEventHandler 类型的委托，该委托需要 object 和 ElapsedEventArgs 参数，如 TimeAction 方法所示。AutoReset 属性指定计时器是否应重复触发。如果将此属性设置为 false，则事件仅触发一次。调用 Start 方法可启用计时器触发事件。不调用 Start 方法，也可以将 Enabled 属性设置为 true。Start() 在幕后不做其他事情。Stop() 方法将 Enabled 属性设置为 false 以停止计时器。

```csharp
private static void TimersTimer()
{
    var t1 = new System.Timers.Timer(1000);
    t1.AutoReset = true;
    t1.Elapsed += TimeAction;
    t1.Start();
    Thread.Sleep(10000);
    t1.Stop();
    t1.Dispose();
}

static void TimeAction(object sender, System.Timers.ElapsedEventArgs e)
{
    Console.WriteLine("System.Timers.Timer {0:T}", e.SignalTime);
}
```

## 基于事件的异步模式

本章前面，你已经看到基于 IAsyncResult 接口的异步模式。使用异步回调时，回调线程与调用线程不同。使用 Windows Forms 或 WPF 时，这是一个问题，因为 Windows Forms 和 WPF 控件绑定到单个线程。对于每个控件，只能从创建控件的线程调用方法。这也意味着，如果你有一个后台线程，则无法直接从该线程访问 UI 控件。

从与创建线程不同的线程调用 Windows Forms 控件的唯一方法是 Invoke()、BeginInvoke()、EndInvoke() 以及 InvokeRequired 属性。BeginInvoke() 和 EndInvoke() 是 Invoke() 的异步变体。这些方法切换到创建线程以调用分配给可传递给这些方法的委托参数的方法。使用这些方法并不容易，因此从 .NET 2.0 开始，添加了一个新组件及新的异步模式：基于事件的异步模式。

使用基于事件的异步模式时，异步组件提供带有 Async 后缀的方法；例如，同步方法 DoTask() 在异步版本中名为 DoTaskAsync()。要获取结果信息，组件还需要定义带有 Completed 后缀的事件，例如 DoTaskCompleted。虽然 DoTaskAsync() 方法中发生的操作在后台线程中运行，但事件 DoTaskCompleted 在与调用者相同的线程中触发。

使用基于事件的异步模式时，异步组件可选地支持取消和进度信息。对于取消，方法应命名为 CancelAsync()，对于进度，会提供带有 ProgressChanged 后缀的事件，例如 DoTaskProgressChanged。

## BackgroundWorker

BackgroundWorker 类是异步事件模式的一种实现。RunWorkerAsync() 方法异步启动与 DoWork 事件关联的方法。工作完成后，会触发 RunWorkerCompleted 事件。此处使用的名称完全符合前面解释的基于事件的异步模式命名规范。

如果将 WorkerSupportsCancellation 属性设置为 true，BackgroundWorker 也可能支持取消。在这种情况下，可以通过调用 CancelAsync 方法取消工作。但是，正在执行的工作需要检查 CancellationPending 属性以验证是否应停止工作。与新的取消框架类似，BackgroundWorker 支持协作式取消。

在显示进度信息方面，BackgroundWorker 也能发挥有用的作用。WorkerReportsProgress 属性提供任务是否返回进度信息的信息。如果是这种情况，可以将 ProgressChanged 事件分配给以接收进度变化信息。执行工作的任务需要通过调用 ReportProgress() 方法并传递完成百分比来报告进度。

> 另一个实现异步事件模式的类是 System.Net 命名空间中的 WebClient 组件。该类使用 WebRequest 和 WebResponse 类，但提供了更易于使用的接口。WebRequest 和 WebResponse 类也提供异步编程，但这里是基于带有 IAsyncResult 接口的异步模式。

示例应用程序演示了在 WPF 应用程序中使用 BackgroundWorker 控件来执行耗时任务。创建一个新的 WPF 应用程序，并向窗口添加三个 Label 控件、三个 TextBox 控件、两个 Button 控件和一个 ProgressBar，如运行中的应用程序所示，参见图 20-3。

| 控件 | 属性和事件 | 值 |
| :--- | :--- | :--- |
| Label | Content | X: |
| TextBox | x:Name | TextX |
| Label | Content | Y: |
| TextBox | x:Name | textY |
| Label | Content | 结果： |
| TextBox | x:Name | textResult |
| Button | x:Name | buttonCalculate |
| | Text | 计算 |
| | Click | OnCalculate |
| Button | x:Name | buttonCancel |
| | Text | 取消 |
| | IsEnabled | False |
| | Click | OnCancel |
| ProgressBar | x:Name | progressBar |

![](img/70ec1e507fa16a933b9a183760a019c9_596_0.png)

## 图 20-3

在代码隐藏文件中，向 BackgroundWorkerWindow 添加一个 BackgroundWorker 对象，并将 DoWork 事件分配给 OnDoWork() 方法。对于 BackgroundWorker 类，需要导入 System.ComponentModel 命名空间。

```csharp
public partial class BackgroundWorkerWindow : Window
{
    private BackgroundWorker backgroundWorker;

    public BackgroundWorkerWindow()
    {
        InitializeComponent();
        backgroundWorker = new BackgroundWorker();
        backgroundWorker.DoWork += OnDoWork;
    }
}
```

OnCalculate() 方法是名为 buttonCalculate 的 Button 控件的 Click 事件的事件处理程序。在实现中，buttonCalculate 被禁用，因此在计算完成之前用户无法再次单击该按钮。要启动 BackgroundWorker，请调用 RunWorkerAsync() 方法。BackgroundWorker 使用线程池线程执行计算。RunWorkerAsync() 需要输入参数，这些参数将传递给分配给 DoWork 事件的处理程序。

```csharp
private void OnCalculate(object sender, RoutedEventArgs e)
{
    this.buttonCalculate.IsEnabled = false;
    this.textResult.Text = String.Empty;
    this.buttonCancel.IsEnabled = true;
    this.progressBar.Value = 0;

    backgroundWorker.RunWorkerAsync(Tuple.Create<int, int>(
        int.Parse(TextX.Text),
        int.Parse(textY.Text)));
}
```

OnDoWork() 方法连接到 BackgroundWorker 控件的 DoWork 事件。使用 DoWorkEventArgs args，通过 Argument 属性接收输入参数。该实现使用 5 秒的休眠时间来模拟耗时的功能。休眠后，计算结果写入 DoWorkEventArgs 的 Result 属性。如果将计算和休眠时间添加到 OnCalculate() 方法中，则在该方法处于活动状态时，Windows 应用程序将阻止用户输入。但是，这里使用了单独的线程，用户界面仍然处于活动状态。

