

```vba
Private Sub Worksheet_Change(ByVal Target As Range)
MsgBox "Range " & Target.Address & " was changed"
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_388_0.png)

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_388_1.png)

图 12.19 worksheet_Change 事件处理程序示例。

```vba
Private Sub Worksheet_Change(ByVal Target As Range)
Dim CheckRange As Range
Set CheckRange = Range("InputCells")
If Not Intersect(CheckRange, Target) Is Nothing Then
MsgBox "an input cell was changed"
End If
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_388_2.png)

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_388_3.png)

图 12.20 限定特定单元格的 worksheet_Change 事件处理程序。

使用这些事件处理程序，你可以观察到有一些对我们来说是新的命令语法。这引发了一个问题：如果我们遇到与这里所示示例不同的情况，该如何找到这些语法。由于我们的覆盖并不全面，这是一个两难困境。解决这个问题的一个好方法是在互联网上查找示例或使用一本好的参考书。后者的一个例子是 Alexander 和 Kusleika (2019) 的书，或这些作者或 Walkenbach 的早期版本，选择与你的 Excel 版本匹配的版本。

为结束本节，我们要介绍三个专用事件处理程序。第一个是 OnTime，它在模块中编写，既不在 Sub 或 Function 内，也不在与 Microsoft Excel 对象关联的代码中。它指定在一天中的特定时间发生的事件。该事件会导致过程执行。以下是 8 点整的示例语法。

```
Application.OnTime TimeValue("08:00:00"), "myProcedure"
```

该语句将与以下 Sub 配合使用：

```
Sub MyProcedure()
MsgBox "Morning coffee over. Time to get to work!"
End Sub
```

顺便提一下，VBA 中还有一个继承自早期 BASIC 语言版本的命令，即 Timer 函数，它返回自当天午夜以来的秒数。这可以用于在给定的时间间隔执行任务。

图 12.21 说明了 Timer 的一个简单用法。这里，初始时间 InitTime 从 Timer 设置，间隔 DelTime 设置为五秒。未来时间 NewTime 设置为初始时间加上间隔。在 Do 循环中，Timer 与 NewTime 进行比较，直到它等于或超过 NewTime。当发生这种情况时，循环退出并显示消息框。显示了一个示例结果，你可以看到间隔精确到 1/100 秒为五秒。

```
Option Explicit
Sub TimerTest()
Dim DelTime, InitTime, NewTime
DelTime = TimeValue("00:00:05")
InitTime = Timer
NewTime = InitTime + DelTime
Do
If Timer > NewTime Then Exit Do
Loop
MsgBox InitTime & vbCrLf & NewTime
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_389_0.png)

图 12.21 Timer 命令的使用。

当图 12.21 中的 Sub 正在执行时，你无法在电子表格或 VBE 中进行其他工作。对代码的修改提供了一种结构，用于以五秒间隔定时执行名为 TaskSub 的 Sub。

```
Sub TimerTest()
Dim DelTime, InitTime, NewTime
DelTime = 5
InitTime = Timer
NewTime = InitTime + DelTime
Do
  If Timer >= NewTime Then
    NewTime = NewTime + DelTime
    Call TaskSub()
  End If
