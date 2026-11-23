

MouseLeave 事件并将其与 Handles StackPanelNext.MouseLeave 关联。如果你之前尝试使用按钮本身来捕获 MouseEnter 事件，那么你已经有了该方法，你只需要做的是将 Handles 子句添加到事件定义中：

```
Private Sub StackPanelNext_MouseEnter(ByVal sender As System.Object, _
    ByVal e As System.Windows.Input.MouseEventArgs) _
    Handles StackPanelNext.MouseEnter
    ButtonNext.Visibility = Windows.Visibility.Visible
End Sub

Private Sub StackPanelNext_MouseLeave(ByVal sender As System.Object, _
    ByVal e As System.Windows.Input.MouseEventArgs) _
    Handles StackPanelNext.MouseLeave
    ButtonNext.Visibility = Windows.Visibility.Hidden
End Sub
```

此时，测试你的代码并确保它可以编译。如果可以，进行一次测试运行，查看当鼠标悬停在按钮应出现的区域时，按钮是否隐藏并重新出现。如果一切正常，你几乎准备好为 ButtonPrev 重复此逻辑。但是，首先，向你的 StackPanel 控件添加剪辑区域，以便按钮显示为圆形而不是正方形。

Clip 属性需要为显示区域提供一个几何图形。创建此图形需要定义另一个对象，然后将该对象分配给该属性。由于你希望为两个按钮报告此几何定义，最有效的方法是向窗口添加一个资源。转到 MainWindow.XAML 的顶部，位于窗口属性下方。添加一个新的 XML 节点 <Window.Resources></Window.Resources>。在开始和结束标记之间，创建一个新的 EllipseGeometry 对象。半径是圆心到圆边缘的距离，因此将 x 和 y 半径属性定义为 34。这小于 StackPanel 任何边缘与其中心之间的距离。

接下来，将椭圆居中于页面 36, 36 处——将其放置在 StackPanel 附近中心位置，并距离边缘足够远，使得任何半径都不会延伸到边缘。生成的 XAML 如下代码块所示：

```
<Window.Resources>
    <EllipseGeometry x:Key="RoundPanel" Center="36, 36" RadiusX="34" RadiusY="34"/>
</Window.Resources>
```

为你的 StackPanel 定义 Clip 属性以引用此新资源。如示例代码所示，此资源的名称为 RoundPanel。然后，将以下属性定义添加到你的 StackPanelNext 控件：

```
Clip="{StaticResource RoundPanel}"
```

接下来，添加将用于这些按钮的图像。从 MyProject 屏幕的 Resources 选项卡中，添加两个新图像：leftArrow.jpg 和 RightArrow.jpg。这里的图像是使用 Microsoft Paint 创建的。当然，这两张图片也是正方形的，但从可见内容的角度来看，这无关紧要。图像加载完成后，最后一步是向 ButtonNext 内容添加一个 Image 控件，类似于之前为最小化、最大化和关闭按钮所做的操作：

```
<Image Margin="0,0,0,0" Stretch="Fill"
    Source="/Resources/RightArrow.jpg" />
```

定义此内容后，你现在可以复制为 ButtonNext 设置的 StackPanel 定义，并将其替换为围绕 ButtonPrev。你需要自定义位置设置，然后为 StackPanelPrev 鼠标事件创建事件处理程序，以更新 ButtonPrev 控件的可见性。以下代码块显示了到目前为止的完整 XAML 文件：

