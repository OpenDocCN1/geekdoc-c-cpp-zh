

```
</PathFigure.Segments>
</PathGeometry>
</PathFigure>
</PathGeometry>
</GeometryDrawing.Geometry>
</GeometryDrawing>
</DrawingBrush.Drawing>
</DrawingBrush>
</Button.Background>
</Button>
```

## ImageBrush

要将图像加载到画笔中，可以使用 ImageBrush 元素。使用此元素，将显示由 ImageSource 属性定义的图像。图像可以从文件系统或程序集中的资源访问。在示例（代码文件 BrushesDemo/MainWindow.xaml）中，图像作为资源添加到程序集，并使用程序集和资源名称进行引用。

```
<Button Content="Image Brush" Width="100" Height="80" Margin="5"
    Foreground="White">
    <Button.Background>
        <ImageBrush ImageSource="/BrushesDemo;component/Budapest.jpg" />
    </Button.Background>
</Button>
```

## VisualBrush

VisualBrush 使您可以在画笔中使用其他 WPF 元素。以下示例（代码文件 BrushesDemo/MainWindow.xaml）将 WPF 元素添加到 Visual 属性。图 35-8 中的第六个元素包含一个 Rectangle 和一个 Button：

```
<Button Content="Visual Brush" Width="100" Height="80">
    <Button.Background>
        <VisualBrush Visual="{Visual}"
            Stretch="None">
            <Rectangle Width="25" Height="25" Fill="Blue" />
            <StackPanel Content="Drawing Button" Background="Red" />
        </VisualBrush>
    </Button.Background>
</Button>
```

您可以将任何 UIElement 添加到 VisualBrush。例如，您可以使用 MediaElement 播放视频：

```
<Button Content="Visual Brush with Media" Width="200" Height="150"
    Foreground="White">
    <Button.Background>
        <VisualBrush Visual="{Visual}">
            <MediaElement Source="/Stephanie.wmv" />
        </VisualBrush>
    </Button.Background>
</Button>
```

您还可以使用 VisualBrush 创建诸如反射等有趣的效果。以下示例中的按钮包含一个 StackPanel，该 StackPanel 本身包含播放视频的 MediaElement 和一个 Border。Border 包含一个 Rectangle，该 Rectangle 填充了 VisualBrush。此画笔定义了一个不透明度值和一个变换。Visual 属性绑定到 Border 元素。通过设置 VisualBrush 的 RelativeTransform 属性来实现变换。此变换使用相对坐标。通过将 ScaleY 设置为 -1，在 y 轴上执行反射。TranslateTransform 在 y 轴上移动变换，以便反射位于原始对象下方。您可以在图 35-8 中的第八个元素中看到结果。

> 注意 此处使用的数据绑定和 Binding 元素在第 36 章“使用 WPF 的业务应用程序”中详细说明。

```
<Button Width="200" Height="200" Foreground="White">
<StackPanel>
<MediaElement x:Name="reflected" Source="./Stephanie.wmv" />
<Border Height="100">
<Rectangle>
<Rectangle.Fill>
<VisualBrush Opacity="0.35" Stretch="None">
<VisualBrush.Visual>
<VisualBrush x:Name="reflected">
<VisualBrush.RelativeTransform>
<TransformGroup>
<ScaleTransform ScaleX="1" ScaleY="-1" />
<TranslateTransform Y="1" />
</TransformGroup>
</VisualBrush.RelativeTransform>
</VisualBrush>
</VisualBrush.Visual>
</VisualBrush>
</Rectangle.Fill>
</Rectangle>
</Border>
</StackPanel>
</Button>
```

## 控件

因为可以在 WPF 中使用数百个控件，它们被分类为以下各组，每组将在以下各节中描述。

### 简单控件

简单控件是不带 Content 属性的控件。通过 Button 类，您已了解到 Button 可以包含任何形状或任何您喜欢的元素。简单控件无法做到这一点。以下表格描述了简单控件。

