

## DockPanel 控件

现代业务应用程序通常会为其控件使用某种停靠布局。工具栏可能停靠在窗口的顶部或侧边，状态栏可能停靠在底部，等等。WPF 中的 DockPanel 提供了将控件停靠到窗口四个边之一的功能。

如果我们需要创建一个窗口，其中工具栏停靠在窗口的顶部和左侧，而屏幕的其余部分由画布占据，则执行以下操作：

点击此处查看代码图片

```
<Window x:Class="ContosoAvalon.DockPanel"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="DockPanel" Height="300" Width="300">
    <DockPanel Name="dockpanel1">
        <ToolBar DockPanel.Dock="Top">
            <Button
            BorderBrush="Black">Button1</Button>
        </ToolBar>
        <ToolBar DockPanel.Dock="Left" MaxWidth="75">
            <Button
            BorderBrush="Black">Button2</Button>
        </ToolBar>
        <Canvas>
            <TextBlock>Canvas</TextBlock>
        </Canvas>
    </DockPanel>
</Window>
```

使用 DockPanel，您可以在某个停靠位置放置多个元素。图 21.11 显示了在窗口中停靠的六个区域：其中三个停靠在左侧，三个停靠在顶部。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1041_0.png)

图 21.11 在 DockPanel 中停靠控件。

以下是匹配的 XAML。

点击此处查看代码图片

```
<Window x:Class="ContosoAvalon.DockPanel"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="DockPanel" Height="300" Width="300">
    <DockPanel Name="dockPanel1">
        <Button DockPanel.Dock="Left">Left 1</Button>
        <Button DockPanel.Dock="Left">Left 2</Button>
        <Button DockPanel.Dock="Left">Left 3</Button>
        <Button DockPanel.Dock="Top">Top 1</Button>
        <Button DockPanel.Dock="Top">Top 2</Button>
        <Button DockPanel.Dock="Top">Top 3</Button>
    </DockPanel>
</Window>
```

DockPanel 内的所有元素都会调整大小，使其保持在指定的停靠位置，并且完全“填充”它们停靠的窗口边缘。

## Grid 控件

Grid 面板用于行和列布局，类似于 HTML 表或 WinForms 中的 TableLayoutPanel 控件。

Grid 控件的一个常见用途是与对话框或数据输入窗体一起使用，其中标签和值并排且逐行存在；我们可以使用网格中的列水平对齐项目，使用行垂直对齐项目。

通过使用 Grid.ColumnDefinitions 元素在网格中创建列。例如，此 XAML 片段将创建一个包含三列的网格。

点击此处查看代码图片

```
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition></ColumnDefinition>
        <ColumnDefinition></ColumnDefinition>
        <ColumnDefinition></ColumnDefinition>
    </Grid.ColumnDefinitions>
</Grid>
```

类似地，Grid.RowDefinitions 元素定义网格中的行。

点击此处查看代码图片

```
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition></RowDefinition>
        <RowDefinition></RowDefinition>
        <RowDefinition></RowDefinition>
    </Grid.RowDefinitions>
</Grid>
```

WPF 设计器还具有交互功能，允许添加、删除和调整行和列的大小。图 21.12 显示了放置在窗口中的三列八行网格。请注意，设计器显示了划分行和列的网格线，并且在 Grid 控件的顶部和左侧有阴影边框区域。此边框区域显示列或行的当前大小（宽度或高度），并用于在网格中创建新行或列。将鼠标光标移动到网格的顶部边框区域或左侧边框区域时，会出现一个可视的“插入符”和一条线；这为在网格中插入新行或列提供了可视线索。只需单击，Visual Studio 就会为您创建新行或新列。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1043_0.png)

图 21.12 在设计器中使用 Grid 控件。

我们还可以拖动行或列线来增加或减少行或列的大小，并可以使用大小下拉框（再次，请参阅图 21.12）在星号、像素和自动大小模式之间切换。（我们将在本章后面的示例应用程序演示中更详细地介绍这些内容。）

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1044_0.png)

图 21.13 使用 Grid 控件的行和列实现对话框。

图 21.13 所示的对话框可以使用 Grid 面板轻松实现；XAML 如清单 21.1 所示。可以说，Grid 控件是几乎所有布局场景中最灵活、最相关的面板控件。出于此原因，当您将新窗口项目项添加到 WPF 项目时，窗口默认已经包含一个 Grid 控件。

