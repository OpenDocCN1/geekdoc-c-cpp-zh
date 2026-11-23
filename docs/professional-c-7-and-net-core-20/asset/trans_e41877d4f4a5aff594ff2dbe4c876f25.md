

来自命名空间 Windows.UI.Xaml（适用于 UWP 应用）的 DispatcherTimer 是一种用于基于 XAML 的应用的计时器，其中事件处理程序在 UI 线程中调用，因此可以直接访问用户界面元素。

用于演示 DispatcherTimer 的示例应用程序是一个 Windows 应用，它显示每秒切换一次的时钟指针。以下 XAML 代码定义了用于启动和停止时钟的命令（代码文件 WinAppTimer/MainPage.xaml）：

```
<Page.TopAppBar>
    <CommandBar IsOpen="True">
        <AppBarButton Icon="Play" Click="{x:Bind OnTimer}" />
        <AppBarButton Icon="Stop" Click="{x:Bind OnStopTimer}" />
    </CommandBar>
</Page.TopAppBar>
```

时钟指针使用形状 Line 定义。要旋转该线条，请使用 RotateTransform 元素：

```
<Canvas Width="100" Height="100">
    <Ellipse Width="100" Height="100" Fill="Red" Canvas.Left="145"
        Canvas.Top="145" />
    <Line Canvas.Left="150" Canvas.Top="150" Fill="Green" StrokeThickness="3"
        Stroke="Blue" X1="0" Y1="0" X2="120" Y2="0" >
        <Line.RenderTransform>
            <RotateTransform CenterX="0" CenterY="0" Angle="270" x:Name="rotate" />
        </Line.RenderTransform>
    </Line>
</Canvas>
```

> 注意 XAML 形状在第 35 章“设置 XAML 应用的样式”中介绍。

DispatcherTimer 对象在 MainPage 类中创建。在构造函数中，处理程序方法被分配给 Tick 事件，并且 Interval 被指定为一秒。计时器在 OnTimer 方法中启动——即当用户单击 CommandBar 中的 Play 按钮时调用的方法（代码文件 WinAppTimer/MainPage.xaml.cs）：

```csharp
private DispatcherTimer _timer = new DispatcherTimer();
public MainPage()
{
    this.InitializeComponent();
    _timer.Tick += OnTick;
    _timer.Interval = TimeSpan.FromSeconds(1);
}
```

```csharp
private void OnTimer()
{
    _timer.Start();
}
```

```csharp
private void OnTick(object sender, object e)
{
    double newAngle = rotate.Angle + 6;
    if (newAngle >= 360) newAngle = 0;
    rotate.Angle = newAngle;
}
```

```csharp
private void OnStopTimer()
{
    _timer.Stop();
}
```

运行应用程序时，将显示时钟指针（参见图 21-1）。

![](img/f39ef1cbdb002552be11a83e02969baf_676_0.png)

图 21-1

## 线程问题

使用多线程进行编程具有挑战性。当启动访问相同数据的多个线程时，可能会出现难以查找的间歇性问题。无论您使用任务、Parallel LINQ 还是 Parallel 类，问题都是一样的。为了避免遇到麻烦，您必须注意同步问题以及多线程可能出现的问题。本节特别介绍两种问题：竞态条件和死锁。

> 注意 在使用此处显示的同步类型同步自定义集合类之前，您还应阅读第 11 章“特殊集合”，以了解已经是线程安全的集合：并发集合。

ThreadingIssues 示例的示例代码使用了以下命名空间：

- System.Diagnostics
- System.Threading
- System.Threading.Tasks
- static System.Console

您可以使用命令行参数启动示例应用程序 ThreadingIssues 来模拟竞态条件或死锁。

### 竞态条件

如果两个或多个线程访问相同的对象并且对共享状态的访问未同步，则可能发生竞态条件。为了演示竞态条件，以下示例定义了类 StateObject，其中包含一个 int 字段和方法 ChangeState。在 ChangeState 的实现中，会验证 state 变量以确定其是否包含 5；如果是，则递增该值。`Trace.Assert` 是下一条语句，它会立即验证 state 现在包含值 6。

