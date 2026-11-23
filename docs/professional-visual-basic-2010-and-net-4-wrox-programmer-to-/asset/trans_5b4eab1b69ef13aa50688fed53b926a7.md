

记录器创建被放入队列的消息。最终，监听器接收消息。这可能会立即发生，或者如果两个组件断开连接，可能需要几周时间。最后，处理器执行消息请求的任何操作。自然，这对可使用的组件类型施加了一些限制。例如，你不能有任何输出参数或返回值。如果你有其中任何一个，这些值在操作完成之前无法设置，从而消除了调用异步特性的好处。不过，你可以做一些很酷的事情，将在下一节中探讨。

要运行排队组件示例，你需要 MSMQ，它随 Windows 2000、XP、Vista 和 Windows 7 一起提供。但是，你需要使用“添加 Windows 组件”对话框单独安装它。（在 Windows Vista 和 Windows 7 上，这是控制面板中“程序和功能”项目下的“打开或关闭 Windows 功能”链接。）

## 排队组件示例

此示例创建一个非常简单的日志记录组件，它将字符串作为输入，将其写入顺序文件，并在消息框中输出。为保持示例简单，客户端和服务器位于同一台机器上；在生产场景中，它们将是分开的。在这里使用排队组件的好处是，日志记录不会减慢主进程。

创建一个名为 Queues 的类库项目，并添加对 System.EnterpriseServices 命名空间的引用。你可以删除添加到项目中的默认类。接下来，定义一个接口：

```
Public Interface IReporter
    Sub Log(ByVal message As String)
End Interface
```

请注意，Log 方法遵循前面列出的要求。没有返回值，所有参数均为仅输入。你需要将接口与实现分开，因为实现驻留在服务器上，将位于某个其他机器上。客户端对其实现细节毫不关心；它只需要知道如何与其接口即可。

添加一个名为 Reporter 的新类，该类将实现此接口。与事务性组件一样，你从 ServicedComponent 继承，并实现刚刚定义的接口。但是，请注意 <InterfaceQueuing(1)> 特性，它向组件服务运行时指示该接口可以排队（接口也是如此）：

```
<InterfaceQueuing(Interface:=IReporter)> Public Class Reporter
    Inherits ServicedComponent
    Implements IReporter
```

在日志记录方法中，只需输出一个消息框，打开一个 StreamWriter 组件以追加到日志文件，然后关闭它：

```
Sub Log(ByVal message As String) Implements IReporter.Log
    MsgBox(message)
    Using writer As New System.IO.StreamWriter("c:\account_log", True)
        writer.WriteLine(String.Format("{0}: {1}", _
            DateTime.Now, message))
        writer.Close()
    End Using
End Sub
End Class
```

组件的代码到此为止。要启用排队，请在解决方案资源管理器中单击“显示所有文件”以查看项目的隐藏文件。展开“我的项目”项，然后打开 AssemblyInfo.vb 文件。确保它具有这些特性：

```
'Enterprise Services attributes
<Assembly: EnterpriseServices.ApplicationAccessControl(False,
Authentication:=EnterpriseServices.AuthenticationOption.None)>
<Assembly: EnterpriseServices.ApplicationQueuing(Enabled:=True,
QueueListenerEnabled:=True)>
<Assembly: EnterpriseServices.ApplicationName("WroxQueue")>
```

接下来，确保此组件已正确启用排队。下一行是一行特殊的行，用于通过关闭身份验证来使消息排队在工作组环境中正确工作。如果你不这样做，你需要设置整个域结构并为队列创建特定用户。（在生产场景中，这正是你将使用的内容，因此你需要删除此行。）最后，确保组件作为服务器而不是库运行。这对于事务性组件是可选的，但对于排队组件是强制性的。你很快就会明白原因。此外，向项目添加一个强名称文件，就像你对 Transactions 组件所做的那样。

## 再次谈控制台

