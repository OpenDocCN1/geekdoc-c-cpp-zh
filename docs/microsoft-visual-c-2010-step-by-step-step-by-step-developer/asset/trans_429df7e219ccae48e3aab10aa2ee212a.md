

> 注意 窗体上的 IsCaptain 控件是一个 CheckBox 控件，且 IsChecked 属性可为 null，因此你通过检查 Value 属性来确定控件是否被选中。同样，DatePicker 控件的 SelectedDate 属性也可为 null，因此代码使用 Value 属性来检索与成员相关的数据。

- 8. 在“调试”菜单上，单击“启动但不调试”。在“文件”菜单上，单击“新建成员”并添加一些数据。然后，在“文件”菜单上，单击“保存成员详细信息”。在“敲钟者”对话框中，指定默认文件名，然后单击“保存”。

请注意，WPF 窗体现在功能正常——当你单击任何字段或尝试输入数据时，它都会响应。

- 9. 10 秒后，“已保存”消息框将出现，指示数据已保存。单击“确定”，关闭 WPF 窗体，然后返回到 Visual Studio 2010。

## 线程和 BackgroundWorker 类

前面练习中所示的示例创建了一个 Thread 对象，以在新线程上运行方法。另一种方法是创建一个 BackgroundWorker 对象。BackgroundWorker 类位于 System.ComponentModel 命名空间中，并为线程提供了一个包装器。以下代码演示了如何使用 BackgroundWorker 对象运行 saveData 方法。

```
BackgroundWorker workerThread = new BackgroundWorker();
workerThread.DoWork += (x, y) => this.saveData(saveDialog.FileName, member);
workerThread.RunWorkerAsync();
```

你通过订阅 DoWork 事件来指定 BackgroundWorker 对象运行的方法。DoWork 事件要求你提供一个 DoWorkEventHandler 委托（在本示例中指定为 lambda 表达式）。DoWorkEventHandler 委托引用一个接受两个参数的方法：一个 object 参数，指示调用 BackgroundWorker 对象的项；以及一个 DoWorkEventArgs 参数，其中包含传递给 BackgroundWorker 以执行其工作的特定信息。所示示例代码未使用这两个参数。

你通过调用 BackgroundWorker 对象的 RunWorkerAsync 方法来启动线程运行。

对于在后台执行简单操作，Thread 类是理想的选择。然而，在更复杂的场景中，BackgroundWorker 类相对于 Thread 类提供了一些优势。具体来说，它提供了 ProgressChanged 事件，线程可以使用该事件来报告长时间运行任务的进度；还提供了 RunWorkerCompleted 事件，线程可以使用该事件来指示其工作已完成。

有关 BackgroundWorker 类的更多信息，请参阅 Visual Studio 随附的文档。

你通过使用单独的线程来执行长时间运行的操作，并将该线程所需的数据作为参数传递，从而使应用程序更加响应迅速。但是，还有一个最终需要解决的小问题。当用户保存成员的数据时，“已保存”消息框会出现并确认数据已正确保存。最初，当保存操作运行速度快且用户无法同时执行任何其他任务时，这没问题。但是，现在，当用户正在为另一个成员输入数据时，此消息框可能会出现，并且可能会成为一种烦扰，因为消息框会抢占焦点。用户必须先确认消息框，才能继续输入数据，此操作可能会打断用户的注意力，导致输入错误。更好的解决方案是在窗体底部的状态栏中显示消息。这提供了一种不打扰用户的方式，以告知用户保存操作已完成。

但是，这种方法存在一个问题；状态栏是由用户界面线程创建和拥有的控件。后台线程如何访问此控件并显示消息？答案在于 WPF Dispatcher 对象。

你可以使用 Dispatcher 对象请求用户界面线程代表另一个线程运行方法。Dispatcher 对象会将这些请求排队，并在适当的时间点在用户界面线程上运行它们——例如，你可以为请求分配优先级，指示 Dispatcher 对象仅在用户界面线程空闲时运行该请求。你可以通过 WPF 窗体上任何控件（包括窗体本身）的 Dispatcher 属性来访问 Dispatcher 对象。

你通过调用 Invoke 方法向 Dispatcher 对象发送请求。该方法被重载，但所有重载都期望一个 Delegate 对象，该对象封装了对 Dispatcher 对象应运行的方法的引用。

在本章的最后一个练习中，你将使用 Dispatcher 对象修改 BellRingers 应用程序，以在窗体底部的状态栏中显示保存操作的状态。

