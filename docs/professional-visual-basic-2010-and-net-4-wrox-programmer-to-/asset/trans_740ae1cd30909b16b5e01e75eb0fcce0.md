

- BindingFlags 枚举中的值指示它调用一个方法。
- 下一个参数提供特定于语言的绑定信息，在此情况下不需要。
- 第四个参数是对 COM 对象本身的引用（即你使用 Activator.CreateInstance 实例化的那个对象）。
- 最后，第五个参数是表示方法参数的对象数组。在此情况下，只有一个参数，即输入值。

VB6 晚期绑定底层正在发生非常类似的事情，只不过这里以其全部的恐怖面目暴露出来。从某种意义上说，这并非坏事，因为它应该突出这样一点：如果可能，应尽量避免使用晚期绑定。无论如何，让我们继续并完成程序。以下是 Calculate 按钮的其余事件处理程序。

```vb
Private Sub btnCalculate_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnCalculate.Click
    Dim objResult As Object
    mtypCalc.InvokeMember("DoCalculation", BindingFlags.InvokeMethod, _
        Nothing, mobjCalc, Nothing)
    objResult = mtypCalc.InvokeMember("GetResult", BindingFlags.GetProperty, _
        Nothing, mobjCalc, Nothing)
    txtOutput.Text = CStr(objResult)
End Sub
Private Sub btnReset_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnReset.Click
    mtypCalc.InvokeMember("Reset", BindingFlags.InvokeMethod, _
        Nothing, mobjCalc, Nothing)
    txtInput.Text = ""
    txtOutput.Text = ""
End Sub
```

## 运行计算框架

让我们通过运行应用程序快速完成工作。图 28-8 显示当你选择不存在的计算 StdDev 时会发生什么。

如屏幕截图所示，输入字段已按预期禁用。图 28-9 显示当你选择 Mean 时会发生什么。然后你可以输入几个数值并重新测试 Mean 计算。这次，输入字段已启用，计算可以像以前一样进行。

![](img/855329d412afe94041d9d66af91073f1_982_0.png)

图 28-8

图 28-9

关于晚期绑定，最后再说一句：此示例特意确保你检查对象是否成功实例化。在实际应用程序中，你还需要确保方法调用成功并且捕获所有异常——你没有那个运气让编译器帮你找出所有 bug。

## ActiveX 控件

让我们从基本 COM 对象转到 ActiveX 控件。你将做与处理基本 COM 组件几乎相同的事情（除了与 ActiveX 控件无关的晚期绑定）；使用 VB6 构建旧版控件，然后将其导入到你的 .NET Visual Basic 项目中。

### 旧版 ActiveX 控件

对于你的旧版 ActiveX 控件，你将构建一个类似按钮的简单对象，它能够解释鼠标单击，并根据其状态呈现两种颜色之一。为了完成此任务，你将再次涉足 VB6，因此如果你手头没有 VB6，可以随意跳过下一节，下载 OCX 文件（它是示例代码中 VB6\Magic 目录下的 Magic.ocx），并在开始开发 .NET 应用程序时再继续。

### 步骤 1：创建控件

这次，在 VB6 IDE 中，你需要创建一个 ActiveX 控件项目。为此示例，将项目命名为 Magic，控件类命名为 MagicButton，以体现其非凡功能。从工具箱中选择一个 Shape 控件，并将其放置在 VB6 为你提供的 UserControl 窗体上。将窗体上提供的形状重命名为 shpButton，并按如下更改其属性：

| 属性 | 值 |
|---|---|
| FillStyle | 0 'Solid |
| Shape | 4 'Rounded Rectangle |
| FillColor | &H009F8F9F& |

填充颜色的十六进制值表示灰色。接下来在 Shape 控件上方添加一个标签，并将其重命名为 lblText。将此控件的属性更改为以下内容：

| 属性 | 值 |
|---|---|
| BackStyle | 0 'Transparent |
| Alignment | 2 'Center |

切换到 MagicButton 组件的代码视图。在所呈现的代码中，添加名为 Caption 和 State 的两个属性，以及名为 Click() 的事件，还有处理属性初始化和持久化的代码，以确保形状正确调整大小并且标签居中。你还需要在代码中处理鼠标单击。MagicButton 类的最终代码应如下所示：

