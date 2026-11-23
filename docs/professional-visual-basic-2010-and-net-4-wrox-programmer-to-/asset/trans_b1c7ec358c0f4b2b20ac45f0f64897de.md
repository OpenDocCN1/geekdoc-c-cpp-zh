

## 其他有用的属性

DefaultValue 并不是唯一对属性有用的属性。Description 属性也是应该始终使用的一个属性。它包含属性的文本描述，当选中某个属性时，该描述会显示在“属性”窗口底部。要包含 Description 属性，前面属性的声明将如下所示：

```vb
<DefaultValue(100)>
Description("This is a pithy description of my property")
Public Property MyProperty() As Integer
```

当在“属性”窗口中选中时，此类属性将如图 15-1 所示。

![](img/855329d412afe94041d9d66af91073f1_624_0.png)

你有时还会需要的另一个属性是 Browsable 属性。如前所述，新属性会自动出现在“属性”窗口中。在某些情况下，你可能需要为控件创建一个不希望在“属性”窗口中显示的属性。在这种情况下，你可以在“属性”窗口中使用 Browsable 属性。下面的代码与上一段类似，用于使属性在“属性”窗口中不可浏览：

```vb
<Browsable(False)>
Public Property MyProperty() As Integer
```

你可能还想经常使用的另一个属性是 Category 属性。可以通过单击窗口顶部的按钮，在“属性”窗口中按类别对属性进行分组。标准类别包括 Behavior、Appearance 等等。你可以让属性出现在这些类别中的任何一个，也可以创建自己的新类别。要为属性分配类别，请使用类似以下的代码：

```vb
<Category("Appearance")>
Public Property MyProperty() As Integer
```

还有其他针对控件属性的属性，在特定情况下很有用。如果你了解这里讨论的常用属性的使用方法，那么可以在文档中研究用于其他目的的其他属性。

## 为继承控件定义自定义事件

.NET 中的事件在第 2 章中有介绍。回顾一下，对于控件，创建和处理事件的过程包括以下步骤：

- 1. 在控件中声明事件。事件可以有任何合适的参数，但不能有命名参数、可选参数或 ParamArray 参数。虽然不是必需的，但通常你会希望遵循与 .NET Framework 中事件相同的约定，这意味着事件声明类似于以下内容：

  ```vb
  Public Event MyEvent(ByVal sender As Object, e As EventArgs)
  ```

- 2. 在控件代码的其他位置，实现引发事件的代码。此代码的位置和情况因事件性质而异，但引发前面事件的典型代码行如下所示：

  ```vb
  RaiseEvent MyEvent(Me, New EventArgs)
  ```

- 3. 包含该控件的窗体现在可以处理该事件。执行此操作的过程与处理内置控件的事件相同。

如前面的示例所示，.NET 中的标准约定是为事件使用两个参数：Sender（引发事件的对象）和 e（EventArgs 类型或继承自 EventArgs 的类型的对象）。这不是语法要求（声明事件时实际上可以使用任何你喜欢的参数），但它是 .NET Framework 中一贯的约定，因此在本章中也采用了此约定。建议你也遵循此约定，因为这将使你的控件在操作上与内置控件保持一致。

以下示例说明了这些概念。在此示例中，你将创建一个包含自定义属性和自定义事件的新控件。该属性使用了前面讨论的几个属性。

### 限制选定项的 CheckedListBox

此示例继承内置的 CheckedListBox 控件并扩展其功能。如果你不熟悉此控件，它的工作方式与普通 ListBox 控件类似，只是选定的项通过在项前面的复选框中打勾来指示，而不是通过高亮显示项。

为了扩展此控件的功能，该示例包括创建一个名为 MaxItemsToSelect 的属性。该属性保存用户可以选择的项数的最大值。然后监视用户检查项时触发的事件，以确定是否已达到最大值。

如果选择另一项会超过最大数量，则会阻止选择，并触发一个事件，以通知使用窗体用户已尝试超过最大限制。窗体中处理该事件的代码可以执行任何适当的操作。在此示例中，使用消息框告知用户无法再选择更多项。

将 DefaultValue、Description 和 Category 属性放置在 MaxItemsToSelect 属性上，以便与 IDE 配合。

以下是我们示例的逐步构建过程：

- 1. 在 Visual Studio 中启动一个新的 Windows 控件库项目，并将其命名为 MyControls。在“解决方案资源管理器”中，选择 UserControl1.vb 文件，右键单击它，然后删除它。

- 2. 选择“项目” -> “添加新项”，然后选择名为“自定义控件”的项模板。将项命名为 LimitedCheckedListBox.vb。