## 使用 Dispatcher 对象显示状态消息

- 1. 在 Visual Studio 中，在设计视图窗口中显示 MainWindow.xaml 文件。
- 2. 在工具箱中，选择“控件”部分下的 StatusBar 控件，并将其添加到 WPF 窗体底部。
- 3. 在“属性”窗口中，将 StatusBar 控件的属性设置为下表中列出的值。

| 属性 | 值 |
|---|---|
| Name | status |
| Height | 23 |
| HorizontalAlignment | Stretch |
| Margin | 0, 0, 0, 0 |
| Style | {StaticResource bellRingersFontStyle} |
| VerticalAlignment | Bottom |
| Width | Auto |

这些属性会导致状态栏占据窗体底部的一行。

- 4. 清除按钮被状态栏部分遮挡，因此需要移动它。在“属性”窗口中，将清除按钮的 Margin 属性更改为 313,378,0,0。

- 5. 在代码和文本编辑器窗口中显示 MainWindow.xaml.cs 文件。

- 6. 将以下 using 语句添加到文件顶部的列表中：

```
using System.Windows.Threading;
```

- 7. 在 saveData 方法中，将显示消息框的语句替换为此处以粗体显示的代码：

```
private void saveData(string fileName, Member member)
{
    using (StreamWriter writer = new StreamWriter(fileName))
    {
        ...
        Thread.Sleep(10000);
        Action action = new Action(() => {
            status.Items.Add("Member details saved");
        });
        this.Dispatcher.Invoke(action, DispatcherPriority.ApplicationIdle);
    }
}
```

Dispatcher 对象的 Invoke 方法期望以 Delegate 参数形式提供请求，该参数引用要运行的方法。但是，Delegate 是一个抽象类。System 命名空间中的 Action 类是 Delegate 类的具体实现，旨在引用不接受参数且不返回结果的方法。（换句话说，该方法只是执行一个操作。）

![](img/d9ef2aad03011fc9c19e1bfdac39751d_536_0.png)

**注意** 你在第 20 章“使用查询表达式查询内存中数据”中简要接触过的 Func<T> 泛型类型是 Delegate 类的另一种实现。Func<T> 对象引用返回类型 T 对象的方法，如果你需要通过委托调用返回值的方法，则它很有用。

此处所示代码使用 lambda 表达式定义一个匿名方法，在状态栏中显示消息“Member details saved”。StatusBar 对象可以显示多个信息项，要显示某个项，请将其添加到 Items 集合中。

此处所示的 Invoke 方法示例通过使用窗体的 Dispatcher 属性获取对 Dispatcher 对象的引用。传递给 Invoke 方法的第二个参数指定 Dispatcher 对象应分配给请求的优先级。这是 System.Windows.Threading 命名空间中 DispatcherPriority 枚举的一个值。ApplicationIdle 值会导致 Dispatcher 对象在应用程序未执行任何其他工作时运行该请求。

- 8. 在“调试”菜单上，单击“启动但不调试”。当 WPF 窗体出现时，在“文件”菜单上单击“新建成员”并添加一些成员详细信息。然后，在“文件”菜单上单击“保存成员详细信息”。在“敲钟者”对话框中，指定默认文件名，然后单击“保存”。

验证在后台线程运行时，WPF 窗体仍然响应。

- 9. 10 秒后，验证“Member details saved”消息是否出现在窗体底部的状态栏中。

- 10. 关闭 WPF 窗体，然后返回到 Visual Studio 2010。

线程对于保持用户界面的响应能力非常有价值。但是，有时线程很难有效管理；如果你需要在继续进程之前等待一个或多个线程完成，则同步并发操作可能会很困难，而且如果创建太多线程，计算机可能会过载并变慢。.NET Framework 提供了一种称为 Tasks 的线程抽象，你可以使用它以可管理的方式创建和控制线程。你将在第 27 章了解有关 Tasks 的更多信息。

在本章中，你学习了如何创建菜单以使用户能够在应用程序中执行操作，还创建了在用户右键单击控件或窗体时出现的快捷菜单。你学习了如何使用常用对话框类来提示用户输入文件的名称和位置。最后，你了解了 WPF 应用程序使用的线程模型，以及如何使用线程使应用程序更加响应迅速。

- 如果你想继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 24 章。

- 如果你想现在退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果你看到“保存”对话框，请单击“是”并保存项目。

