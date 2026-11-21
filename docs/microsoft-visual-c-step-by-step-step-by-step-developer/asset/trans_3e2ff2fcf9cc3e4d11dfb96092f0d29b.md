

- 在“解决方案资源管理器”中，在 GraphDemo 项目中，双击 MainPage.xaml 以在“设计视图”窗口中显示窗体。注意窗体左侧窗格中出现的“取消”按钮。

- 在“代码和文本编辑器”窗口中打开 MainPage.xaml.cs 文件，并找到 CancelButton_Click 方法。当用户选择“取消”时，此方法将运行。它当前为空。

- 将以下 using 指令添加到文件顶部的列表中：

```
using System.Threading;
```

协作式取消使用的类型位于此命名空间中。

- 将名为 tokenSource 的 CancellationTokenSource 字段添加到 MainPage 类，并将其初始化为 null，如以下加粗代码所示：

```
public sealed partial class MainPage : Page
{
    ...
    private byte redValue, greenValue, blueValue;
    private CancellationTokenSource tokenSource = null;
    ...
}
```

- 找到 generateGraphData 方法，并向方法定义添加名为 token 的 CancellationToken 参数，如下所示：

```
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd,
    CancellationToken token)
{
    ...
}
```

- 在 generateGraphData 方法中，在内部 for 循环开始处，添加以下代码以检查是否已请求取消。如果是，则从方法返回；否则，继续计算值并绘制图形。

```
private void generateGraphData(byte[] data, int partitionStart, int partitionEnd,
    CancellationToken token)
{
    double a = pixelWidth / 2;
    double b = a;
    double c = pixelHeight / 2;
    for (double x = partitionStart; x < partitionEnd; x++)
    {
        double s = x * x;
        double p = Math.Sqrt(b - s);
        for (double i = -p; i < p; i += 3)
        {
            if (token.IsCancellationRequested)
            {
                return;
            }
            double r = Math.Sqrt(s + i * i) / a;
            double q = (r - 1) * Math.Sin(24 * r);
            double y = i / 3 + (q * c);
            plotXY(data, (int)(-x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

- 在 plotButton_Click 方法中，添加以下语句以实例化 tokenSource 变量，并将 CancellationToken 对象检索到名为 token 的变量中：

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
    Random rand = new Random();
    redValue = (byte)rand.Next(0xFF);
    greenValue = (byte)rand.Next(0xFF);
    blueValue = (byte)rand.Next(0xFF);

    tokenSource = new CancellationTokenSource();
    CancellationToken token = tokenSource.Token;
    ...
}
```

- 修改 plotButton_Click 方法中创建和运行两个任务的语句，并将 token 变量作为最终参数传递给 generateGraphData 方法，如下所示：

```
...
Task first = Task.Run(() => generateGraphData(data, 0, pixelWidth / 4, token));
Task second = Task.Run(() => generateGraphData(data, pixelWidth / 4,
    pixelWidth / 2, token));
...
```

- 编辑 plotButton_Click 方法的定义，并添加 async 修饰符，如下所示：

```
private async void plotButton_Click(object sender, RoutedEventArgs e)
{
    ...
}
```

- 在 plotButton_Click 方法的主体中，注释掉等待任务完成的 Task.WaitAll 语句，并用以下使用 await 运算符的语句替换它：

```
...
// Task.WaitAll(first, second);
await first;
await second;

duration.Text = "-";
...
```

进行这两个步骤中的更改是必要的，因为 Windows 用户界面具有单线程特性。在正常情况下，当按钮等用户界面组件的事件处理程序开始运行时，其他用户界面组件的事件处理程序会被阻塞，直到第一个事件处理程序完成（即使事件处理程序正在使用任务）。在此示例中，使用 Task.WaitAll 方法等待任务完成会使“取消”按钮变得无用，因为“取消”按钮的事件处理程序将在“绘制图形”按钮的处理程序完成之前不运行，在这种情况下，尝试取消操作没有意义。事实上，如前所述，当你选择“绘制图形”按钮时，用户界面在图形出现且 plotButton_Click 方法完成之前完全无响应。