```
<Window x:Class="MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Pro WPF" Height="335" Width="415" Name="MainWindow"
    WindowStyle="None" AllowsTransparency="True">
    <Window.Resources>
        <EllipseGeometry x:Key="RoundPanel" Center="36, 36" RadiusX="34" RadiusY="34" />
    </Window.Resources>
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="25*" />
            <RowDefinition Height="215*" />
        </Grid.RowDefinitions>
        <Rectangle Name="TitleBar" HorizontalAlignment="Stretch" Margin="0,0,0,0"
            Stroke="Black" Fill="Green" VerticalAlignment="Stretch" />
        <Grid HorizontalAlignment="Stretch" Margin="0,0,130,2" Name="ButtonBrowse">
            <Button Height="20" Width="23" HorizontalAlignment="Right" Margin="0,1,1,0"
                Name="ButtonClose" VerticalAlignment="Top">
            </Button>
            <Image Margin="0,0,0,0" Name="Image2" Stretch="Fill" Source="/Resources/
                20by_Exit.JPG" />
        </Grid>
        <Button Height="20" Width="20" HorizontalAlignment="Right" Margin="0,1,25,0"
            Name="ButtonMax" VerticalAlignment="Top">
            <Image Margin="0,0,0,0" HorizontalAlignment="Center" Name="Image3"
                Stretch="Fill" Source="/Resources/20by_Max.JPG" />
        </Button>
        <Button Height="20" Width="20" HorizontalAlignment="Right" Margin="0,1,47,0"
            Name="ButtonMin" VerticalAlignment="Top">
            <Image Margin="0,0,0,0" Name="Image4" Stretch="Fill" Source="/Resources/
                20by_Min.JPG" />
        </Button>
        <Image Grid.Row="1" Margin="0,0,0,0" Name="Image1" Stretch="Uniform" />
        <StackPanel Background="Transparent" VerticalAlignment="Center"
            Margin="0,125,0,0" HorizontalAlignment="Right" Name="PanelRow1"
            Visibility="Hidden">
            <Button Grid.Row="1" Width="75" Clip="{StaticResource RoundPanel}"
                HorizontalAlignment="Right" Height="75" Name="ButtonNext"
                VerticalAlignment="Stretch" Visibility="Hidden">
                <Image Margin="0,0,0,0" Stretch="Fill" Source="/Resources/
                    RightArrow.jpg" />
            </Button>
        </StackPanel>
        <StackPanel Background="Transparent" VerticalAlignment="Center"
            Margin="25,0,0,0" Height="75" Name="StackPanelPrev" Grid.Row="1"
            HorizontalAlignment="Left" Width="75" Clip="{StaticResource RoundPanel}">
            <Button Grid.Row="1" HorizontalAlignment="Left" VerticalAlignment="Center"
                Name="ButtonPrev" Height="75" Width="75" Visibility="Hidden">
                <Image Margin="0,0,0,0" Stretch="Fill" Source="/Resources/leftArrow.jpg" />
            </Button>
        </StackPanel>
        <StackPanel>
            <Thumb Name="ThumbResize" Grid.Row="1" Cursor="ScrollAll"
                Background="{StaticResource
                ResizeImage}" Height="20" Width="20" HorizontalAlignment="Right" Margin="0,0,0,0"
                VerticalAlignment="Bottom" />
        </StackPanel>
    </Grid>
</Window>
```

接下来，测试运行应用程序。图 17-11 显示了鼠标悬停在 Next 按钮上的应用程序，导致该按钮出现。

这完成了 ProVB_WPF_Step2 项目中代码的步骤。下一步是分离出 ProVB_WPF_Step2 所关注的自定义窗口框架。这可以作为一组可跨多个不同应用程序重用的基础窗口类。你可以利用主应用程序窗口，并将与显示图像相关的当前逻辑移动到用户控件中。

![](img/855329d412afe94041d9d66af91073f1_688_0.png)

图 17-11

## WPF 用户控件

关于 WPF 中可用的特定控件，你在本章中已经看到有几个可用，尽管即使是看似熟悉的按钮等控件也可能无法按预期工作。WPF 控件需要适应与旧 Windows Forms 模型不同的范式。在那个模型中，控件可以与数据关联，并且在某些情况下可以对其外观和感觉进行轻微自定义。与 WPF 不同，旧模型使用网格的概念。但是，它与旧的 Windows Forms DataGridView 控件不相似。WPF 网格是一个更通用的网格，使你能够真正自定义其行为的几乎每个方面。

WPF 目标的一部分是使你的应用程序将在哪个环境（Web 或桌面）下工作变得无关紧要。对我们中的大多数人来说，代码要么是 WPF 桌面应用程序，要么是在 Web 上运行的 Silverlight。因此，在大多数情况下，你希望使 XAML 可移植。

Page 控件当然是基于 WPF 的 Web 应用程序的基础 UI 元素，因此很容易看出这种内容区域范式如何支持两种不同用户界面实现的分层。定义用户界面的基础元素后，你可以利用用户控件，它们在桌面或浏览器中同样适用。当然，除非你利用服务，否则创建如此灵活的应用程序会更具挑战性。换句话说，你可能不针对文件系统，而是针对数据库或 Web 服务。无论哪种情况，应用程序都可以托管在本地文件系统上。当应用程序在本地计算机上运行时，它可以将页面封装在窗口控件中；当在浏览器中托管时，它可以在 Page 框架内使用相同的用户控件。

除了一些标准用户界面控件外，WPF 工具箱包含几乎所有在其他基于 Windows 的用户界面模型中可找到的控件，例如选项卡、工具栏、工具提示、文本框、下拉列表、展开器等等。还应注意，WPF 命名空间包含多个图形、墨迹，甚至数据和数据绑定控件。

因此，使用 WPF 的关键是采用这些基本控件，并使用 WPF 用户控件项目来创建构建块，然后使用这些构建块来创建自定义用户界面。如果本章中的示例证明了什么，那就是修改 XAML 是多么耗时。如果你打开 ProVB_WPF_Step3，你会发现，这正是 ProVB_WPF_Step2 中所有图像处理所做的操作。

新创建的用户控件名为 ImageRotator。此控件不仅包含 Image 控件以及与移动到下一张和上一张图像相关的按钮，还包含用于选择正确文件夹的按钮。实现此控件所做的主要更改涉及该按钮。图 17-12 显示了设计器中的更新控件。

