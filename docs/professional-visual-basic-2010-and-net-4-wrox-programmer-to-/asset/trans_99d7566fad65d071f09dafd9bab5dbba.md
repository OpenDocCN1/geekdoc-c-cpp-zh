

![](img/855329d412afe94041d9d66af91073f1_918_0.png)

## FIGURE 25-30

然而，对于独立和邻接窗体，如果你保留此复选框的选中状态，Outlook 会自动将你的自定义区域添加到标准新邮件、联系人、约会等窗口中。如果你的用户不会将数据放入该 OFR，且该 OFR 仅用于显示，这可能会非常烦人。因此，在许多情况下，你会先清除第一个复选框。但是，如果你正在自定义联系人以捕获和更新新数据元素，那么你可能希望保留此复选框的选中状态。

至于图 25-30 中的其他两个复选框，它们是指显示你的自定义 OFR，通常这些复选框保持选中状态，以便你的 OFR 可见并用于显示数据。

单击“下一步”将进入图 25-31 所示的对话框。此对话框允许你从 Outlook 中使用的任何标准类中进行选择。目标是使你能够为其中一个或多个类创建自定义 OFR，尽管通常你只会选择一个。目前，仅选择“邮件消息”并单击“完成”以完成 OFR 的创建并返回到 Visual Studio。

返回到 Visual Studio 后，你将处于 AdjoiningOFR 用户控件的设计器中。没错，你再次正在使用一个由 VSTO 团队自定义的 Windows 窗体用户控件，以提供你在前面向导中定义的特性。此时，你可以打开工具箱并将控件拖放到窗体上。

![](img/855329d412afe94041d9d66af91073f1_919_0.png)

## FIGURE 25-31

图 25-31 说明了你可以进行的几项更改，以便你的窗体既可见又包含一些可操作的简单元素。图 25-32 所示的用户控件已分配了新的背景颜色，并且已将两个标签控件拖放到窗体上。Label1 的字体已更改为更大的尺寸，背景已更改为白色。Label1 中的默认文本现在为零。在 Label1 左侧是 Label2，其文本已更新为读取“附件计数”。

![](img/855329d412afe94041d9d66af91073f1_919_1.png)

## FIGURE 25-32

你仍然没有编写任何实际代码，因此现在是测试应用程序的绝佳时机。使用 F5 生成并运行它。生成完成后，Outlook 将自动打开。你应该会看到类似于图 25-33 中所示的内容。

![](img/855329d412afe94041d9d66af91073f1_920_0.png)

## FIGURE 25-33

请注意，即使是两天前收到的原始 Outlook 测试邮件，现在也包含你的自定义 OFR。事实上，你会发现每条打开的邮件都包含 OFR——考虑到在实际应用程序中，你的 OFR 可能只针对单一邮件类型，这很容易变得令人烦恼。同样，如果你选择创建新邮件，那里又是——一个仅附带显示区域的 OFR。你会对该区域对 Outlook 的影响感到满意，关闭 Outlook 并返回到 Visual Studio。

图 25-34 提供了 OFR 的默认生成代码视图。你的目标是执行两项任务：首先，仅当关联邮件包含一个或多个附件时才显示此 OFR。其次，更新 Label1，以便在 OFR 中显示附件数量。

首先要注意的是窗体区域工厂代码块，它已折叠。实际上有三个生成的方法，而你希望将指定此 OFR 应何时可见的类逻辑放置在隐藏在此代码块内的方法中。展开后，如下面的代码所示，你不仅拥有一个 `AdjoiningOFR` 类，而且在此折叠块内还有一个第二个部分类定义，它定义了一个实现，用于作为工厂的一部分创建你的 OFR——这是一种众所周知的软件模式，其中调用应用程序可能不知道正在创建哪个类的详细信息，而只知道基类 OFR 以及在基类级别公开的方法和属性。

![](img/855329d412afe94041d9d66af91073f1_921_0.png)

## FIGURE 25-34