Loop
End Sub
```

这段代码形成一个无限循环，直到用户中止执行才会退出。这种结构的一个可能用途是定时获取 Excel 外部的信息，例如从进程或实验中获取实时数据。

OnKey 命令也在模块中编程。它可用于响应按键或按键组合来设置过程的执行。该命令的语法是

```
Application.OnKey "keycode", "key procedure"
```

要取消事件响应

```
Application.OnKey "(keycode)"
```

不指定过程。按键代码有很多。几个示例是

- "A" A 键
- "+A" Shift-A 键组合
- "^A" Ctrl-A 键组合
- "%A" Alt-A 键组合
- "{ESC}" Esc 键
- "{F12}" F12 键

键过程必须用引号括起来。更多信息可从 VBA 帮助中获取。

我们在 12.3 节的 InputBox 方法示例中已经使用了 On Error 命令。它可以放在任何 VBA 过程中，并在发生错误时响应。有两种常见的实现方式。

```
On Error Resume Next
```

该语句导致 VBA 忽略错误条件并在下一行代码上继续执行。它用于预期并需要忽略错误的特殊情况。其使用存在一定风险，因此不应随意使用。

第二种实现方式是我们已经见过的。

```
On Error GoTo Time_label
```

这是我们少数考虑使用旧 BASIC Goto 语句的情况之一。它标识一段代码，当过程中的任何点发生错误条件时，该代码将执行。

事件处理程序最常见的用途可能是在应用程序的用户窗体开发中。这将在下一节中讨论。

## 12.5 用户窗体

用户窗体是 VBA 中用于创建用户界面的主要功能。它们比消息框和输入框更灵活、功能更强大。随之而来的复杂性也随之增加。我们将通过工程和科学计算中典型的示例来介绍用户窗体。它们具有更通用性质的广泛应用，其他示例可以在参考文献中找到，例如 Alexander 和 Kusleika (2019)。

工程应用中一个或多个用户窗体的典型功能是为 VBA 程序建立选择并设置参数值，导致代码执行，并在消息框、电子表格上的表格和图表或用户窗体本身上显示结果。图 12.22 显示了典型用户窗体的示意图。用户窗体本身是一个对象，放置在其上的所有元素都是对象。每个对象都有大量属性，这些属性在 VBE 的属性窗口中显示和调整。

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_391_0.png)

图 12.22 典型用户窗体示意图。

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_392_0.png)

图 12.23 两个用户窗体的顺序排列。

事件处理程序 VBA 代码通常与命令按钮关联以响应其选择/单击，但也可以与任何对象的更改关联。可以调整用户窗体的大小以容纳更多或更少的对象，但必须运用一些判断力来使布局吸引人且用户易于管理。如果放置了太多对象，这一点尤其正确。

随着应用程序变得庞大，它们需要不止一个用户窗体。图 12.23 显示了两个用户窗体的顺序排列。一个窗体上的命令按钮单击会启动一个事件处理程序，激活第二个用户窗体并通常停用第一个。我们必须面对和克服的挑战是，第一个用户窗体相关的信息通常在第二个中需要。同样，运用判断力，大多数应用程序涉及几个用户窗体，但不会因太多而不堪重负。

作为单用户窗体应用程序的第一个简单示例，我们将考虑温度从一个刻度到另一个刻度的转换，包括 °C、°F、K 和 °R。我们想要实现的关系总结如下

```
°F = 1.8°C + 32   K = °C + 273.15   °R = °F + 459.67
```

加上相应的派生关系，例如 °R = 1.8K。用户窗体布局设计如图 12.24 所示。

这个用户窗体有许多替代设计。一种方法是删除“转换”按钮，并设置一个始终显示转换值的输出文本框。你会注意到，我们已将选项按钮设置为显示 °C 到 °F 的转换作为默认布局。另一种方法也是可能的。我们使用这种设计的原因之一是，它引入了本章后面将在更复杂的应用程序中使用的元素。

接下来，我们进入设计实施阶段。顺便指出，在实施之前先勾勒出用户窗体设计是明智的。可以对布局和功能进行更改，但最好有一个起点。

从新工作簿开始，最好立即将其另存为启用宏的工作簿文件，例如 TemperatureConversion.xlsm。然后，在 VBE 中，在项目资源管理器窗口中选择我们的项目后，从菜单中选择“插入”➔“用户窗体”。图 12.25 显示了这一点。用户窗体带有默认标题 Userform1 出现，其旁边是一个工具箱控件调色板，可以

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_393_0.png)

图 12.24 温度转换用户窗体设计。

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_393_1.png)

图 12.25 将空白用户窗体插入项目。

