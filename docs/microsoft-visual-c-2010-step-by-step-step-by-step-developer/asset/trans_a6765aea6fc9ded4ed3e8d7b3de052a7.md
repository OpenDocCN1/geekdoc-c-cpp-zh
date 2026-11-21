

并发任务时，跟踪和处理异常会变得更加复杂。问题在于不同的任务可能各自生成自己的异常，你需要一种方法来捕获和处理可能同时抛出的多个异常。这时 AggregateException 类就派上用场了。

AggregateException 充当异常集合的包装器。集合中的每个异常可能由不同的任务抛出。在你的应用程序中，你可以捕获 AggregateException 异常，然后遍历此集合并执行任何必要的处理。为了帮助你，AggregateException 类提供了 Handle 方法。Handle 方法接受一个引用方法的 Func<Exception, bool> 委托。被引用的方法将 Exception 对象作为其参数并返回一个布尔值。当你调用 Handle 时，被引用的方法会针对 AggregateException 对象中的集合里的每个异常运行。被引用的方法可以检查异常并采取适当的操作。如果被引用的方法处理了异常，它应该返回 true。否则，它应该返回 false。当 Handle 方法完成时，任何未处理的异常都会被捆绑到一个新的 AggregateException 中并抛出此异常，随后的外部异常处理程序可以捕获此异常并对其进行处理。

在下一个练习中，你将看到如何捕获 AggregateException 并使用它来处理任务取消时抛出的 TaskCanceledException 异常。

## 确认取消，并处理 AggregateException 异常

- 1. 在 Visual Studio 中，在设计视图窗口中显示 GraphWindow.xaml 文件。

- 2. 从工具箱中，向窗体添加一个 Label 控件，位于 cancelButton 按钮下方。将 Label 控件的左边缘与 cancelButton 按钮的左边缘对齐。

- 3. 使用属性窗口，将 Label 控件的 Name 属性更改为 status，并删除 Content 属性中的值。

- 4. 返回显示 GraphWindow.xaml.cs 文件的代码和文本编辑器窗口，在 getDataForGraph 方法下方添加以下方法：

```
private bool handleException(Exception e)
{
    if (e is TaskCanceledException)
    {
        plotButton.Dispatcher.Invoke(new Action(() =>
        {
            status.Content = "Tasks Canceled";
        }), DispatcherPriority.ApplicationIdle);
        return true;
    }
    else
    {
        return false;
    }
}
```

此方法检查作为参数传入的 Exception 对象；如果它是 TaskCanceledException 对象，则该方法在窗体上的 status 标签中显示文本 "Tasks Canceled" 并返回 true 以指示已处理该异常；否则，它返回 false。

- 5. 在 getDataForGraph 方法中，修改创建和运行任务的语句，并将 CancellationToken 对象指定为 StartNew 方法的第二个参数，如以下代码中粗体所示：

```
private byte[] getDataForGraph(int dataSize)
{
    byte[] data = new byte[dataSize];
    tokenSource = new CancellationTokenSource();
    CancellationToken token = tokenSource.Token;
    ...
    first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 8,
    token), token);
    second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 8,
    pixelWidth / 4, token), token);
    third = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4,
    pixelWidth * 3 / 8, token), token);
    fourth = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth * 3 / 8,
    pixelWidth / 2, token), token);
    Task.WaitAll(first, second, third, fourth);
    ...
}
```

- 6. 在创建和运行任务的语句周围添加一个 try 块，并等待它们完成。如果等待成功，请使用 Dispatcher.Invoke 方法在窗体上的 status 标签中显示文本 "Tasks Completed"。添加一个处理 AggregateException 异常的 catch 块。在此异常处理程序中，调用 AggregateException 对象的 Handle 方法并传递 handleException 方法的引用。接下来显示的粗体代码突出了你应该进行的更改：

```
private byte[] getDataForGraph(int dataSize)
{
    byte[] data = new byte[dataSize];
    tokenSource = new CancellationTokenSource();
    CancellationToken token = tokenSource.Token;
    try
    {
    first = Task.Factory.StartNew(() => generateGraphData(data, 0, pixelWidth / 8,
    token), token);
    second = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 8,
    pixelWidth / 4, token), token);
    third = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth / 4,
    pixelWidth * 3 / 8, token), token);
    fourth = Task.Factory.StartNew(() => generateGraphData(data, pixelWidth * 3 / 8,
    pixelWidth / 2, token), token);
    Task.WaitAll(first, second, third, fourth);
    plotButton.Dispatcher.Invoke(new Action(() =>
    {
        status.Content = "Tasks Completed";
    }), DispatcherPriority.ApplicationIdle);
    }
    catch (AggregateException ae)
    {
        ae.Handle(handleException);
    }

    String message = String.Format("Status of tasks is {0}, {1}, {2}, {3}",
        first.Status, second.Status, third.Status, fourth.Status);
    MessageBox.Show(message);
    return data;
}
```

- 7. 在 generateDataForGraph 方法中，替换检查 CancellationToken 对象的 IsCancellationRequested 的 if 语句，改为调用 ThrowIfCancellationRequested 方法的代码，如下面粗体所示：

```
private void generateDataForGraph(byte[] data, int partitionStart, int partitionEnd,
    CancellationToken token)
{
    ...
    for (int x = partitionStart; x < partitionEnd; x++)
    {
        ...
        for (double i = -p; i < p; i += 3)
        {
            token.ThrowIfCancellationRequested();
            ...
        }
    }
    ...
}
```

- 8. 在“调试”菜单上，单击“启动但不调试”。

- 9. 在 Graph Demo 窗口中，单击“绘制图形”，并验证每个任务的状态都报告为 RanToCompletion，图表已生成，且状态标签显示消息“Tasks Completed”。

- 10. 再次单击“绘制图形”，然后快速单击“取消”。如果你足够快，一个或多个任务的状态应报告为 Canceled，状态标签应显示文本“Tasks Canceled”，并且图表应带有空洞显示。如果你不够快，请重复此步骤再试一次！

- 11. 关闭 Graph Demo 窗口，并返回到 Visual Studio。

## 将延续与已取消和出错的任务结合使用

如果在任务取消或引发未处理异常时需要执行其他工作，请记住，你可以使用适当的 `TaskContinuationOptions` 值配合 `ContinueWith` 方法。例如，以下代码创建一个运行 `doWork` 方法的任务。如果任务被取消，`ContinueWith` 方法指定应创建另一个任务并运行 `doCancellationWork` 方法。该方法可以执行一些简单的日志记录或清理工作。如果任务未被取消，则延续不会运行。

```
Task task = new Task(doWork);
task.ContinueWith(doCancellationWork, TaskContinuationOptions.OnlyOnCanceled);
task.Start();
...
private void doWork()
{
    // The task runs this code when it is started
}
...
private void doCancellationWork(Task task)
{
    // The task runs this code when doWork completes
    ...
}
```

同样，你可以指定 `TaskContinuationOptions.OnlyOnFaulted` 值，以指定在任务运行的原始方法引发未处理异常时运行的延续。

在本章中，你了解了编写可跨多个处理器和处理器核心扩展的应用程序的重要性。你学习了如何使用任务并行库并行运行操作，以及如何同步并发操作并等待它们完成。你学习了如何使用 `Parallel` 类并行化一些常见的编程构造，并了解了何时不宜并行化代码。你在图形用户界面中共同使用了任务和线程以提高响应能力和吞吐量，并了解了如何以干净且受控的方式取消任务。

- 如果你想继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 28 章。

- 如果你想立即退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到保存对话框，请单击“是”并保存项目。

