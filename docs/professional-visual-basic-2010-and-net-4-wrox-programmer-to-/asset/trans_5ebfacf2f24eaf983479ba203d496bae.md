

```vb
For Each Item As Object In ListBoxToCheck.Items
    If Item Is ItemToCheck Then
        found = True
        Exit For
    End If
Next

Return found
End Function

Private Sub AddButton_Click(ByVal sender As System.Object,
    ByVal e As System.EventArgs) _
    Handles AddButton.Click

    For Each SelectedItem As Object In SourceListBox.SelectedItems
        If Not ItemInListBox(TargetListBox, SelectedItem) Then
            TargetListBox.Items.Add(SelectedItem)
        End If
    Next

End Sub

Private Sub AddAllButton_Click(ByVal sender As System.Object,
    ByVal e As System.EventArgs) _
    Handles AddAllButton.Click

    For Each SelectedItem As Object In SourceListBox.Items
        If Not ItemInListBox(TargetListBox, SelectedItem) Then
            TargetListBox.Items.Add(SelectedItem)
        End If
    Next

End Sub

For both the following operations, we have to go through the
' collection in reverse because we are removing items.
Private Sub RemoveButton_Click(ByVal sender As System.Object,
    ByVal e As System.EventArgs) _
    Handles RemoveButton.Click

    For index As Integer = TargetListBox.SelectedItems.Count - 1 To 0 _
        Step -1
        TargetListBox.Items.Remove(TargetListBox.SelectedItems(index))
    Next index

End Sub

Private Sub ClearButton_Click(ByVal sender As System.Object,
    ByVal e As System.EventArgs) _
    Handles ClearButton.Click

    For index As Integer = TargetListBox.Items.Count - 1 To 0 Step -1
        TargetListBox.Items.Remove(TargetListBox.Items(index))
    Next index

End Sub
```

来自 ListSelector 的代码片段

RemoveButton 和 ClearButton 的 Click 事件中的逻辑需要稍作解释。由于正在从集合中移除项目，因此需要逆向遍历集合。否则，项目的移除会混淆循环枚举并生成运行时错误。

- 13. 生成控件。然后创建一个 Windows 应用程序项目来对其进行测试。您可以从工具箱顶部拖动控件，通过代码添加项目（通过 SourceItems 集合的 Add 方法），调整大小，等等。为了进行测试，您应安排向 SourceItems 添加一些项目，最简单的方法是在窗体的 Load 事件中使用 Add 方法添加一些项目。运行项目时，可以使用按钮在列表框之间来回传输项目，并且可以使用 SelectedItems 属性读取目标列表框中的项目。

请记住，您也可以在组合控件中使用继承控件的技术。您可以创建自定义事件，将特性应用于属性，并创建 ShouldSerialize 和 Reset 方法，以使属性与设计器配合得更好。（此处不需要这样做，因为我们的两个属性是只读的。）

## 从头构建控件

如果自定义控件需要绘制自己的界面，应使用 `Control` 类作为起点。此类控件从 `Control` 类获得大量基础功能。本章前面包含了 `Control` 类属性和方法的部分列表；这些属性使控件自动拥有背景和前景颜色、字体、窗口大小等可视元素。

但是，此类控件不会自动使用这些信息来实际显示任何内容（除非设置了 `BackgroundImage` 属性）。派生自 `Control` 类的控件必须实现自己的绘制控件可视表示的逻辑。在几乎所有非平凡示例中，此类控件还需要实现自己的属性和方法，以获得所需的功能。

前面示例中用于默认值以及 `ShouldSerialize` 和 `Reset` 方法的技术，同样适用于从 `Control` 类创建的控件，因此不再讨论该功能。相反，本节重点介绍 `Control` 类中非常不同的功能——将控件绘制到屏幕上的逻辑。

### 使用 GDI+ 绘制自定义控件

用于为自定义控件绘制可视元素的基础功能位于 .NET 中称为 GDI+ 的部分。对 GDI+ 的完整解释对于本章来说过于复杂，但这里需要对一些主要概念进行概述。

### 什么是 GDI+？

GDI+ 是 Windows API 提供的旧版 GDI（图形设备接口）函数的更新版本。GDI+ 为图形函数提供了新 API，然后利用 Windows 图形库。

### System.Drawing 命名空间