在将包含值 5 的变量递增 1 之后，您可能会假设该变量现在具有值 6，但情况不一定如此。例如，如果一个线程刚刚完成了 `if (_state == 5)` 语句，它可能会被抢占，调度程序会运行另一个线程。第二线程现在进入 if 块，因为 state 仍然具有值 5，因此 state 递增 1 到 6。然后再次调度第一个线程，在下一条语句中 state 递增到 7。这时就会发生竞态条件，并显示断言消息（代码文件 ThreadingIssues/SampleTask.cs）：

```csharp
public class StateObject
{
    private int _state = 5;

    public void ChangeState(int loop)
    {
        if (_state == 5)
        {
            _state++;

            if (_state != 6)
            {
                Console.WriteLine($"Race condition occurred after {loop} loops");
                Trace.Fail("race condition");
            }
        }
        _state = 5;
    }
}
```

您可以通过为任务定义方法来验证这一点。类 SampleTask 的方法 RaceCondition 将 StateObject 作为参数。在无限 while 循环内部，会调用 ChangeState 方法。变量 i 仅用于在断言消息中显示循环次数：

```csharp
public class SampleTask
{
    public void RaceCondition(object o)
    {
        Trace.Assert(o is StateObject, "o must be of type StateObject");
        StateObject state = o as StateObject;
        int i = 0;

        while (true)
        {
            state.ChangeState(i++);
        }
    }
}
```

在程序的 Main 方法中，会创建一个由所有任务共享的新 StateObject。通过调用 RaceCondition 方法并将 lambda 表达式传递给 Task 的 Run 方法来创建 Task 对象。然后主线程等待用户输入。但是，程序很可能在读取用户输入之前停止，因为会发生竞态条件：

```csharp
public void RaceConditions()
{
    var state = new StateObject();
    for (int i = 0; i < 2; i++)
    {
        Task.Run(() => new SampleTask().RaceCondition(state));
    }
}
```

启动程序时，会出现竞态条件。直到第一个竞态条件发生所需的时间取决于您的系统以及您是以发布版本还是调试版本生成程序。使用发布版本时，问题发生得更频繁，因为代码已优化。如果您的系统中有多个 CPU 或双四核 CPU（多个线程可以并发运行），则问题比单核 CPU 发生得更频繁。单核 CPU 上也会出现该问题，因为线程调度是抢占式的，但问题发生频率不高。

在我的系统上运行程序的一次过程中，我在 85,232 次循环后看到一个错误；在另一次运行中，错误在 70,037 次循环后显现。如果多次启动应用程序，您始终会得到不同的结果。

您可以通过锁定共享对象来避免该问题。在线程内部，使用 lock 语句锁定线程间共享的变量 state，如以下示例所示。对于 state 对象，只能有一个线程存在于 lock 块中。由于此对象在所有线程之间共享，如果另一个线程已为自己获取了锁，则线程必须在 lock 处等待。只要使用 lock 语句访问锁并在 lock 块结束时释放它，并且每个更改 state 变量引用的对象的线程都使用锁，竞态条件就不再发生：

```csharp
public class SampleTask
{
    public void RaceCondition(object o)
    {
        Trace.Assert(o is StateObject, "o must be of type StateObject");
        StateObject state = o as StateObject;
        int i = 0;
        while (true)
        {
            lock (state) // no race condition with this lock
            {
                state.ChangeState(i++);
            }
        }
    }
}
```

> 注意 使用下载的示例代码时，需要取消注释 lock 语句以解决竞态条件问题。

与其在使用共享对象时执行锁定，不如使共享对象成为线程安全的。在以下代码中，ChangeState 方法包含一个 lock 语句。因为您无法锁定 state 变量本身（只有引用类型可用于锁定），所以定义并使用了 object 类型的变量 sync 与 lock 语句配合使用。如果每次更改 state 的值时都使用相同的同步对象进行锁定，竞态条件就不再发生：

```csharp
public class StateObject
{
    private int _state = 5;
    private object sync = new object();
    public void ChangeState(int loop)
    {
        lock (sync)
        {
            if (_state == 5)
```

