

```vb
Dim message As Message = Nothing
Try
    message = formatter.Deserialize(_stream)
Catch
End Try

If message Is Nothing Then
    Exit Do
End If

' Show it...
ShowMessage(message)
Loop
End Sub
```

你如何实际关闭套接字？你需要调整窗体本身的 Dispose 方法（你可以在文件的 Windows 生成的代码部分中找到此方法），如果你有一个 _socket 对象，则关闭它：

```vb
<System.Diagnostics.DebuggerNonUserCode()> _
Protected Overrides Sub Dispose(ByVal disposing As Boolean)
    Try
        If disposing AndAlso components IsNot Nothing Then
            components.Dispose()
        End If

        ' Close the socket...
        If Not _socket Is Nothing Then
            _socket.Close()
            _socket = Nothing
        End If
    Finally
        MyBase.Dispose(disposing)
    End Try
End Sub
```

现在你将能够开始对话；如果其中一个窗口关闭，<断开连接> 将出现在另一个窗口中，如图 29-8 所示。在后台，四个线程（每个窗口一个发送线程和一个接收线程）将正常停止。

即使关闭所有窗口，应用程序本身仍然无法正常关闭，因为你需要在 ConnectForm 关闭时停止 Listener。为此，请使 listener 实现 IDisposable：

```vb
Public Class Listener
    Implements IDisposable

    Public Sub Dispose() Implements System.IDisposable.Dispose
        ' Stop it...
        Finalize()
        SuppressFinalize(Me)
    End Sub

    Protected Overrides Sub Finalize()
        ' Stop the listener...
        If Not _listener Is Nothing Then
            _listener.Stop()
            _listener = Nothing
        End If

        ' Stop the thread...
        If Not _thread Is Nothing Then
```

![](img/855329d412afe94041d9d66af91073f1_1018_0.png)

```vb
            thread.Join()
        End If
        thread = Nothing
    End Sub
    ' Call up...
    MyBase.Finalize()
End Sub
```

现在剩下的就是从 ConnectForm 内部调用 Dispose。一个好的位置是在 Closed 事件处理程序中：

```vb
Private Sub ConnectForm_FormClosed(ByVal sender As Object, _
ByVal e As System.Windows.Forms.FormClosedEventArgs) _
Handles Me.FormClosed
If Not _listener Is Nothing Then
_listener.Dispose()
_listener = Nothing
End If
End Sub
```

重新编译代码后，应用程序即可关闭。

## 在应用程序中使用 Internet Explorer

现代应用程序的一个常见要求是显示 HTML 文件以及 Internet 应用程序中常用的其他文件。尽管 .NET Framework 对常见图像格式（如 GIF、JPEG 和 PNG）提供了相当大的支持，但在 .NET Framework 1.0 和 1.1 版本中，处理 HTML 曾经稍微棘手一些。随着 .NET Framework 2.0 中包含 WebBrowser 控件，生活变得容易多了。

你不想自己编写 HTML 解析器，因此在大多数情况下，使用此控件显示 HTML 页面是你唯一的选择。Microsoft 的 Internet Explorer 被实现为一个独立组件，包含解析器和呈现器，全部封装在一个整洁的 COM 对象中。WebBrowser 控件“简单地”包装了这个 COM 对象。没有什么能阻止你在自己的应用程序中直接使用这个 COM 对象，但使用较新的控件在应用程序中托管 Web 页面要容易得多。

是的，一个 COM 对象。考虑到编写 HTML 解析器极其困难，编写呈现器也极其困难，很容易得出结论：在 .NET 应用程序中通过互操作获取 Internet Explorer 比让 Microsoft 专门为 .NET 重写一个托管版本要容易得多。也许我们最终会看到“Internet Explorer .NET”，但目前你必须使用互操作。

## Windows Forms 和 HTML —— 没问题！

这些部分演示了如何构建一个迷你浏览器应用程序。有时你可能希望在不向用户提供 UI 小部件（例如工具栏或输入自己 URL 的功能）的情况下显示 HTML 页面。你可能还想以一种非传统的方式使用该控件。例如，使用 WebBrowser 控件，你可以检索 Web 页面，然后打印结果，而无需显示内容。

## 在 Windows 应用程序中允许简单的 Web 浏览