清单 21.1 使用 Grid 面板实现对话框

点击此处查看代码图片

```
<Window x:Class="ContosoAvalon.Grid"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
Title="Grid" Height="300" Width="300">
<Grid>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="80">
</ColumnDefinition>
<ColumnDefinition Width="*">
</ColumnDefinition>
<ColumnDefinition Width="*">
</ColumnDefinition>
</Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
<RowDefinition></RowDefinition>
</Grid.RowDefinitions>
<Label Grid.Column="0" Grid.Row="0">Name:
</Label>
<Label Grid.Column="0" Grid.Row="1">Street:
</Label>
<Label Grid.Column="0" Grid.Row="2">City:
</Label>
<Label Grid.Column="0" Grid.Row="3">State:
</Label>
<Label Grid.Column="0" Grid.Row="4">Postal code:
</Label>
<Label Grid.Column="0" Grid.Row="5">Date Hired:
</Label>
<TextBox Margin="5,5" BorderBrush="Gray"
Grid.Column="1" Grid.Row="0"
Grid.ColumnSpan="2"></TextBox>
<TextBox Margin="5,5" BorderBrush="Gray"
Grid.Column="1" Grid.Row="1"
Grid.ColumnSpan="2"></TextBox>
<TextBox Margin="5,5" BorderBrush="Gray"
Grid.Column="1" Grid.Row="2"
Grid.ColumnSpan="2"></TextBox>
<ComboBox Margin="5,5" Grid.Column="1"
Grid.Row="3"></ComboBox>
<TextBox Margin="5,5" BorderBrush="Gray"
Grid.Column="1" Grid.Row="4">
</TextBox>
<Label Grid.Column="1" Grid.Row="5">{Date}</Label>
<Button Margin="5,5" Grid.Column="1"
Grid.Row="6">OK</Button>
<Button Margin="5,5" Grid.Column="2"
Grid.Row="6">Cancel</Button>
</Grid>
</Window>
```

在此 XAML 中有三点需要注意：

- 我们使用了列跨度的概念，以便控件按我们想要的方式排列。
- 我们在子元素上使用 Margin 属性，为每个标签、文本框等留出一些空间。如果未指定边距，每个控件都会自动填充其所在单元格的边界，这意味着控件之间（无论是水平还是垂直）完全没有边框或间隙。
- 在网格的列定义中，我们使用星号表示比例大小。换句话说，第二列和第三列将在第一列呈现后平分剩余的所有空间。我们可以通过包含一个数字来调整比例“比率”（例如，`ColumnDefinition.Width="2*"`）。我们将在本章后面构建示例应用程序时详细介绍网格大小调整。

## StackPanel 控件

StackPanel 控件为其子元素实现垂直或水平堆叠布局。与 Grid 控件相比，这是一个支持微调较少的简单面板。您可以使用 Orientation 属性选择水平或垂直堆叠子元素，然后面板会处理其他所有事项。StackPanel 内的每个元素都会调整大小/缩放，以适应面板的高度（如果垂直堆叠）或宽度（如果水平堆叠）。由于控件的简单性，XAML 也很简单。在此，我们垂直堆叠了多个复选框、标签、按钮和文本框（参见图 21.14）。

点击此处查看代码图片

```
<StackPanel>
<Label>Format Options:</Label>
<CheckBox Margin="4" Height="16"
Name="checkBox1">Perform Fast Format</CheckBox>
<CheckBox Margin="4" Height="16"
Name="checkBox2">Verify After Format</CheckBox>
<CheckBox Margin="4" Height="16"
Name="checkBox3">Enable Large Partition
Support</CheckBox>
<Label>Drive Label:</Label>
<TextBox Margin="10,0" BorderBrush="Gray"
Height="23" Name="comboBox2" />
<Button Margin="80, 20" Height="23" Name="button1"
>Format</Button>
</StackPanel>
```

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1046_0.png)

图 21.14 StackPanel 的实际应用。

另一个类似的面板是 WrapPanel。这本质上是一个 StackPanel，具有额外的行为，即在面板边界内没有足够空间显示子元素时，将子元素换行到额外的行或列中。参见

