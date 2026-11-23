

Imports System.ComponentModel

TrafficLight 控件需要知道显示哪个“灯”。该控件可以处于三种状态：红色、黄色或绿色。将使用枚举类型表示这些状态。在前面的代码下方添加以下代码：

```vb
Public Enum TrafficLightStatus
    statusRed = 1
    statusYellow = 2
    statusGreen = 3
End Enum
```

来自 TrafficLight 的代码片段

该示例还需要一个模块级变量和一个属性过程，以支持更改和保留灯的状态。该属性名为 Status。要处理 Status 属性，首先在最后一个枚举声明下方直接放置一个声明，以创建一个模块级变量来保存当前状态：

```vb
Private mStatus As TrafficLightStatus = TrafficLightStatus.statusGreen
```

然后，在类中插入以下属性过程以创建 Status 属性：

```vb
<Description("Status (color) of the traffic light")>
Public Property Status() As TrafficLightStatus
    Get
        Status = mStatus
    End Get
    Set(ByVal Value As TrafficLightStatus)
        If mStatus <> Value Then
            mStatus = Value
            Invalidate()
        End If
    End Set
End Property
```

来自 TrafficLight 的代码片段

当 Status 属性更改时，将使用控件的 Invalidate 方法，这会强制重绘控件。理想情况下，此类逻辑应放置在影响控件呈现的所有事件中。

现在添加过程以使属性能够序列化和重置属性：

```vb
Public Function ShouldSerializeStatus() As Boolean
    If mStatus = TrafficLightStatus.statusGreen Then
        Return False
    Else
        Return True
    End If
End Function
Public Sub ResetStatus()
    mStatus = TrafficLightStatus.statusGreen
End Sub
```

来自 TrafficLight 的代码片段

放置用于绘制控件的代码，以便在控件重绘时绘制“交通灯”。我们将使用与先前使用的类似的代码。为新自定义控件生成的代码中已经插入了一个空的 OnPaint 方法。您只需将以下突出显示的代码插入该事件中，位于写有“Add your custom paint code here”的注释行下方：

```vb
Protected Overrides Sub OnPaint(ByVal pe As System.Windows.Forms.PaintEventArgs)
    MyBase.OnPaint(pe)
    ' Add your custom paint code here
    Dim grfxGraphics As System.Drawing.Graphics = pe.Graphics
    ' Need a pen for drawing the outline. We'll make it black.
    Dim penDrawingPen As New _
        System.Drawing.Pen(System.Drawing.Color.Black)
    ' Draw the outline of the traffic light on the control.
    ' First have to define an array of points.
    Dim mntPoint(3) As System.Drawing.Point
    mntPoint(0).X = 0
    mntPoint(0).Y = 0
    mntPoint(0).Y = Me.Size.Width - 2
    mntPoint(1).X = 0
    mntPoint(1).Y = Me.Size.Height - 2
    mntPoint(2).X = Me.Size.Width - 2
    mntPoint(2).Y = Me.Size.Height - 2
    mntPoint(3).X = Me.Size.Width - 2
    mntPoint(3).Y = 0
    grfxGraphics.DrawPolygon(penDrawingPen, mntPoint)
    ' Now ready to draw the circle for the "light"
    Dim nCirclePositionX As Integer
    Dim nCirclePositionY As Integer
    Dim nCircleDiameter As Integer
    Dim nCircleColor As Color = Color.LightGreen
    nCirclePositionX = Me.Size.Width * 0.02
    nCircleDiameter = Me.Size.Height * 0.3
    Select Case Me.TrafficLightStatus
        Case TrafficLightStatus.statusRed
            nCircleColor = Color.OrangeRed
            nCirclePositionY = Me.Size.Height * 0.01
        Case TrafficLightStatus.statusYellow
            nCircleColor = Color.Yellow
            nCirclePositionY = Me.Size.Height * 0.34
        Case TrafficLightStatus.statusGreen
            nCircleColor = Color.LightGreen
            nCirclePositionY = Me.Size.Height * 0.67
    End Select
    Dim brhBrush As System.Drawing.Brush
    brhBrush = New SolidBrush(nCircleColor)
    ' Draw the circle for the signal light
    grfxGraphics.FillEllipse(brhBrush, nCirclePositionX, _
        nCirclePositionY, nCircleDiameter, nCircleDiameter)
End Sub
```

