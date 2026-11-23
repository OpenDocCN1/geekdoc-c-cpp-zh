

Silverlight 网格与 HTML 网格开始出现差异的地方在于，你不必将控件放在某个东西内部，例如 XAML 中的 `<td>`；你只需在控件上设置 `Grid.Column` 和 `Grid.Row` 属性即可。例如，如果你想将按钮放在第二行第三列，可以这样设置：

```
<UserControl x:Class="SilverlightApplication1.SilverlightControl1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <Grid x:Name="LayoutRoot" Background="White">
        <Grid.RowDefinitions>
            <RowDefinition Height="50*" />
            <RowDefinition Height="50*" />
            <RowDefinition Height="50*" />
            <RowDefinition Height="50*" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="100*" />
            <ColumnDefinition Width="100*" />
            <ColumnDefinition Width="100*" />
            <ColumnDefinition Width="100*" />
        </Grid.ColumnDefinitions>
        <Button Content="Button" Grid.Column="2" Grid.Row="1" />
    </Grid>
</UserControl>
```

来自 SilverlightControl1.xaml 的代码片段

这里，`Grid.Column` 和 `Grid.Row` 是从零开始的索引。除了以这种方式设置按钮的位置之外，布局管理器会让你的按钮填充网格的指定单元格。你的按钮应该看起来如图 19-6 所示。

![](img/855329d412afe94041d9d66af91073f1_730_0.png)

### 图 19-6

另外两个控件放置选项是 `Grid.ColumnSpan` 和 `Grid.RowSpan` 属性。这些属性可用于使控件分别跨越多个列或行。例如，你可以将前面示例中的按钮定义如下：

```
<UserControl x:Class="SilverlightApplication1.SilverlightControl1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <Grid x:Name="LayoutRoot" Background="White">
        <Grid.RowDefinitions>
            <RowDefinition Height="50" />
            <RowDefinition Height="50" />
            <RowDefinition Height="50" />
            <RowDefinition Height="50" />
            <RowDefinition Height="50" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="100" />
            <ColumnDefinition Width="100" />
            <ColumnDefinition Width="100" />
            <ColumnDefinition Width="100" />
        </Grid.ColumnDefinitions>
        <ContentControl Content="Button" Grid.Column="2" Grid.Row="1"
            Grid.ColumnSpan="2" Grid.RowSpan="2" />
    </Grid>
</UserControl>
```

来自 SilverlightControl1.xaml 的代码片段

Grid 控件还提供比例大小调整，因此你可以按比例设置网格的行和列。要启用比例大小调整，只需将 Height 或 Width 设置为类似 2* 的值，这指定给定列应为设置为 1* 的其他列大小的两倍。例如，你可以这样定义网格的行和列：

```
<UserControl x:Class="SilverlightApplication1.SilverlightControl1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <Grid x:Name="LayoutRoot" Background="White">
        <Grid.RowDefinitions>
            <RowDefinition Height="1*" />
            <RowDefinition Height="1*" />
            <RowDefinition Height="2*" />
            <RowDefinition Height="2*" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="1*" />
            <ColumnDefinition Width="2*" />
            <ColumnDefinition Width="2*" />
        </Grid.ColumnDefinitions>
        <Button Content="Button" Grid.Column="2" Grid.Row="1"
            Grid.ColumnSpan="2" Grid.RowSpan="2" />
    </Grid>
</UserControl>
```

来自 SilverlightControl1.xaml 的代码片段

前面的代码将生成类似图 19-7 所示的布局。

![](img/855329d412afe94041d9d66af91073f1_732_0.png)

### 图 19-7

如你所见，Grid 控件功能强大；但它不仅限于列和行结构。Grid 控件可以提供而其他布局控件无法提供的一件事是锚定。如你在第 15 章中所见，锚定对于将控件放置在可能调整大小的用户控件上非常有用。例如，如果你想将按钮放在网格中央，可以这样定义它：

```
<UserControl x:Class="SilverlightApplication1.SilverlightControl1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <Grid x:Name="LayoutRoot" Background="White">
        <Button Content="Button" Width="100" Height="30" HorizontalAlignment="Center"
            VerticalAlignment="Center" />
    </Grid>
</UserControl>
```

将按钮居中后，你可以将 `HorizontalAlignment` 选项设置为 Center、Left、Right 或 Stretch；并可以将 `VerticalAlignment` 选项设置为 Center、Top、Bottom 或 Stretch。这将相对于 Grid 控件放置你的按钮。这非常适合将控件放置在右下角，但有时你可能不希望它直接贴底且完全靠右。这时就要用到边距了。例如，如果你想将按钮放在右下角，并从底部和右侧分别偏移 12 像素，可以这样定义它：

```
<UserControl x:Class="SilverlightApplication1.SilverlightControl1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <Grid x:Name="LayoutRoot" Background="White">
        <Button Content="Button" Width="100" Height="30" HorizontalAlignment="Right" VerticalAlignment="Bottom" Margin="0,0,12,12" />
    </Grid>
</UserControl>
```

来自 SilverlightControl1.xaml 的代码片段

从你所见的 Grid 控件功能来看，它应该能适应大多数情况。然而，尽管它可能是最常用的布局控件，但它不是唯一的选择，也不适合每种情况。

## StackPanel

网格中一个经常被忽略的方面是，它没有提供一种优化的方式来放置实际堆叠的控件。当你希望以行或列的方式将项目并排或上下排列时，StackPanel 控件最常被使用。与 Grid 不同，StackPanel 不必定义行和列；它只需设置 Orientation 值。Orientation 值可以设置为 Horizontal 或 Vertical。

你可以使用 StackPanel 定义诸如菜单之类的元素，并在其中放置多个按钮，如本示例所示：

```
<UserControl x:Class="SilverlightApplication1.SilverlightControl1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <StackPanel x:Name="LayoutRoot" Background="White">
        <Button Content="Menu Item 1" Width="100" Height="30" Margin="5" />
        <Button Content="Menu Item 1" Width="100" Height="30" Margin="5" />
        <Button Content="Menu Item 1" Width="100" Height="30" Margin="5" />
        <Button Content="Menu Item 1" Width="100" Height="30" Margin="5" />
    </StackPanel>
</UserControl>
```

来自 SilverlightControl1.xaml 的代码片段

这将创建一个堆叠面板，其中菜单项上下堆叠。或者，你可以通过设置 Orientation 属性使菜单项并排堆叠，如本示例所示：

```
<UserControl x:Class="SilverlightApplication1.SilverlightControl1"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400">
    <StackPanel x:Name="LayoutRoot" Background="White" Orientation="Horizontal">
        <Button Content="Menu Item 1" Width="100" Height="30" Margin="5" />
        <Button Content="Menu Item 1" Width="100" Height="30" Margin="5" />
        <Button Content="Menu Item 1" Width="100" Height="30" Margin="5" />
        <Button Content="Menu Item 1" Width="100" Height="30" Margin="5" />
    </StackPanel>
</UserControl>
```

来自 SilverlightControl1.xaml 的代码片段

