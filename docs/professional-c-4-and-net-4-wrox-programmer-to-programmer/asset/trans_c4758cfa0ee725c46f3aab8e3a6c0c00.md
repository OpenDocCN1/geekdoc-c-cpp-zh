

```
private void OnDoWork(object sender, DoWorkEventArgs e)
{
    var t = e.Argument as Tuple<int, int>;
    Thread.Sleep(5000);
    e.Result = t.Item1 + t.Item2;
}
```

OnDoWork 完成后，后台工作器触发 RunWorkerCompleted 事件。方法 OnRunWorkerCompleted() 与此事件关联。在这里，结果从 RunWorkerCompletedEventArgs 参数的 Result 属性接收，并且此结果写入到结果 TextBox 控件。触发事件时，BackgroundWorker 控件将控制权切换到创建线程，因此无需使用 WPF 控件的 Invoke 方法，可以直接调用 UI 控件的属性和方法。

```
private void OnRunWorkerCompleted(object sender,
    RunWorkerCompletedEventArgs e)
{
    this.txtResult.Text = e.Result.ToString();
    this.buttonCalculate.IsEnabled = true;
    this.buttonCancel.IsEnabled = false;
}
```

现在，你可以测试应用程序，并看到计算独立于 UI 线程运行，UI 仍然处于活动状态，窗口可以移动。但是，取消和进度条功能仍需实现。

## 启用取消

要启用取消功能以在线程运行时停止其进度，必须将 BackgroundWorker 属性 WorkerSupportsCancellation 设置为 true。接下来，必须实现与控件 buttonCancel 的 Click 事件相连接的 OnCancel 处理程序。BackgroundWorker 控件具有 CancelAsync() 方法，用于取消正在进行的异步任务。

```
private void OnCancel(object sender, RoutedEventArgs e)
{
    backgroundWorker.CancelAsync();
}
```

代码片段 BackgroundWorkersSample/Window1.xaml.cs

异步任务不会自动取消。在执行异步任务的 OnDoWork() 处理程序中，必须修改实现以检查 BackgroundWorker 控件的 CancellationPending 属性。一旦调用 CancelAsync()，此属性即被设置。如果有待处理的取消操作，请将 DoWorkEventArgs 的 Cancel 属性设置为 true 并退出处理程序。

```
private void OnDoWork(object sender, DoWorkEventArgs e)
{
    var t = e.Argument as Tuple<int, int>;
    for (int i = 0; i < 10; i++)
    {
        Thread.Sleep(500);
        if (backgroundWorker.CancellationPending)
        {
            e.Cancel = true;
            return;
        }
    }
    e.Result = t.Item1 + t.Item2;
}
```

如果异步方法已成功完成或已被取消，则会调用完成处理程序 OnWorkCompleted()。如果已被取消，则无法访问 Result 属性，因为这会抛出 InvalidOperationException，并附带操作已被取消的信息。因此，必须检查 RunWorkerCompletedEventArgs 的 Canceled 属性并相应处理。

```
private void OnWorkCompleted(object sender,
    RunWorkerCompletedEventArgs e)
{
    if (e.Cancelled)
    {
        this.textResult.Text = "Cancelled";
    }
    else
    {
        this.textResult.Text = e.Result.ToString();
    }
    this.buttonCalculate.IsEnabled = true;
    this.buttonCancel.IsEnabled = false;
}
```

再次运行应用程序，你可以从用户界面取消异步进度。

## 启用进度

要将进度信息传递到用户界面，必须将 BackgroundWorker 属性 WorkerReportsProgress 设置为 true。

使用 OnDoWork 方法，可以通过 ReportProgress() 方法向 BackgroundWorker 控件报告进度。

```
private void OnDoWork(object sender, DoWorkEventArgs e)
{
    var t = e.Argument as Tuple<int, int>;
    for (int i = 0; i < t.Item1; i++)
    {
        Thread.Sleep(500);
        backgroundWorker.ReportProgress(i * 10);
        if (backgroundWorker.CancellationPending)
        {
            e.Cancel = true;
            return;
        }
    }
    e.Result = t.Item1 + t.Item2;
}
```

代码片段 BackgroundWorkersSample/Window1.xaml.cs

方法 ReportProgress() 触发 BackgroundWorker 控件的 ProgressChanged 事件。此事件将控制权切换到 UI 线程。

