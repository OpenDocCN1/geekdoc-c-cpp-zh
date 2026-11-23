

## 摄像机

需要一个摄像机配合 3-D 模型才能看到内容。示例使用 `PerspectiveCamera`，它具有位置和观察方向。将摄像机位置向左移动会使模型向右移动，反之亦然。改变摄像机的 y 位置，模型会显得更大或更小。使用此摄像机，模型越远，显示得越小：

```
<Viewport3DCamera>
    <PerspectiveCamera Position="0,0.25" LookDirection="15,6,-50" />
</Viewport3DCamera>
```

代码片段 3DDemo/MainWindow.xaml

WPF 还具有 `OrthographicCamera`，场景中没有地平线，因此元素即使远离也不会改变大小。使用 `MatrixCamera`，可以精确指定摄像机的行为。

## 灯光

没有灯光就是一片黑暗。3-D 场景需要灯光才能使模型可见。有多种可用的灯光。`AmbientLight` 均匀照亮场景。`DirectionalLight` 是向一个方向发光的灯光，类似于阳光。`PointLight` 在空间中有一个位置，向所有方向发光。`SpotLight` 也有一个位置，但使用圆锥进行照明。

示例代码使用一个带有位置、方向和圆锥角度的 `SpotLight`：

```
<ModelVisual3D>
    <ModelVisual3D.Content>
        <SpotLight Color="White" InnerConeAngle="20" OuterConeAngle="60"
            Direction="15,6,-50" Position="0,0.25" />
    </ModelVisual3D.Content>
</ModelVisual3D>
```

## 旋转

要使模型呈现 3-D 效果，应当能够旋转。对于旋转，使用 `RotateTransform3D` 元素来定义旋转中心和旋转角度：

```
<Model3DGroup>
    <RotateTransform3D CenterX="0" CenterY="0" CenterZ="0">
        <RotateTransform3D.Rotation>
            <AxisAngleRotation3D x:Name="angle" Axis="-1,-1,-1"
                Angle="70" />
        </RotateTransform3D.Rotation>
    </RotateTransform3D>
</Model3DGroup>
```

要对完成的模型运行旋转，由事件触发器启动动画。动画会连续更改 `AxisAngleRotation3D` 元素的 `Angle` 属性：

```
<Window.Triggers>
    <EventTrigger RoutedEvent="Window.Loaded">
        <BeginStoryboard>
            <Storyboard>
                <DoubleAnimation From="0" To="360" Duration="0:00:10"
                    Storyboard.TargetName="angle"
                    Storyboard.TargetProperty="Angle"
                    RepeatBehavior="Forever" />
            </Storyboard>
        </BeginStoryboard>
    </EventTrigger>
</Window.Triggers>
```

运行应用程序后，你将在图 35-37 中看到输出。

![](img/70ec1e507fa16a933b9a183760a019c9_1094_0.png)

图 35-37

## 摘要

在本章中，你初步了解了 WPF 的许多功能。WPF 使开发人员和设计师之间的工作分离变得容易。所有 UI 功能都可以使用 XAML 创建，功能则通过代码隐藏实现。

你已看到许多控件和容器，它们都基于矢量图形。由于矢量图形，WPF 元素可以缩放、剪切和旋转。由于内容控件的内容灵活性，事件处理机制基于冒泡事件和隧道事件。

有多种画笔可用于绘制元素的背景和前景。你可以使用纯色画笔、线性或径向渐变画笔，也可以使用可视化画笔来实现反射或显示视频。

样式和模板允许你自定义控件的外观。触发器允许你动态更改 WPF 元素的属性。可以通过为 WPF 控件的属性值设置动画来轻松实现动画。

下一章将继续介绍 WPF，展示数据绑定、命令、导航以及更多功能。

## 使用 WPF 的业务应用程序

### 本章内容？

- 绑定到元素、对象、列表和 XML 的数据绑定
- 值转换和验证
- 命令
- 使用 TreeView 显示层次结构数据
- 使用 DataGrid 显示和分组数据

在上一章中，你阅读了 WPF 的一些核心功能。在本章中，WPF 的探索之旅继续。在这里，你将阅读创建完整应用程序的重要方面，例如数据绑定和命令处理，以及新的 DataGrid 控件。数据绑定是将 .NET 类中的数据带入用户界面并允许用户更改数据的重要概念。命令允许将 UI 中的事件映射到代码。与事件模型相比，这在 XAML 和代码之间提供了更好的分离。TreeView 和 DataGrid 控件是用于显示绑定数据的 UI 控件。

## 数据绑定

与以前的技术相比，WPF 数据绑定迈出了巨大的一步。数据绑定将数据从 .NET 对象获取到 UI，或者反之。简单对象可以绑定到 UI 元素、对象列表，也可以绑定到 XAML 元素本身。使用 WPF 数据绑定，目标可以是 WPF 元素的任何依赖属性，CLR 对象的每个属性都可以作为源。由于 WPF 元素是作为 .NET 类实现的，每个 WPF 元素也可以作为源。有关源和目标之间的连接，请参见图 36-1。Binding 对象定义了连接。

![](img/70ec1e507fa16a933b9a183760a019c9_1096_0.png)

图 36-1

绑定支持目标和源之间的多种绑定模式。绑定可以是单向的，即源信息传递到目标，但如果用户在用户界面中更改信息，源不会更新。要更新源，需要双向绑定。

下表显示了绑定模式及其要求。

| 绑定模式 | 说明 |
|---|---|
| One-time | 数据从源传递到目标，仅在应用程序启动或数据上下文更改时发生一次。在这里，你获得数据的快照。 |
| One-way | 绑定从源传递到目标。这对于只读数据很有用，因为无法从用户界面更改数据。要获取用户界面的更新，源必须实现 INotifyPropertyChanged 接口。 |
| Two-way | 使用双向绑定，用户可以从 UI 更改数据。绑定双向发生——从源到目标，以及从目标到源。源需要实现读/写属性，以便更改可以从 UI 更新到源。 |
| One-way-to-source | 使用单向到源绑定，如果目标属性更改，源对象将被更新。 |

WPF 数据绑定除了绑定模式之外还涉及许多方面。本节详细介绍了绑定到 XML 元素、绑定到简单 .NET 对象以及绑定到列表。使用更改通知，UI 会随绑定对象的更改而更新。你将阅读如何从对象数据提供程序和直接从代码中获取数据。多绑定和优先级绑定演示了不同于默认绑定的不同绑定可能性。你还将阅读如何动态选择数据模板以及验证绑定值。

让我们从 BooksDemo 示例应用程序开始。

## BooksDemo 应用程序

在本节中，你将创建一个名为 BooksDemo 的新 WPF 应用程序，以在本章中用于数据绑定和命令。

更改 XAML 文件 MainWindow.xaml 并添加 DockPanel、ListBox、Hyperlink 和 TabControl：

```
<Window x:Class="Wrox.ProCSharp.WPF.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="400" Width="600">
    <DockPanel>
    <ListBox DockPanel.Dock="Left" Margin="5" MinWidth="120">
    <ListBoxItem>
    <Hyperlink Click="OnShowBook">Show Book</Hyperlink>
    </ListBoxItem>
    </ListBox>
    <TabControl Margin="5" x:Name="tabControl">
    </TabControl>
    </DockPanel>
</Window>
```

代码片段 BooksDemo/MainWindow.xaml

现在添加一个名为 BookUC 的 WPF 用户控件。此用户控件包含一个 DockPanel、一个带有多个行和列的 Grid、一个 Label 和 TextBox 控件：

