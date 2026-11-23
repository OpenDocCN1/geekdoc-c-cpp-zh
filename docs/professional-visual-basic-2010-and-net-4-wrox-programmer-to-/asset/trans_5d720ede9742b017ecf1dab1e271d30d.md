

```
Catch excGeneric As Exception
    ' You'll get here when any exception is thrown and not caught in
    ' a previous Catch block.
    MessageBox.Show("Calculation failed - generic exception caught")
    Throw excGeneric
Finally
    ' Code in the Finally block will always run, even if
    ' an exception was thrown in a Catch block.
    MessageBox.Show("You always get here, with or without an error")
End Try
End Function
```

代码片段来自 ExceptionHandlingSampleCodeForm

此代码可从按钮调用，其调用 GetAverage3 的代码类似。只需将被调用的函数名称更改为 GetAverage4。

此技术特别适合处理在属性过程中检测到的问题。属性 Set 逻辑通常包括检查，以确保即将为属性分配有效值。如果不是，则抛出新的 ArgumentException（而非分配属性值）是向调用代码通知问题的好方法。

## Exit Try 语句

Exit Try 语句会在特定情况下跳出 Try 或 Catch 块，并继续执行 Finally 块。在以下示例中，如果 items 的值为 0，则退出 Catch 块，因为您知道错误是由该问题引起的：

```
Private Function GetAverage5(Items As Integer, total As Integer) As Single
    ' Code that might throw an exception is wrapped in a Try block.
    Try
        Dim sngAverage As Single
        ' This will cause an exception to be thrown.
        sngAverage = CSng(total / Items)
        ' This only executes if the line above generated no error.
        MessageBox.Show("Calculation successful")
        Return sngAverage
    Catch excDivideByZero As DivideByZeroException
        ' You get here with an DivideByZeroException in the Try block.
        If Items = 0 Then
            Return 0
        End If
    Else
        MessageBox.Show("Error not caused by Items.")
    End If
    MessageBox.Show("More logic after the thrown - never executed")
    End Try
    Catch excGeneric As Exception
        ' You'll get here when any exception is thrown and not caught in
        ' a previous Catch block.
        MessageBox.Show("Calculation failed - generic exception caught")
        Throw excGeneric
    Finally
        ' Code in the Finally block will always run, even if
        ' an exception was thrown in a Catch block.
        MessageBox.Show("You always get here, with or without an error")
    End Try
End Function
```

代码片段来自 ExceptionHandlingSampleCodeForm

在第一个 Catch 块中，您插入了一个 If 块，以便在满足特定条件时退出该块（在此例中，如果溢出异常是因为 Items 的值为 0 而引起的）。Exit Try 会立即转到 Finally 块并在那里完成处理：

```
If items = 0 Then
    Return 0
Exit Try
Else
    MessageBox.Show("Error not caused by Items")
End If
```

现在，如果溢出异常是由除以零以外的原因引起的，您将看到显示“错误不是由 items 引起。”的消息框。

## 嵌套 Try 结构

有时，Try 块中的特定行可能需要特殊的异常处理。此外，Try 结构的 Catch 部分中可能发生错误，从而引发进一步的异常。对于这两种情况，都可以使用嵌套 Try 结构。您可以修改“Throw 关键字”部分下的示例，以演示以下代码：

```
Private Function GetAverage(Items As Integer, iTotal As Integer) As Single
    ' Code that might throw an exception is wrapped in a Try block.
    Try
        Dim sngAverage As Single
        ' Do something for performance testing...
        Try
            LogEvent("GetAverage")
            Catch ex As Exception
                MessageBox.Show("Logging function unavailable")
            End Try
        ' This will cause an exception to be thrown.
        sngAverage = CSng(iTotal \ Items)
        ' This only executes if the line above generated no error.
        MessageBox.Show("Calculation successful")
        Return sngAverage
    Catch ex As DivideByZeroException
        ' You'll get here with a DivideByZeroException in the Try block.
        MessageBox.Show("Error not divide by 0!")
        Throw ex
        ' Throw ex logic after the thrown - never executed
        MessageBox.Show("After Throw")
    Catch ex As Exception
        ' You'll get here when any exception is thrown and not caught in
        ' a previous Catch block.
        MessageBox.Show("Calculation failed - generic exception caught")
        Throw ex
    Finally
        ' Code in the Finally block will always run, even if
        ' an exception was thrown in a Catch block.
        MessageBox.Show("You always get here, with or without an error")
    End Try
End Function
```

