
```
MessageBox.Show("Caught any other errors")
Finally
    MessageBox.Show(Str(intZ))
End Try
End Sub
```

代码片段来自 ExceptionHandlingSampleCodeForm

与之前一样，你在第一个 Catch 块中捕获除以零错误，并将异常存储在 objA 中，以便以后可以引用其属性。

你抛出一个带有更通用消息（“0 as divisor”）的新异常，该消息更易于解释，并通过使用 Exception 对象的重载构造函数将 objA 作为 InnerException 对象附加来构建堆栈：

```
Throw (New Exception("0 as divisor", objA))
```

你在另一个 Catch 语句中捕获新抛出的异常。请注意，它不捕获特定类型的错误：

```
Catch objB As Exception
```

然后为新异常构建错误消息并在消息框中显示它：

```
Dim sError As String
sError = "My Message : " & objB.Message & vbCrLf & vbCrLf
sError = "Inner Exception Message: " & _
objB.InnerException.Message & vbCrLf & vbCrLf
sError &= "Method Error Occurred: " & objB.TargetSite.Name
MessageBox.Show(sError)
```

代码片段来自 ExceptionHandlingSampleCodeForm

生成的消息框如图 6-3 所示。

![](img/855329d412afe94041d9d66af91073f1_320_0.png)

### 图 6-3

此消息框之后，Finally 子句会显示另一个仅显示 intZ 当前值的消息框，由于除法失败，该值为零。此第二个框也会出现在后续的其他示例中。

## 源和堆栈跟踪

Source 和 StackTrace 属性向用户提供有关错误发生位置的信息。这些补充信息非常宝贵，因为用户可以将其传递给故障排除人员，以帮助更快地解决错误。以下示例使用这两个属性，并显示错误发生时的反馈：

```
Sub HandlerExample()
Dim intX As Integer
Dim intY As Integer
Dim intZ As Integer
intY = 0
intX = 5
' First Required Error Statement.
Try
    ' Cause a "Divide by Zero"
    intZ = CType((intX \ intY), Integer)
    ' Display the error information.
    Catch objA As System.DivideByZeroException
        objB.Source = "HandlerExample"
        MessageBox.Show("Error Occurred: at " & _
            objB.Source & objB.StackTrace)
    Finally
        MessageBox.Show(Str(intZ))
    End Try
End Sub
```

代码片段来自 ExceptionHandlingSampleCodeForm

MessageBox 语句的输出非常详细，提供了错误发生的完整路径和行号，如图 6-4 所示。

请注意，此信息也包含在之前检查过的 ToString 方法中（请参阅图 6-1）。

![](img/855329d412afe94041d9d66af91073f1_321_0.png)

### 图 6-4

## GetBaseException

当你深陷一组抛出的异常中时，GetBaseException 方法非常有用。该方法通过递归检查 InnerException 属性，直到找到一个 InnerException 属性为 null 的异常对象，从而返回源异常。该异常通常是启动一系列意外事件的异常。

在以下代码中，异常链始于除以零错误，这导致异常对象 objA。链随后继续使用在代码中创建的异常对象 objB 和 objC。最后两个异常都是通过使用 Exception 类的构造函数创建的，该构造函数接受新异常的 InnerException 参数。最后，在 objC 上访问 GetBaseException 方法：

```
Sub HandlerExample1()
    Dim intX As Integer
    Dim intY As Integer
    Dim intZ As Integer
    Dim objA As Exception
    Dim objB As Exception
    intX = 5
    intY = 0
    ' First Required Error Statement.
    Try
        ' Cause a "Divide by Zero"
        intZ = CType((intX \ intY), Integer)
        Catch objA As System.DivideByZeroException
            ' Catch the error.
            Try
                Throw (New Exception("0 by divisor", objA))
            Catch objB As Exception
                Try
                    Throw (New Exception("New error", objB))
                Catch objC As Exception
                    MessageBox.Show(objC.GetBaseException.Message)
                End Try
            End Try
        End Try
    Finally
        MessageBox.Show(Str(intZ))
    End Try
End Sub
```

代码片段来自 ExceptionHandlingSampleCodeForm

调用 objC.GetBaseException 将通过 objC 的 InnerException（即 objB）进行回溯，然后通过 objB 的 InnerException（即原始异常 objA）进行回溯。但是，objA 的 InnerException 为 null，因为它是由除以零引起的原始异常。因此，objC.GetBaseException.Message 返回原始 OverflowException 消息的 Message 属性，尽管自原始错误发生以来你已抛出了多个消息：MessageBox.Show(objC.GetBaseException.Message)

换句话说，代码会回溯到作为 objA 捕获的异常，并显示与 objA.Message 属性相同的消息，如图 6-5 所示。

![](img/855329d412afe94041d9d66af91073f1_322_0.png)

### 图 6-5

## HelpLink

HelpLink 属性获取或设置特定 Exception 对象的帮助链接。它可以设置为任何字符串值，但通常设置为 URL。如果在代码中创建自己的异常，你可能希望将 HelpLink 设置为 URL（或 URN），以更详细地描述错误。然后，捕获异常的代码可以转到该链接。你可以使用如下代码创建并抛出自己的自定义应用程序异常：

```
Dim exc As New ApplicationException("A short description of the problem")
exc.HelpLink = "http://mysite.com/somehtmlfile.htm"
Throw exc
```

代码片段来自 ExceptionHandlingSampleCodeForm

在捕获异常时，可以使用 HelpLink 启动查看器，以便用户可以查看有关问题的详细信息。以下示例展示了此操作，使用 Windows 中内置的资源管理器：

```
Sub HandlerExample4()
    Try
        Dim exc As New ApplicationException("A short description of the problem")
        exc.HelpLink = "http://mysite.com/somehtmlfile.htm"
        Throw exc
    ' Catch the error.
    Catch exc As System.Exception
        Shell("explorer.exe " & exc.HelpLink)
    End Try
End Sub
```

代码片段来自 ExceptionHandlingSampleCodeForm

这将启动 Internet Explorer 以显示 URL 指定的页面。CLR 或 .NET Framework 类抛出的大多数异常都具有空白的 HelpLink 属性。只有当你之前自己将其设置为 URL（或其他类型的链接信息）时，才应该依赖使用 HelpLink。

## 与 VB6 风格错误处理的互操作性

由于 Visual Basic 2010 仍然支持 VB 预 .NET 版本中的旧式 On Error 语句，你可能会遇到使用 On Error 而不是结构化异常处理来处理错误的代码。你可以在单个程序中同时使用这两种技术，但不可能在单个例程中同时使用两者。如果尝试在单个例程中同时使用 On Error 和 Try...Catch，将会收到语法错误。

Visual Basic 编译器确实允许两种错误处理技术相互通信。例如，假设你有一个例程使用 Err.Raise 将错误提升到调用代码。还假设调用代码在 Try...Catch 块中进行调用。在这种情况下，Err.Raise 创建的错误将成为调用代码中的异常，并由 Catch 块捕获，就像一个