来自 TrafficLight 的代码片段

通过从“生成”菜单中选择“生成”来生成控件库。这将在保存控件库解决方案的 /bin 目录中创建一个 DLL。

接下来，启动一个新的 Windows 应用程序项目。从工具箱顶部将 TrafficLight 控件拖动到 Windows 应用程序项目中的窗体上。请注意，其属性窗口包含 Status 属性。将其设置为 statusYellow。窗体设计器表面上控件的呈现将更改以反映此新状态。将 TrafficLight 控件的背景颜色更改为较深的灰色以提高其对比度。（TrafficLight 的 BackColor 属性是从 Control 类继承的。）

在窗体代码的顶部，放置以下行以使交通灯状态的枚举值可用：

```vb
Imports TrafficLight.TrafficLight
```

向窗体添加三个按钮（名为 btnRed、btnYellow 和 btnGreen），以使 TrafficLight 控件显示为红色、黄色和绿色。按钮的逻辑如下所示：

```vb
Private Sub btnRed_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnRed.Click
    TrafficLight1.Status = TrafficLightStatus.statusRed
End Sub
```

```vb
Private Sub btnYellow_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnYellow.Click
    TrafficLight1.Status = TrafficLightStatus.statusYellow
End Sub
Private Sub btnGreen_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnGreen.Click
    TrafficLight1.Status = TrafficLightStatus.statusGreen
End Sub
```

![](img/855329d412afe94041d9d66af91073f1_638_0.png)

在解决方案资源管理器中，右键单击测试 Windows 应用程序项目并选择“设置为启动项目”。然后按 F5 运行。当测试窗体出现时，您可以通过按按钮来更改交通灯上的“信号”。图 15-8 显示了一个示例屏幕。

当然，在黑白屏幕截图中无法看到颜色，但从位置可以看出，圆圈是红色。“黄灯”显示在控件中间，“绿灯”显示在底部。这些位置都在 Paint 事件逻辑中计算，具体取决于 Status 属性的值。

为了完整示例，最好让控件允许用户通过单击“交通灯”的不同部分来更改 Status。这意味着包括检查鼠标单击、计算它们是否位于给定区域，并在适当时更改 Status 属性的逻辑。在本书可供下载的代码中，TrafficLight 示例包含此类功能。

## 为工具箱附加图标

默认情况下，工具箱中控件名称旁边出现的图标是齿轮形图标。但是，您可以将图标附加到控件以供工具箱显示。有两种方法可以做到这一点。

Windows Forms 包含 ToolboxBitmap 特性，可用于为类指定图标。它可以以多种方式使用，您可以在 ToolboxBitmap 特性的帮助文件中查看示例。

将图标附加到控件的简单方法是让 Visual Studio 为您完成。只需找到或绘制要使用的图标并将其添加到包含控件的项目中。然后重命名图标，使其与控件同名，但扩展名为 .ico 而不是 .vb。

例如，要为前面示例中的 TrafficLight 控件附加图标，请找到喜欢的图标，将其放置在项目中，并将其命名为 TrafficLight.ico。然后 Visual Studio 将在编译过程中将图标附加到控件；当控件添加到工具箱时，将使用您的图标而不是齿轮形图标。

> 仅当使用工具箱的“选择项”选项添加控件时，控件在工具箱中才会显示自定义图标。因为项目当前已加载而出现在工具箱顶部的控件不会显示自定义图标。它们始终具有蓝色齿轮形图标。

## 在其他控件中嵌入控件

创建自定义控件的另一种有价值的技术是嵌入其他控件。从某种意义上说，UserControl 就是这样做的，但当将 UserControl 用作基类时，默认情况下它只公开 UserControl 类的属性。相反，您可能希望使用 TextBox 或 Grid 等控件作为起点，但在 TextBox 或 Grid 中嵌入 Button 以获得一些新功能。

嵌入技术依赖于这样一个事实：在 Windows Forms 中，所有控件都可以是其他控件的容器。Visual Basic 开发人员熟悉 Panels 和 groupBoxes 可以是容器的概念，但实际上 TextBox 或 Grid 也可以是其他控件的容器。

