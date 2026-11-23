
面板。为了更轻松地区分，为各个区域指定了不同的颜色（代码文件 LayoutDemo/DockPanel/Window.xaml）：

```
<Window x:Class="LayoutDemo.DockPanelWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="DockPanel Window" Height="300" Width="300">
  <DockPanel>
    <Border Height="25" Background="AliceBlue" DockPanel.Dock="Top">
      <TextBlock ... />
    </Border>
    <Border Height="25" Background="Aqua" DockPanel.Dock="Top">
      <TextBlock ... />
    </Border>
    <Border ... Ribbon ...>
      <TextBlock ... />
    </Border>
    <Border Height="30" Background="LightSteelBlue" DockPanel.Dock="Bottom">
      <TextBlock ... />
    </Border>
    <Border Height="80" Background="Azure" DockPanel.Dock="Left">
      <TextBlock ... />
    </Border>
    <Border Background="HotPink">
      <TextBlock ... Remaining Part ... />
    </Border>
  </DockPanel>
</Window>
```

![](img/9fdff676649c44eb6299d9627f96c2c3_1129_0.png)

图 35-16

## Grid

使用 Grid，您可以使用行和列来排列控件。对于每个列，您可以指定一个 ColumnDefinition。对于每个行，您可以指定一个 RowDefinition。以下示例代码（代码文件 LayoutDemo/GridWindow.xaml）列出了两列和三行。对于每个列和行，您可以指定宽度和高度。ColumnDefinition 具有 Width 属性；RowDefinition 具有 Height 属性。您可以以像素、厘米、英寸或点为单位提供宽度和高度，或将其设置为 Auto 以根据内容确定大小。Grid 还允许星号大小调整，行和列的空间根据可用空间以及相对于其他行和列的比例来计算。在为列提供可用空间时，您可以将宽度属性设置为 *。要使另一列的大小加倍，请指定 2*。示例代码定义了两列和三行，但未对列和行定义定义其他设置；默认值为星号大小调整。

```
<Window x:Class="LayoutDemo.GridWindows"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Grid Window" Height="300" Width="300">
  <Grid Grid.IsSharedSizeScope="True">
    <Grid.ColumnDefinitions>
      <ColumnDefinition />
      <ColumnDefinition />
    </Grid.ColumnDefinitions>
    <Grid.RowDefinitions>
      <RowDefinition />
      <RowDefinition />
      <RowDefinition />
      <RowDefinition />
    </Grid.RowDefinitions>
    <Grid.RowDefinitions>
      <RowDefinition Height="*" />
      <RowDefinition Height="Auto" />
      <RowDefinition Height="2*" />
    </Grid.RowDefinitions>
    <Label Grid.Column="0" Grid.Row="0" HorizontalAlignment="Center" VerticalAlignment="Center" Content="Title" />
    <Label Grid.Column="0" Grid.Row="1" VerticalAlignment="Center" Content="Firstname:" Margin="10" />
    <TextBox Grid.Column="1" Grid.Row="1" Width="100" Height="30" />
    <Label Grid.Column="0" Grid.Row="2" VerticalAlignment="Center" Content="Lastname:" Margin="10" />
    <TextBox Grid.Column="1" Grid.Row="2" Width="100" Height="30" />
  </Grid>
</Window>
```

在网格中排列控件的结果如图 35-17 所示。为了更轻松地查看列和行，属性 ShowGridLines 设置为 true。

![](img/9fdff676649c44eb6299d9627f96c2c3_1130_0.png)

图 35-17

> 注意 对于每个单元格大小相同的网格，您可以使用 UniformGrid 类。

## 样式和资源

您可以通过设置属性（例如 FontSize 和 Background）来定义 WPF 元素的外观和感觉，使用 Button 元素（代码文件 StylesAndResources/MainWindow.xaml）：

```
<Button Width="150" FontSize="12" Background="AliceBlue" Content="Click Me!" />
```

与其为每个元素定义外观和感觉，不如定义存储在资源中的样式。要完全自定义控件的外观，可以使用模板并将其添加到资源中。

### 样式

控件的 Style 属性可以分配给带有关联设置器的 Style 元素。Setter 元素定义 Property 和 Value 属性，并将指定属性设置为某个值。在以下示例中（代码文件 StylesAndResources/MainWindow.xaml），设置了 Background、FontSize 和 FontWeight 属性。Style 设置为 TargetType Button，以便可以直接访问 Button 的属性。如果未设置样式的 TargetType，则可以通过 Button.Background、Button.FontSize 访问属性。如果需要设置不同元素类型的属性，这尤其重要。

```
<Button Width="150" Content="Click Me!">
    <Button.Style>
        <Style TargetType="Button">
            <Setter Property="Background" Value="Yellow" />
            <Setter Property="FontSize" Value="14" />
            <Setter Property="FontWeight" Value="Bold" />
        </Style>
    </Button.Style>
</Button>
```