在前面的示例中，您假设存在一个用于记录事件的函数。此函数通常位于公共库中，并可能以各种方式记录事件。您将在本章后面详细了解记录异常，但简单的 LogEvent 函数可能如下所示：

```
Public Sub LogEvent(ByVal sEvent As String)
    FileOpen(1, "logfile.txt", OpenMode.Append)
    PrintLine(1, DateTime.Now & " -- " & sEvent & vbCrLf)
    FileClose(1)
End Sub
```

代码片段来自 ExceptionHandlingSampleCodeForm

在此情况下，您不希望记录事件时出现的问题（例如“磁盘已满”错误）导致例程崩溃。GetAverage6 函数的代码会触发一个消息框，以指示记录函数出现问题。

Catch 块可以为空。在这种情况下，异常将被忽略。但是，执行不会从生成错误的行之后的下一行继续，而是会转到 Finally 块，或者如果不存在 Finally 块，则转到 End Try 之后的行。

## 使用异常属性

前面的示例在消息框中显示了硬编码消息，这显然不是生产应用程序的好技术。相反，描述异常的消息框或日志条目应尽可能提供有关问题的信息。为此，可以使用异常的各种属性。

获取异常信息最粗暴的方法是使用异常的 ToString 方法。假设您修改之前的 GetAverage2 示例，以更改显示的异常信息，如下所示：

```
Private Function GetAverage2(ByVal iItems As Integer, ByVal iTotal As Integer) _
    As Single
    ' Code that might throw an exception is wrapped in a Try block.
    Try
        Dim sngAverage As Single
        ' This will cause an exception to be thrown.
        sngAverage = CSng(iTotal \ iItems)
        ' This only executes if the line above generates no error.
        MessageBox.Show("Calculation successful")
        Return sngAverage
    Catch excDivideByZero As DivideByZeroException
        ' You'll get here with a DivideByZeroException in the Try block.
        MessageBox.Show(excDivideByZero.ToString)
        Throw excDivideByZero
    Catch excGeneric As Exception
        ' You'll get here when any exception is thrown and not caught in
        ' a previous Catch block.
        MessageBox.Show("Calculation failed - generic exception caught")
        Throw excGeneric
    Finally
        ' Code in the Finally block will always run, even if
        ' an exception was thrown in a Catch block.
        MessageBox.Show("You always get here, with or without an error")
    End Try
End Function
```

代码片段来自 ExceptionHandlingSampleCodeForm

当以 iItems = 0 访问该函数时，将显示类似图 6-1 中所示的消息框。

## Message 属性

图 6-1 中显示的消息对开发人员很有帮助，因为它包含大量信息，但通常不是您希望用户看到的内容。相反，用户通常需要看到问题的简短描述，而这由 Message 属性提供。

如果将前面的代码更改为使用 Message 属性而不是 ToString，则消息框将提供类似图 6-2 中所示的内容。

![](img/855329d412afe94041d9d66af91073f1_319_0.png)

![](img/855329d412afe94041d9d66af91073f1_319_1.png)

## InnerException 和 TargetSite 属性

InnerException 属性用于存储异常跟踪。当发生多个异常时，这非常有用。异常发生并创建导致进一步异常引发的情况是很常见的。当异常按顺序发生时，您可以选择使用 Exception 对象的 InnerException 属性将它们堆栈以供日后参考。每个异常加入堆栈时，之前的 Exception 对象将成为堆栈中的内部异常。

为简单起见，您将启动一个新代码示例，仅包含一个生成自定义异常的子例程。您将包含代码，以使用 Throw 方法将对 InnerException 对象的引用添加到您正在生成的异常中。

此示例还包含一个消息框，以显示异常的 TargetSite 属性中存储的内容。如结果所示，TargetSite 将包含生成异常的例程名称——在此例中为 HandlerExample。以下是代码：

```
Sub HandlerExample()
    Dim intX As Integer
    Dim intY As Integer
    Dim intZ As Integer
    intX = 0
    intY = 5
    ' First Required Error Statement.
    Try
        ' Cause a divide by zero.
        intZ = CType(intX / intY, Integer)
    ' Catch the error.
    Catch objJA As System.DivideByZeroException
        Try
            Throw (New Exception("0 as divisor", objJA))
        Catch objJB As Exception
            Dim strErr As String
            strErr = "My Message: " & objJB.Message & vbCrLf & vbCrLf
            strErr &= "Inner Exception Message: " & _
                objJB.InnerException.Message & vbCrLf & vbCrLf
            strErr &= "Method Error Occurred: " & objJB.TargetSite.Name
            MessageBox.Show(strErr)
        End Try
    End Try
End Sub
```