GDI+ 功能位于 `System.Drawing` 命名空间及其子命名空间中。如果您使用过 Win32 GDI 函数，则此命名空间中的一些类和成员会让您感到熟悉。可用于笔、画笔和矩形等项目的类。当然，`System.Drawing` 命名空间使这些功能比等效的 API 函数更易于使用。

使用 `System.Drawing` 命名空间，您可以操作位图，并使用各种结构来处理图形，例如 Point、Size、Color 和 Rectangle。还包含许多用于绘制逻辑的类。您需要理解的前三个此类类表示绘图发生的表面，以及用于绘制线条和填充形状的对象：

- Graphics — 表示绘图发生的表面。包含将项目绘制到表面的方法，包括线条、曲线、椭圆、文本等。
- Pen — 用于绘制基于线条的对象
- Brush — 用于填充形状（包括其子类）

`System.Drawing` 命名空间包含许多其他类和一些子命名空间。让我们更详细地了解一下 `Graphics` 类。

### System.Drawing.Graphics 类

许多重要的绘图函数是 `System.Drawing.Graphics` 类的成员。`DrawArc`、`FillRectangle`、`DrawEllipse` 和 `DrawIcon` 等方法的操作不言而喻。该类中超过 40 个方法提供与绘图相关的功能。

许多绘图成员需要一个或多个点作为参数。点是 `System.Drawing` 命名空间中的一个结构。它分别具有用于水平和垂直位置的 X 和 Y 值。当需要可变数量的点时，可以使用点数组作为参数。下一个示例使用点。

`System.Drawing.Graphics` 类无法直接实例化。它仅应由能够自行设置 Graphics 类的对象来操作。获取 Graphics 类引用有几种方法，但在创建 Windows 控件时最常用的方法是从 Paint 事件的参数中获取一个。该技术将在后面的示例中使用。目前，为了更好地了解 GDI+ 的功能，让我们在标准 Windows 窗体上快速示例一下。

## 在 Windows 窗体中使用 GDI+ 功能

下面是一个窗体示例，该窗体使用 System.Drawing.Graphics 类在窗体表面绘制一些图形元素。示例代码在窗体的 Paint 事件中运行，绘制一个椭圆、一个图标（从窗体本身获取）和两个三角形：一个是轮廓，一个是填充。

在 VB 2010 中启动一个 Windows 应用程序项目。在为项目自动创建的 Form1 上，将以下代码放在窗体的 Paint 事件中：

```
' Need a pen for the drawing. We’ll make it violet.
Dim penDrawingPen As New _
    System.Drawing.Pen(System.Drawing.Color.BlueViolet)
' Draw an ellipse and an icon on the form
e.Graphics.DrawEllipse(penDrawingPen, 30, 100, 30, 60)
e.Graphics.DrawIcon(Me.Icon, 90, 20)
' Draw a triangle on the form.
' First have to define an array of points.
Dim pntPoint(2) As System.Drawing.Point
pntPoint(0).X = 100
pntPoint(0).Y = 100
pntPoint(1).X = 150
pntPoint(1).Y = 150
pntPoint(2).X = 100
pntPoint(2).Y = 70
e.Graphics.DrawPolygon(penDrawingPen, pntPoint)
' Do a filled triangle.
' First need a brush to specify how it is filled.
Dim brshBrush As New System.Drawing.Brush
brshBrush = New SolidBrush(Color.Blue)
' Now relocate the points for the triangle.
' We’ll just move it 100 pixels to the right.
pntPoint(0).X += 100
pntPoint(1).X += 100
pntPoint(2).X += 100
e.Graphics.FillPolygon(brshBrush, pntPoint)
```

![](img/855329d412afe94041d9d66af91073f1_635_0.png)

启动程序。出现的窗体将如图 15-7 所示。

要将 GDI+ 应用于创建，请创建一个显示“交通灯”的自定义控件，其红色、黄色和绿色信号可以通过控件的属性显示。将使用 GDI+ 类在控件中绘制交通灯图形。

在 VB 2010 中启动一个新的 Windows 控件库类型项目，并将其命名为 TrafficLight。创建的模块中有一个名为 UserControl1 的类。我们需要一种不同类型的控件类，因此需要删除此类。在解决方案资源管理器中右键单击此模块，然后选择删除。

接下来，右键单击项目并选择添加新项。选择自定义控件项类型，并将其命名为 TrafficLight.vb。

与本章中的其他示例一样，需要包含将要使用的特性所在命名空间的 Imports 语句。此行应放在 TrafficLight.vb 代码模块的最顶部。