将方法 OnProgressChanged() 添加到 ProgressChanged 事件，并在实现中将从 ProgressChangedEventArgs 的 ProgressPercentage 属性接收的新值设置到进度条控件：

```
private void OnProgressChanged(object sender, ProgressChangedEventArgs e)
{
    this.progressBar.Value = e.ProgressPercentage;
}
```

在 OnWorkCompleted() 事件处理程序中，进度条最终被设置为 100% 的值：

```
private void OnWorkCompleted(object sender, RunWorkerCompletedEventArgs e)
{
    if (e.Cancelled)
    {
        this.textBoxResult.Text = "Canceled";
    }
    else
    {
        this.textBoxResult.Text = e.Result.ToString();
    }
    this.buttonCalculate.Enabled = true;
    this.buttonCancel.Enabled = false;
    this.progressBar.Value = 100;
}
```

## 创建基于事件的异步组件

要创建支持基于事件的异步模式的自定义组件，需要完成更多工作。为了用简单场景演示这一点，类 AsyncComponent 在一段时间后只返回转换后的输入字符串，如同步方法 LongTask() 所示。为了提供异步支持，异步类的公共接口包括 LongTaskAsync() 和事件 LongTaskCompleted。此事件的类型为 EventHandler<LongTaskCompletedEventArgs>，它定义了参数类型 object 和 LongTaskCompletedEventArgs。LongTaskCompletedEventArgs 是稍后创建的一种类型，调用者可从中读取异步操作的结果。

此外，还需要一些辅助方法，如 DoLongTask 和 CompletionMethod，这些方法将在下文讨论。

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Threading;

namespace Wrox.ProCSharp.Threading
{
    public delegate void LongTaskCompletedEventHandler(object sender,
        LongTaskCompletedEventArgs e);

    public partial class AsyncComponent : Component
    {
        private Dictionary<object, AsyncOperation> userStateDictionary =
            new Dictionary<object, AsyncOperation>();
        private SendOrPostCallback onCompletedDelegate;

        public event EventHandler<LongTaskCompletedEventArgs> LongTaskCompleted;

        public AsyncComponent()
        {
            InitializeComponent();
            InitializeDelegates();
        }

        public AsyncComponent(IContainer container)
        {
            container.Add(this);

            InitializeComponent();
            InitializeDelegates();
        }

        private void InitializeDelegates()
        {
            onCompletedDelegate = LongTaskCompletion;
        }

        public string LongTask(string input)
        {
            Console.WriteLine("LongTask started");
            Thread.Sleep(5000);
            Console.WriteLine("LongTask finished");
            return input.ToUpper();
        }

        public void LongTaskAsync(string input, object taskId)
        {
            //..
        }

        private void LongTaskCompletion(object operationState)
        {
            //..
        }

        protected void OnLongTaskCompleted(LongTaskCompletedEventArgs e)
        {
            //..
        }

        // running in a background thread
        private void DoLongTask(string input, AsyncOperation asyncOp)
        {
            //..
        }

        private void CompletionMethod(string output, Exception ex,
            bool cancelled, AsyncOperation asyncOp)
        {
            //..
        }
    }

    public class LongTaskCompletedEventArgs : AsyncCompletedEventArgs
    {
        //..
    }
}
```

代码片段 AsyncComponent/AsyncComponent.cs

方法 LongTaskAsync 需要以异步方式启动同步操作。如果组件允许并发多次启动异步任务，则客户端需要有一个选项来将不同结果映射到已启动的任务。这就是为什么 LongTaskAsync 的第二个参数需要 taskId，客户端可使用它将结果映射。当然，在组件内部也需要记住任务 ID 以映射结果。.NET 提供了类 AsyncOperationManager，用于创建 AsyncOperation 对象以帮助跟踪操作状态。类 AsyncOperationManager 具有一个方法 CreateOperation()，可以传入任务标识符，并返回一个 AsyncOperation 对象。此操作作为项保存在先前创建的字典 UserStateDictionary 中。

然后，创建一个类型为 Action<string, AsyncOperation> 的委托，并将方法 DoLongTask 分配给该委托实例。BeginInvoke() 是委托的方法，用于使用线程池中的线程异步启动方法 DoLongTask()。此处需要的参数