```vb
Option Explicit
Public Event Click()
Private mState As Integer
Public Property Get Caption() As String
Caption = lblText.Caption
End Property
Public Property Let Caption(ByVal vNewValue As String)
lblText.Caption = vNewValue
PropertyChanged ("Caption")
End Property
Public Property Get State() As Integer
State = mState
End Property
Public Property Let State(ByVal vNewValue As Integer)
mintState = NewValue
PropertyChanged("State")
If State = 0 Then
shpButton.FillColor = &HFFFFFF&
Else
shpButton.FillColor = &H808080&
End If
End Property
Private Sub UserControl_InitProperties()
Caption = Extender.Name
State = 1
End Sub
Public Sub UserControl_ReadProperties(PropBag As PropertyBag)
Caption = PropBag.ReadProperty("Caption", Extender.Name)
State = PropBag.ReadProperty("State", 1)
End Sub
Public Sub UserControl_WriteProperties(PropBag As PropertyBag)
PropBag.WriteProperty "Caption", lblText.Caption
PropBag.WriteProperty "State", mintState
End Sub
Private Sub UserControl_Resize()
lblText.Move 0, 0, ScaleWidth, ScaleHeight
lblText.Move 0, (ScaleHeight - lblText.Height) / 2, ScaleWidth
End Sub
Private Sub lblText_Click()
RaiseEvent Click
End Sub
Private Sub UserControl_MouseUp(Button As Integer, Shift As Integer, _
X As Single, Y As Single)
RaiseEvent Click
End Sub
```

MagicButton 的代码片段

如果你生成此项目，将得到名为 Magic.ocx 的 ActiveX 控件。

### 步骤 2：注册旧版控件

你现在已经有了旧版控件。与之前一样，如果你在同一台机器上开发新的 .NET 应用程序，则不需要做其他事情，因为你的控件由生成过程注册。但是，如果你在全新的机器上工作，或者没有在 Visual Basic 6 中生成控件，则需要在那里注册它。与之前一样，打开命令窗口并按如下方式注册：

```
regsvr32 Magic.ocx
```

你应该会再次看到图 28-1 所示的对话框，这次指示你的 Magic.ocx 组件已成功注册。完成此操作后，你就可以构建 .NET 应用程序了。

### 再次构建 .NET 应用程序

此 .NET 应用程序比上一个更加简单直接。这次你要做的就是显示一个按钮，每当用户单击它时它就会改变颜色。首先，在 Visual Basic 中创建一个名为 ButtonApp 的 .NET Windows 应用程序项目。但是，在开始开发之前，请通过右键单击工具箱的常规部分并选择“选择项”来扩展工具箱以纳入新控件。图 28-10 显示了上下文菜单。选择“选择项”后，你将看到图 28-11 所示的窗口。

![](img/855329d412afe94041d9d66af91073f1_985_0.png)

图 28-10

![](img/855329d412afe94041d9d66af91073f1_985_1.png)

图 28-11

当你单击“确定”按钮时，MagicButton 类现在可在工具箱中使用（见图 28-12）。将 Magic.MagicButton 控件添加到窗体，如图 28-13 所示，方法是将控件拖动到窗体上。请注意，对 AxMagic 和 Magic 的引用已自动添加到解决资源管理器窗口中的引用文件夹内的项目，如图 28-14 所示。

![](img/855329d412afe94041d9d66af91073f1_985_2.png)

图 28-12

![](img/855329d412afe94041d9d66af91073f1_986_0.png)

图 28-13

![](img/855329d412afe94041d9d66af91073f1_986_1.png)

图 28-14

现在你需要做的就是将 Caption 属性初始化为 On，并为鼠标单击事件编写处理程序：

```vb
Private Sub AxMagicButton1_ClickEvent(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles AxMagicButton1.ClickEvent
    AxMagicButton1.CtlState = CType(1 - AxMagicButton1.CtlState, Short)
    If (AxMagicButton1.CtlState = 0) Then
        AxMagicButton1.Caption = "OFF"
    Else
        AxMagicButton1.Caption = "ON"
    End If
End Sub
```

Form1 的代码片段

这里发生了一件稍微奇怪的事情。在将控件导入 .NET 的过程中，变量 State 变成了 CtlState。这是因为 AxHost 命名空间中已经有一个名为 State 的类，用于封装 ActiveX 控件的持久化状态。

### 再次尝试全部功能

运行此应用程序时，请注意控件处于 ON 位置，如图 28-15 所示。如果你单击控件，它将更改为 OFF 位置，如图 28-16 所示。

![](img/855329d412afe94041d9d66af91073f1_987_0.png)

![](img/855329d412afe94041d9d66af91073f1_987_1.png)

## 在 COM 世界中使用 .NET 组件

迄今为止，本章通过几个示例已经确立，你可以在任何基于 .NET 的应用程序中使用 COM 旧版组件。你不必 _完全_ 抛弃一切。现在是时候考虑相反的问题了：你可以在 COM 世界中运行 .NET 组件吗？

你究竟为什么要在 COM 世界中运行 .NET 组件？事实上，这并不明显，因为在大多数情况下，迁移到 .NET 几乎肯定是由应用程序驱动的，而不是由组件驱动的。然而，可以（勉强）想象这样一种情况：一个特别大的应用程序仍然不是基于 .NET 的，而组件开发转向了 .NET。让我们假设下一节就是这种情况。无论如何，这项技术相当酷。

### .NET 组件

让我们来看看 .NET 组件。在这里，你将实现之前使用 MegaCalculator 和 SteamCalculator 组件创建的功能的精确副本，只不过你将使用 Visual Basic 2010，而不是 VB6。