是时候构建你的 Queues 组件了。构建完成后，使用 RegSvcs 注册它，就像你对 Transactions 组件所做的那样。查看组件服务控制台以了解运行情况。另外，仔细看看图 D-15。它看起来没问题，但还有另一个控制台需要检查：计算机管理控制台。你可以从系统控制台访问它，也可以右键单击“我的电脑”图标并从菜单中选择“管理”。相关部分位于底部。打开“服务和应用程序”以找到它。组件服务为我们设置了一些队列。有五个队列馈送到主队列，因此基础架构已准备就绪。请记住，在生产场景中，所有这些都将在服务器机器上运行，而不是客户端。

![](img/855329d412afe94041d9d66af91073f1_1243_0.png)

图 D-15

## 构建客户端

问题是，你在此项目中编写的所有代码都是构建在 MSMQ 基础架构之上的，而这不可避免地是一个 COM 基础架构。更糟糕的是，当前任务涉及将 COM 对象封送到适合插入排队消息的流中。就本次讨论而言，请将封送视为智能地序列化接口上方法调用的内容。你这样做是为了使它们可以在另一端反序列化，并转换为对接口远程实现中同一方法的成功调用。你通过构建一个 moniker 来让 COM 为我们完成此操作，moniker 基本上是一个智能名称。

![](img/855329d412afe94041d9d66af91073f1_1244_0.png)

图 D-16

首先创建一个名为 TestReporter 的 Windows 应用程序项目。以通常的方式添加对 Reporter 组件的引用。图 D-16 显示了窗体。

文本框名为 MessageField，按钮名为 SendButton。以下是代码：

```
Imports System.Runtime.InteropServices
Public Class MainForm
Inherits System.Windows.Forms.Form
Private Sub SendButton_Click(ByVal sender As System.Object, _
ByVal e As System.EventArgs) _
Handles SendButton.Click
```

来自 TestReporter 的代码片段

以下是关键部分。请注意对接口的引用以及对象的实例化方式：

```
Dim logger As Queues.IReporter
Try
logger = _
CType(Marshal.BindToMoniker("queue:/new:Queues.Reporter"), _
Queues.IReporter)
```

来自 TestReporter 的代码片段

创建对象后，你可以进行排队调用：

logger.Log(Me.MessageField.Text)

最后，释放对底层 COM 对象的引用：

```
Marshal.ReleaseComObject(logger)
MessageBox.Show("Message sent")
Catch ex As Exception
MessageBox.Show(ex.Message, "Error sending message")
End Try
```

来自 TestReporter 的代码片段

这不太优雅，但你只需做一次即可重复使用。

## 排队调用

现在尝试使用此应用程序将消息放入队列（参见图 D-17）。运行客户端应用程序并输入合适的消息，例如“你好，大家。”

![](img/855329d412afe94041d9d66af91073f1_1245_0.png)

图 D-17

你已创建一条消息，因此它代表该调用。如果你能读取该消息，你会看到之前输入的消息嵌入在其中的某个位置。（不幸的是，控制台只允许你检查消息的开头，但你应该能看到其中的组件名称。）你为什么应该能查看消息呢？好吧，请记住，组件必须在此服务中作为服务器运行。这就是原因。服务器必须始终运行，为传入队列提供服务。因此，返回到组件服务控制台，右键单击 WroxQueue，从菜单中选择“启动”，然后就可以了。你瞧，消息框出现了（参见图 D-18）。

![](img/855329d412afe94041d9d66af91073f1_1245_1.png)

图 D-18

消息已送达后，返回到组件服务控制台。右键单击消息队列并选择“刷新”可确认消息确实已从队列中删除。查看 account.log 并注意它也已更新。运行应用程序会导致消息框立即弹出，因为服务器现在正在运行并响应进入队列的消息。

## 带排队组件的事务

为什么要你将该文件命名为 account.log？MSMQ 就像 SQL Server 一样，是一个资源管理器，可以参与事务。起初这可能看起来有点反直觉，因为像 MSMQ 这样异步的东西怎么可能与事务有关呢？关键在于它是可靠的。你放入队列中的任何内容都保证会从另一端出来。如果你将事务推进到消息安全地进入队列的那一点，你肯定就有可以参与的东西。队列另一端发生的事情是一个完全独立的事务。当然，如果那里出了问题，你可能需要考虑设置一个向相反方向返回的补偿事务，以触发某种回滚。