直接使用 Button 元素设置 Style 对样式共享帮助不大。样式可以放入资源中。在资源中，您可以将样式分配给特定元素，将样式分配给某一类型的所有元素，或为样式使用键。要将样式分配给某一类型的所有元素，请使用 Style 的 TargetType 属性，并通过指定 x:Type 标记扩展 {x:Type Button} 将其分配给 Button。要定义需要引用的样式，必须设置 x:Key：

```
<Window.Resources>
    <Style TargetType="{x:Type Button}">
        <Setter Property="Background" Value="LemonChiffon" />
        <Setter Property="FontSize" Value="18" />
    </Style>
    <Style x:Key="ButtonStyle">
        <Setter Property="Button.Background" Value="Red" />
        <Setter Property="Button.Foreground" Value="White" />
        <Setter Property="Button.FontSize" Value="18" />
    </Style>
</Window.Resources>
```

在以下 XAML 代码中，第一个按钮（未在元素属性中定义样式）将获取为 Button 类型定义的样式。对于下一个按钮，Style 属性通过 StaticResource 标记扩展设置为 {StaticResource ButtonStyle}，而 ButtonStyle 指定先前定义的样式资源的键值，因此此按钮具有红色背景和白色前景：

```
<Button Width="200" Content="Uses named style"
    Style="{StaticResource ButtonStyle}" Margin="3" />
```

与其将按钮的 Background 设置为单个值，不如做更多操作。您可以将 Background 属性设置为带有渐变色定义的 LinearGradientBrush：

```
<Style x:Key="VumaButtonStyle">
    <Setter Property="Button.FontSize" Value="22" />
    <Setter Property="Button.Background" Value="White" />
    <Setter Property="Button.Foreground" Value="White" />
    <Setter.Value>
        <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
            <GradientStop Offset="0.0" Color="LightCyan" />
            <GradientStop Offset="0.14" Color="Cyan" />
            <GradientStop Offset="0.7" Color="DarkCyan" />
        </LinearGradientBrush>
    </Setter.Value>
    </Setter>
</Style>
```

本示例中的下一个按钮具有花哨的样式，其中青色应用为线性渐变：

```
<Button Width="200" Content="Fancy button style"
    Style="{StaticResource FancyButtonStyle}" Margin="3" />
```

样式提供一种继承机制。一个样式可以基于另一个样式。样式 AnotherButtonStyle 基于样式 FancyButtonStyle。它使用基样式（通过 BasedOn 属性引用）定义的所有设置，但 Foreground 属性除外——该属性设置为 LinearGradientBrush：

```
<Style x:Key="AnotherButtonStyle" BasedOn="{StaticResource FancyButtonStyle}"
    TargetType="Button">
    <Setter Property="Foreground">
        <Setter.Value>
            <LinearGradientBrush>
                <GradientStop Offset="0.2" Color="White" />
                <GradientStop Offset="0.5" Color="LightYellow" />
                <GradientStop Offset="0.9" Color="Orange" />
            </LinearGradientBrush>
        </Setter.Value>
    </Setter>
</Style>
```

最后一个按钮应用了 AnotherButtonStyle：

```
<Button Width="200" Content="Style inheritance"
    Style="{StaticResource AnotherButtonStyle}" Margin="3" />
```

对所有这些按钮进行样式设置后的结果如图 35-18 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_1132_0.png)

图 35-18

### 资源

如您在样式示例中所见，样式通常存储在资源中。您可以在资源中定义任何可冻结元素。例如，先前为按钮背景样式创建的画笔本身可以定义为资源，因此您可以在需要画笔的任何地方使用它。

以下示例（代码文件 StylesAndResources/ResourcesDemo.xaml）在 StackPanel 资源中定义了键名为 MyGradientBrush 的 LinearGradientBrush。button1 通过使用 StaticResource 标记扩展将 Background 属性分配给资源 MyGradientBrush。图 35-19 显示了此 XAML 代码的输出：

```
<StackPanel x:Name="myContainer">
    <StackPanel.Resources>
        <LinearGradientBrush x:Key="MyGradientBrush" StartPoint="0,0"
            EndPoint="0,3.14">
            <GradientStop Offset="0.0" Color="LightCyan" />
            <GradientStop Offset="0.14" Color="Cyan" />
            <GradientStop Offset="0.7" Color="DarkCyan" />
        </LinearGradientBrush>
    </StackPanel.Resources>
    <Button Width="200" Height="50" Foreground="White" Margin="5"
        Background="{StaticResource MyGradientBrush}" Content="Click Me!" />
</StackPanel>
```

![](img/9fdff676649c44eb6299d9627f96c2c3_1132_1.png)