- 3. 单击“解决方案资源管理器”中的按钮以显示项目的所有文件。打开文件 LimitedCheckedListBox.Designer.vb，该文件可通过单击 LimitedCheckedListBox.vb 旁边的加号找到。（如果在 LimitedCheckedListBox.vb 旁边看不到加号，请单击“解决方案资源管理器”顶部的“显示所有文件”按钮。）

- 4. 在 LimitedCheckedListBox.Designer.vb 代码顶部，查找以下行：Inherits System.Windows.Forms.Control

- 5. 将该行更改为以下内容：Inherits System.Windows.Forms.CheckedListBox

- 6. 关闭 LimitedCheckedListBox.Designer.vb，并在代码编辑器中打开 LimitedCheckedListBox.vb。在代码顶部（在声明类的行之前）添加以下声明：Imports System.ComponentModel

  这使你能够使用 System.ComponentModel 命名空间中所需的属性。

- 7. LimitedCheckedListBox.vb 的代码将包含用于绘制控件的事件。由于你不使用绘制自身表面的控件，请删除该事件。（保留它也无妨，但你不需要它。）

- 8. 开始为该控件添加特定代码。首先，实现 MaxItemsToSelect 属性。需要一个模块级变量来保存属性的值，因此请在类声明行下方插入此行：Private _maxItemsToSelect As Integer = 4

- 9. 创建属性本身的代码。将以下代码插入类中，位于 End Class 行的上方：

```vb
<DefaultValue(4), Category("Behavior"),
Description("The maximum number of items allowed to be checked")>
Public Property MaxItemsToSelect() As Integer
    Get
        Return _mMaxItemsToSelect
    End Get
    Set(ByVal Value As Integer)
        If Value < 0 Then
            Throw New ArgumentException("Property value cannot be negative")
        Else
            _mMaxItemsToSelect = Value
        End If
    End Set
End Property
```

来自 LimitedCheckedListBox 的代码片段

此代码将 MaxItemsToSelect 属性的默认值设置为 4，并为该属性设置描述，以便在“属性”窗口中选中该属性时显示。它还指定，当“属性”窗口中的属性按类别排序时，该属性应出现在 Behavior 类别中。

- 10. 声明当用户选择过多项时将触发的事件。该事件名为 MaxItemsExceeded。在步骤 9 的代码下方插入以下行：

```vb
Public Event MaxItemsExceeded(ByVal As Object, e As EventArgs)
```

- 11. 将代码插入用户单击项时触发的事件例程中。对于 CheckedListBox 基类，这称为 ItemCheck 属性。打开代码窗口左侧的下拉框，选择“LimitedCheckedListBox Events”选项。然后，在代码窗口右侧的下拉框中选择 ItemCheck 事件。将插入以下代码来处理 ItemCheck 事件：

```vb
Private Sub LimitedCheckedListBox_ItemCheck(ByVal sender As Object,
    ByVal e As System.Windows.Forms.ItemCheckEventArgs) _
    Handles Me.ItemCheck
End Sub
```

来自 LimitedCheckedListBox 的代码片段

- 12. 应将以下代码添加到 ItemCheck 事件中，以监控选中项过多的情况：

```vb
Private Sub LimitedCheckedListBox_ItemCheck(ByVal sender As Object,
    ByVal e As System.Windows.Forms.ItemCheckEventArgs) _
    Handles MyBase.ItemCheck
    If (Me.CheckedItems.Count >= Me.MaxItemsToSelect) _
        And (e.NewValue = CheckState.Checked) Then
        RaiseEvent MaxItemsExceeded(Me, New EventArgs)
        e.NewValue = CheckState.Unchecked
    End If
End Sub
```

来自 LimitedCheckedListBox 的代码片段

- 13. 生成项目以创建包含 LimitedCheckedListBox 控件的 DLL。

- 14. 将新的 Windows 应用程序项目添加到解决方案中（使用“文件” ➤ “添加项目” ➤ “新建项目”菜单）以测试控件。随意为新项目命名。在“解决方案资源管理器”中右键单击该项目，并在弹出菜单中选择“设置为启动项目”。这样，当你在 Visual Studio 中按 F5 时，Windows 应用程序将运行。

- 15. 将工具箱中的控件滚动到顶部。LimitedCheckedListBox 控件应该就在那里。

- 16. Windows 应用程序项目将自动创建一个 Form1。将 LimitedCheckedListBox 控件拖放到 Form1 上，就像拖放普通列表框一样。更改