await 运算符旨在处理此类情况。你只能在标记为 async 的方法内使用此运算符。其目的是释放当前线程并在后台等待任务完成。当该任务完成时，控制权将返回到方法，该方法将继续执行下一条语句。在此示例中，两个 await 语句仅允许每个任务在后台完成。第二个任务完成后，方法将继续，在 duration TextBlock 中显示这些任务完成所花费的时间。请注意，等待已完成的任务并不是错误；await 运算符将立即返回并将控制权传递给以下语句。

更多信息 第 24 章详细讨论了 async 修饰符和 await 运算符。

- 找到 cancelButton_Click 方法。然后将以下代码添加到此方法中：

```
private void cancelButton_Click(object sender, RoutedEventArgs e)
{
    if (tokenSource is not null)
    {
        tokenSource.Cancel();
    }
}
```

此代码检查 tokenSource 变量是否已实例化。如果是，则代码会对此变量调用 Cancel 方法。

- 在“调试”菜单上，选择“启动但不调试”以生成并运行应用程序。

- 在 GraphDemo 窗口中，选择“绘制图形”，并验证图形是否与之前一样出现。请注意，生成图形所需的时间更长。这是因为 generateGraphData 方法执行的迭代次数增加。

- 再次选择“绘制图形”，然后快速选择“取消”。

如果你动作迅速，在生成图形数据之前选择“取消”，此操作会导致任务正在运行的方法返回。数据不完整，因此图形会出现空洞，如下图所示。空洞的大小取决于你选择“取消”的速度。

![](img/9e8943a8ec32fe260d556824a524bdf0_613_0.png)

- 关闭 GraphDemo 应用程序并返回到 Visual Studio。

你可以通过检查 Task 对象的 Status 属性来确定任务是否已完成或已取消。Status 属性包含来自 System.Threading.Tasks.TaskStatus 枚举的值。以下列表描述了你可能会遇到的一些常见状态值（还有其他值）：

- **Created** 这是任务的初始状态。它已被创建，但尚未计划运行。
- **WaitingToRun** 任务已计划，但尚未开始运行。
- **Running** 任务当前正由线程执行。
- **RanToCompletion** 任务已成功完成，没有未经处理的异常。
- **Canceled** 任务在开始运行之前已被取消，或者它已确认取消并在未引发异常的情况下完成。
- **Faulted** 任务因异常而终止。

在下一个练习中，你将报告每个任务的状态，以便你可以查看它们何时完成或已被取消。

## 取消 Parallel For 或 ForEach 循环

Parallel.For 和 Parallel.ForEach 方法不提供对已创建的 Task 对象的直接访问。你甚至不知道有多少个任务在运行。.NET 运行时使用其自身的启发式方法，根据可用资源和计算机的当前工作负载来确定要使用的最佳数量。

如果你想提前停止 Parallel.For 或 Parallel.ForEach 方法，则必须使用 ParallelLoopState 对象。你指定为循环主体的方法必须包含一个额外的 ParallelLoopState 参数。Parallel 类创建一个 ParallelLoopState 对象，并将其作为该参数传递到方法中。Parallel 类使用此对象来保存每个方法调用的信息。该方法可以调用此对象的 Stop 方法，以指示 Parallel 类不应尝试执行已开始和完成的迭代之外的任何迭代。

以下示例显示 Parallel.For 方法为每个迭代调用 doLoopWork 方法。doLoopWork 方法检查迭代变量。如果它大于 600，则该方法调用 ParallelLoopState 参数的 Stop 方法。这会导致 Parallel.For 方法停止运行循环的进一步迭代。（当前正在运行的迭代可能会继续运行至完成。）

> **注意** 请记住，Parallel.For 循环中的迭代不是按特定顺序运行的。因此，当迭代变量的值为 600 时取消循环，并不能保证之前的 599 个迭代已经运行。同样，一些大于 600 的迭代可能已经完成。

```
Parallel.For(0, 1000, doLoopWork);
...
private void doLoopWork(int i, ParallelLoopState p)
{
    ...
    if (i > 600)
    {
        p.Stop();
    }
}
```

