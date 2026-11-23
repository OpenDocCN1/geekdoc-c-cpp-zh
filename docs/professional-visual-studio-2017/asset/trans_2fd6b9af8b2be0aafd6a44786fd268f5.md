

```csharp
private void btn_Click(object sender, EventArgs e)
{
    this.messageQueue1.Send(this.textBox1.Text);
}
private void MonitorMessageQueue()
{
    var m = default(System.Messaging.Message);
    while (true)
    {
        try
        {
            m = this.messageQueue1.Receive(new TimeSpan(0, 0, 0, 0, 50));
            this.ReceiveMessage((string)m.Body);
        }
        catch (System.Messaging.MessageQueueException ex)
        {
            if (!(ex.MessageQueueErrorCode == System.Messaging.MessageQueueErrorCode.IOTimeout))
            {
                throw ex;
            }
        }
        System.Threading.Thread.Sleep(10000);
    }
}
private delegate void MessageDel(string msg);
private void ReceiveMessage(string msg)
{
    if (this.InvokeRequired)
    {
        this.BeginInvoke(new MessageDel(ReceiveMessage), msg);
        return;
    }
    this.textBox2.Text = msg;
}
```

VB

```csharp
Private Sub Form_Load(ByVal sender As Object, ByVal e As System.EventArgs) _ Handles Me.Load
Dim monitorThread As New Threading.Thread(AddressOf MonitorMessageQueue)
monitorThread.IsBackground = True
monitorThread.Start()
End Sub
```

```csharp
Private Sub btn_Click(ByVal sender As System.Object, ByVal e As System.EventArgs) _ Handles Button1.Click
Me.MessageQueue1.Send(Me.TextBox1.Text)
End Sub
```

```csharp
Private Sub MonitorMessageQueue()
Dim m As Messaging.Message
While True
Try
m = Me.MessageQueue1.Receive(New TimeSpan(0, 0, 0, 0, 50))
Me.ReceiveMessage(m.Body)
Catch ex As Messaging.MessageQueueException
If Not ex.MessageQueueErrorCode = Messaging.MessageQueueErrorCode.IOTimeout Then
Throw ex
End If
End Try
Threading.Thread.Sleep(10000)
End While
End Sub
```

```csharp
Private Delegate Sub MessageDel(ByVal msg As String)
Private Sub ReceiveMessage(ByVal msg As String)
If Me.InvokeRequired Then
Me.BeginInvoke(New MessageDel(AddressOf ReceiveMessage), msg)
Return
End If
Me.TextBox2.Text = msg
End Sub
```

请注意，在此代码片段中，后台线程从未被显式关闭。由于该线程的 IsBackground 属性设置为 True，因此当应用程序退出时，它会自动终止。与前一个示例一样，由于消息处理是在后台线程中执行的，因此在使用 BeginInvoke 方法更新用户界面时，您需要切换线程。将所有这些整合在一起，您将得到一个如图 9-5 所示的窗体。

当消息发送到消息队列时，它们会出现在服务资源管理器中的相应队列下。单击消息将在属性窗口中显示其内容。

## 性能计数器

开发人员在构建应用程序时最容易忽略的事情之一，就是如何维护和管理该应用程序。例如，假设一个应用程序一年前安装，一直运行正常，没有任何问题。突然之间，请求开始花费不可接受的时间。很明显，应用程序的行为不正确，但无法确定其行为异常的原因。识别性能问题所在（或在问题出现之前发现它们）的一种策略是使用性能计数器。Windows 拥有许多内置性能计数器，可用于监视操作系统活动，大量第三方软件也会安装性能计数器，以便管理员识别任何异常行为。

服务资源管理器树中的性能计数器节点（如图 9-6 所示展开）具有两个主要功能。首先，它使您能够查看和检索当前安装的计数器的信息。您还可以创建新的性能计数器，以及编辑或删除现有计数器。在性能计数器节点下是类别列表，而在类别下是计数器列表。

![](img/4b094f2fedf2a850ca45ab75a3c83389_326_0.png)

### 图 9-6

要编辑类别或计数器，请从类别的右键上下文菜单中选择“编辑类别”。要添加新类别及其关联计数器，请右键单击性能计数器节点，并从上下文菜单中选择“创建新类别”。这两项操作都使用图 9-7 所示的对话框。在此，已创建一个新的性能计数器类别，用于跟踪窗体的打开和关闭事件。

![](img/4b094f2fedf2a850ca45ab75a3c83389_327_0.png)

### 图 9-7

> 注意
> 编辑类别的功能仅限于您创建的类别。

性能计数器部分的第二个功能是为您提供一种通过代码访问性能计数器的简便方法。通过将性能计数器类别拖动到窗体上，您可以获得读取和写入该性能计数器的功能。要继续本章的示例，请将新的 My Application 性能计数器（Form Open 和 Form Closed）拖动到新的 Windows 窗体上。还要添加几个文本框和一个按钮，以便您可以显示性能计数器值。最后，重命名性能计数器，使其具有友好的名称。这将使您得到一个类似于图 9-8 所示的窗体。

![](img/4b094f2fedf2a850ca45ab75a3c83389_328_0.png)

### 图 9-8

在所选性能计数器的属性中，您可以看到适当的计数器（在此例中为 Form Open）已从 My Application 类别中选定。还有一个 MachineName 属性，即您正在从中检索计数器信息的计算机，以及一个 ReadOnly 属性，如果要更新计数器，则需要将其设置为 False。（默认情况下，ReadOnly 属性设置为 True。）要完成此窗体，请将以下代码添加到“检索计数器”按钮的单击事件处理程序中：

```csharp
this.textBox1.Text = this.perfFormOpen.RawValue.ToString();
this.textBox2.Text = this.perfFormClose.RawValue.ToString();
```

VB

```csharp
Me.textBox1.Text = Me.perfFormOpen.RawValue
Me.textBox2.Text = Me.perfFormClose.RawValue
```

您还需要向应用程序添加代码以更新性能计数器。例如，您可能在窗体加载事件处理程序中有以下代码：

```csharp
this.perfFormOpen.Increment();
```

VB

```csharp
Me.perfFormOpen.Increment()
```

当您将性能计数器拖动到窗体上时，您可能注意到性能计数器组件上有一个智能标签（当选中控件时出现在右上角附近的小箭头），其中包含单个项“添加安装程序”。选中组件时，您可以在属性窗口底部注意到相同的操作。在任一位置单击此操作，都会向您的解决方案添加一个安装程序类，该类可用于作为安装过程的一部分安装性能计数器。当然，要调用此安装程序，其所属的程序集必须作为部署项目的自定义操作添加。

要创建多个性能计数器，您只需选择每个其他性能计数器并单击“添加安装程序”。Visual Studio 2017 会将您带回最初创建的安装程序，并自动将第二个计数器添加到 PerformanceCounterInstaller 组件的 CountersCollectionData 集合中，如图 9-9 所示。

![](img/4b094f2fedf2a850ca45ab75a3c83389_330_0.png)

### 图 9-9

您还可以通过将其他 `PerformanceCounterInstaller` 组件添加到设计图面，在其他类别中添加计数器。现在，您已准备好部署应用程序，并知道可以使用 PerfMon 之类的工具来监视应用程序的行为。

## 服务

服务节点（如图 9-10 所示展开）显示计算机的已注册服务。每个服务关联的图标指示该服务的状态。可能的状态为已停止、运行中或已暂停。这些图标类似于 DVD 播放器上的图标：三角形表示运行中，正方形表示已停止，两个矩形表示已暂停。选择服务将在属性窗口中显示有关该服务的其他信息，例如其他服务依赖项。