软件模式超出了本章的范围，但简而言之，工厂模式表明将有一个 FormRegionInitializing 事件处理程序，并且调用应用程序将能够根据每个 OFR 中实现了哪个工厂来创建几种不同类型的 OFR。以下是代码：

```
Public Class AdjoiningOFR
    #Region "Form Region Factory"
    'Microsoft.Office.Tools.Outlook.FormRegionMessageClass
    '<Microsoft.Office.Tools.Outlook.FormRegionNameAttribute()>
    '<Microsoft.Office.Tools.Outlook.FormRegionName("ProVB_AdjoiningOFR")>
    Partial Public Class AdjoiningOFRFactory
    ' Occurs before the form region is initialized.
    ' To prevent the form region from appearing, set e.Cancel to true.
    ' Use e.OutlookItem to get a reference to the current Outlook item.
    Private Sub AdjoiningOFRFactory_FormRegionInitializing( _
        ByVal sender As Object, _
        ByVal e As Microsoft.Office.Tools.Outlook.FormRegionInitializingEventArgs) _
        Handles Me.FormRegionInitializing
    End Sub
End Class
#End Region
'Occurs before the form region is displayed.
'Use Me.OutlookItem to get a reference to the current Outlook item.
'Use Me.OutlookFormRegion to get a reference to the form region.
Private Sub AdjoiningOFR_FormRegionShowing(ByVal sender As Object, _
    ByVal e As System.EventArgs _
    Handles MyBase.FormRegionShowing
End Sub
' Occurs when the form region is closed.
' Use Me.OutlookItem to get a reference to the current Outlook item.
' Use Me.FormRegionForm to get a reference to the form region.
Private Sub AdjoiningOFR_FormRegionClosed(ByVal sender As Object, _
    ByVal e As System.EventArgs _
    Handles MyBase.FormRegionClosed
End Sub
End Class
```

来自 AdjoiningOFR.vb 的代码片段

为了防止显示你的 OFR，你需要向 FormRegionInitializing 事件处理程序添加自定义代码。在此示例中，你只需确定邮件是否有一个或多个附件。如果没有附件，则你希望 OFR 保持隐藏：

```
Private Sub AdjoiningOFRFactory_FormRegionInitializing( _
    ByVal sender As Object, _
    ByVal e As Microsoft.Office.Tools.Outlook.FormRegionInitializingEventArgs _
    Handles Me.FormRegionInitializing
Try
    Dim mail = CType(Me.OutlookItem, Outlook.MailItem)
    If Not mail.Attachments.Count > 0 Then
        e.Cancel = True
        Return
    End If
Catch
    e.Cancel = True
End Try
End Sub
```

来自 AdjoiningOFR.vb 的代码片段

前面的代码说明了筛选 OFR 的一些关键要素。首先要注意的是，你可以通过从参数 e 中检索 OutlookItem 对象来访问传入的电子邮件消息。当然，你需要将此项强制转换，因为它作为 object 类型传递。完成此操作后，你将完全访问电子邮件消息的 Outlook 对象模型。因此，你可以快速确定附件数量；如果没有附件，则可以将 Cancel 属性设置为 True。

下一项任务是将邮件中的附件数量放入 OFR 中。这是一项相当容易的任务。与决定是否显示 OFR（发生在即将创建该 OFR 时）不同，你影响显示内容的能力要等到调用 FormRegionShowing 事件处理程序时才会发生。在以下代码块中，不是从参数中检索当前电子邮件对象，而是你的 OFR 的一个成员值：

```
Private Sub AdjoiningOFR_FormRegionShowing(ByVal sender As Object, _
    ByVal e As System.EventArgs _
    Handles MyBase.FormRegionShowing
Dim mail = CType(Me.OutlookItem, Outlook.MailItem)
Me.Label1.Text = mail.Attachments.Count
End Sub
```

来自 AdjoiningOFR.vb 的代码片段

因此，获取附件数量并将其作为标签内容的代码归结为两行自定义代码。此时，你可以重新运行应用程序来测试你的代码。一旦 Outlook 打开，你应该会看到，以前为所有邮件显示的邻接窗格现在已消失，除非是带有附件的邮件。