| Control | Description |
| :--- | :--- |
| PasswordBox | 此控件用于输入密码，并具有专用于密码输入的特定属性，例如 PasswordChar，用于定义用户输入密码时应显示的字符，或 Password，用于访问输入的密码。一旦密码更改，即会调用 PasswordChanged 事件。 |
| ScrollBar | 此控件包含一个 Thumb，使用户能够选择一个值。例如，如果文档无法在屏幕上显示，可以使用滚动条。某些控件包含滚动条，当内容太大时会显示滚动条。 |
| ProgressBar | 指示长时间操作的进度。 |
| Slider | 使用户能够通过移动 Thumb 来选择一系列值。ScrollBar、ProgressBar 和 Slider 派生自同一基类 RangeBase。 |
| TextBox | 用于显示简单的非格式化文本 |
| RichTextBox | 在 FlowDocument 类的帮助下支持富文本。RichTextBox 和 TextBox 派生自同一基类 TextBoxBase。 |
| Calendar | 显示月份、年份或十年。用户可以选择日期或日期范围。 |
| DatePicker | 打开屏幕上的日历以供用户选择日期。 |

**注意** 虽然简单控件没有 Content 属性，但您可以通过定义模板来完全自定义控件的外观。模板将在本章后面的“模板”部分中讨论。

### 内容控件

ContentControl 具有一个 Content 属性，您可以使用该属性向控件添加任何内容。Button 类派生自基类 ContentControl，因此您可以向此控件添加任何内容。在之前的示例中，您在 Button 中看到了一个画布控件。以下表格描述了内容控件。

| Content Control | Description |
|---|---|
| ButtonRepeat<br>ButtonToggle<br>ButtonCheckBox<br>RadioButton | Button、RepeatButton、ToggleButton 和 GridViewColumnHeader 类都派生自同一基类 ButtonBase。所有按钮都响应 Click 事件。RepeatButton 会反复引发单击事件，直到释放按钮。ToggleButton 在开启和关闭状态之间切换。CheckBox 可由用户选择和清除；RadioButton 可由用户选择。清除 RadioButton 必须以编程方式完成。 |
| Label | Label 类表示控件的文本标签。该类还支持访问键，例如菜单命令。 |
| Frame | Frame 控件支持导航。您可以使用 Navigate 方法导航到页面的内容。如果内容是网页，则使用 WebBrowser 控件进行显示。 |
| ListBoxItem | ListBox 控件内的一个项 |
| StatusBarItem | StatusBar 控件内的一个项 |
| ScrollViewer | 包含滚动条的内容控件。您可以向此控件放置任何内容；滚动条将根据需要显示。 |
| ToolTip | 创建一个弹出窗口以显示控件的其他信息。 |
| UserControl | 使用此类作为基类可提供一种简单的方法来创建自定义控件。但是，UserControl 基类不支持模板。 |
| Window | 此类使您能够创建窗口和对话框。它包含带有最小化/最大化/关闭按钮和系统菜单的框架。显示对话框时，可以使用 ShowDialog 方法，show 方法打开一个窗口。 |
| NavigationWindow | 此类派生自 Window 类并支持内容导航。 |

以下 XAML 代码的 Window 中仅包含一个 Frame 控件（代码文件 FrameDemo/MainWindow.xaml）。Source 属性设置为 http://www.cninnovation.com，因此 Frame 控件导航到此网站，如图 35-9 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_1124_0.png)

图 35-9

```
<Window x:Class="FrameDemo.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Frame Demo" Height="740" Width="500">
    <Frame Source="http://www.cninnovation.com" />
</Window>
```

### 带标题的内容控件

带标题的内容控件派生自基类 HeaderedContentControl，而该类本身又派生自基类 ContentControl。HeaderedContentControl 类具有一个 Header 属性，用于定义标题的内容，以及 headerTemplate，用于完全自定义标题。派生自基类 HeaderedContentControl 的控件在以下表格中列出。