第一步是创建一个名为 myBrowser 的新 Windows 窗体应用程序项目。在默认窗体上，将名称更改为 MainForm，放置一个 TextBox 控件（名为 AddressField）和一个 WebBrowser 控件（名为 TheBrowser），如图 29-9 所示。

![](img/855329d412afe94041d9d66af91073f1_1020_0.png)

图 29-9

其想法是，当最终用户按下 Enter（或 Return）键时，文本框中输入的 URL 将是要在 WebBrowser 控件中检索和显示的 HTML 页面。要完成此任务，请对窗体使用以下代码：

```vb
Public Class MainForm
    Private Sub AddressField_KeyPress(ByVal sender As Object,
        ByVal e As System.Windows.Forms.KeyPressEventArgs) Handles AddressField.KeyPress
        If e.KeyChar = Chr(13) Then
            WebBrowser1.Navigate(AddressField.Text)
        End If
    End Sub
End Class
```

> 来自 MyBrowser 的代码片段

对于这个简单示例，你检查 AddressField TextBox 控件中的按键，如果按键是特定按键——即 Enter 键——则使用 WebBrowser 控件的 Navigate 方法导航到请求的页面。Navigate 方法可以接受一个 String 值，表示要检索的 Web 页面的位置。图 29-10 所示的示例显示了 Wrox 网站。

![](img/855329d412afe94041d9d66af91073f1_1020_1.png)

图 29-10

## 从 Windows 应用程序启动 Internet Explorer

有时，目标不是在应用程序内托管浏览器，而是允许用户在典型的 Web 浏览器中找到网站。作为此任务的示例，向 MyBrowser 窗体添加一个 LinkLabel 控件（名为 JumpLink）。例如，你可以有一个带有 LinkLabel 控件的窗体，上面仅写着“访问您的公司网站！”

放置此控件后，使用以下代码在独立浏览器中启动公司网站，而不是直接在应用程序窗体中启动：

```vb
Public Class MainForm
    Private Sub JumpLink_LinkClicked(ByVal sender As System.Object, _
        ByVal e As System.Windows.Forms.LinkLabelLinkClickedEventArgs) Handles _
        LinkLabel1.LinkClicked
        Dim wv As New WebBrowser
        wb.Navigate("http://www.wrox.com", True)
    End Sub
End Class
```

在此示例中，当用户单击 LinkLabel 控件时，将创建 WebBrowser 类的新实例。然后，使用 WebBrowser 控件的 Navigate 方法，代码指定 Web 页面的位置，以及一个布尔值，该值指定是应在 Windows 窗体应用程序内（False 值）还是从独立浏览器内（True 值）打开此终结点。默认情况下，此值设置为 False。使用前面的结构，当用户单击 Windows 应用程序中找到的链接时，将实例化一个浏览器实例并立即启动 Wrox 网站。

## 更新 URL 和页面标题

请注意，在使用 WebBrowser 控件直接位于窗体中的 MyBrowser 示例时，单击链接时，AddressField 控件中的文本不会更新。你可以通过监听来自 WebBrowser 控件的事件并向控件添加处理程序来修复此问题。

使用 HTML 页面的标题更新窗体标题很容易。创建 DocumentTitleChanged 事件并更新窗体的 Text 属性：

```vb
Private Sub TheBrowser_DocumentTitleChanged(ByVal sender As Object, _
    ByVal e As System.EventArgs) Handles TheBrowser.DocumentTitleChanged
    Me.Text = TheBrowser.DocumentTitle.ToString()
End Sub
```

在这种情况下，当 WebBrowser 控件注意到页面标题已更改（由于更改了正在查看的页面）时，DocumentTitleChanged 事件将触发。在这种情况下，你使用 WebBrowser 控件的 DocumentTitle 属性将窗体的 Text 属性（其标题）更改为正在查看的页面的标题。

接下来，根据正在查看的页面的完整 URL 更新窗体文本框中出现的文本字符串。为此，可以使用 WebBrowser 控件的 Navigated 事件：

```vb
Private Sub TheBrowser_Navigated(ByVal sender As Object, _
    ByVal e As System.Windows.Forms.WebBrowserNavigatedEventArgs) Handles _
    TheBrowser.Navigated
    AddressField.Text = TheBrowser.Url.ToString()
End Sub
```

在这种情况下，当请求的页面在 WebBrowser 控件中下载完成时，将触发 Navigated 事件。你只需将 AddressField 控件的 Text 值更新为页面的 URL。这

