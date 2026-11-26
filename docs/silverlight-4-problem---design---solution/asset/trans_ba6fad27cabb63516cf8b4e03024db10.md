

```xml
TargetType="data_primitives:DataGridColumnHeader">
    <Grid Name="Root">
    <Grid.RowDefinitions>
    <RowDefinition Height="**" />
    <RowDefinition Height="**" />
    <RowDefinition Height="**" />
    <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
    <ColumnDefinition Width="Auto" />
    <ColumnDefinition Width="**" />
    <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>
    <Rectangle x:Name="Background"
    Stretch="Fill" Fill="#FF1F3B5D" Grid.RowSpan="2" />
    <Rectangle.Fill>
    <LinearGradientBrush StartPoint=".7,0" EndPoint=".7,1">
    <GradientStop Color="#FFFFFFFF" Offset=".015" />
    <GradientStop Color="#FF9FFFFFF" Offset=".375" />
    <GradientStop Color="#BE5FFFFFF" Offset=".6" />
    <GradientStop Color="#C6FFFFFF" Offset="1" />
    </LinearGradientBrush>
    </Rectangle.Fill>
    </Rectangle>
    <CheckBox x:Name="CheckAll" Grid.RowSpan="3"
    Style="{StaticResource DataGridCheckBox}"
    Checked="CheckAll_Checked" Unchecked="CheckAll_Checked" />
    <Rectangle Name="VerticalSeparator"
    Grid.RowSpan="2" Grid.Column="2" Width="1" VerticalAlignment="Stretch"
    Fill="{TemplateBinding SeparatorBrush}" Visibility="{TemplateBinding
    SeparatorVisibility}" />
    </Grid>
    </ControlTemplate>
    </Setter.Value>
    </Setter>
    </Style>
    <Style x:Key="DeleteSelectedStyle" TargetType="Button">
    <Setter Property="Content" Value="Delete Selected" />
    <Setter Property="HorizontalAlignment" Value="Right" />
    <Setter Property="Margin" Value="0,10,0,0" />
    </Style>
    <data:DataGrid x:Name="FoodLogGrid" Style="{StaticResource DataGrid}">
    <data:DataGrid.Columns>
    <data:DataGridTemplateColumn Header="Foods" HeaderStyle="{StaticResource
    DataGridColumnHeaderCentered)">
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=Food.name}"
            Style="{StaticResource FoodNameStyle}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=servings}"
            Style="{StaticResource DataGridTextBlockCentered}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
<data:DataGridTemplateColumn.CellEditingTemplate>
    <DataTemplate>
        <TextBox Text="{Binding Path=servings, Mode=TwoWay}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellEditingTemplate>
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=Food.serving_size}"
            Style="{StaticResource DataGridTextBlock}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=Food.calories}"
            Style="{StaticResource DataGridTextBlockCentered}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=Food.fat}"
            Style="{StaticResource DataGridTextBlockCentered}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
<data:DataGridTemplateColumn.CellTemplate>
    <DataTemplate>
        <TextBlock Text="{Binding Path=Food.carbohydrates}"
            Style="{StaticResource DataGridTextBlockCentered}" />
    </DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn Header="Pro" HeaderStyle="{StaticResource DataGridColumnHeaderCentered}">
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<TextBlock Text="{Binding Path=Food.protein}"
Style="{StaticResource DataGridTextBlockCentered}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
<data:DataGridTemplateColumn>
<data:DataGridTemplateColumn.CellTemplate>
<DataTemplate>
<CheckBox x:Name="DeleteEntry" Style="{StaticResource DataGridCheckBox}" />
</DataTemplate>
</data:DataGridTemplateColumn.CellTemplate>
</data:DataGridTemplateColumn>
</data:DataGrid.Columns>
</data:DataGrid>
```

DataGrid 中还使用了几个额外的样式，例如 DataGridCheckBox 样式和 DataGridTextBlockCentered。这些样式所做的只是确保列数据在容器中居中。

With the DataGrid declaration complete, it's time to turn your attention over to the right-click context menu that you want to appear whenever the user performs a right mouse click on the DataGrid control. To keep this simple, you should just add a new Canvas control with a Border and a few TextBlock controls. Context menus don't need to take up too much space and the only options you want in these menus are those that delete selected entries and cancel the display of the menu. Later on, this may prove to be a good place to add a print entries option as well but for now delete and cancel should be good. The following code shows the XAML for the context menu as well as the accompanying Style declarations.

![](img/48bd489c833bd759ce4dd6ba5f9656fe_232_0.png)

```xml
<Style x:Key="RightClickMenuStyle" TargetType="Canvas">
<Setter Property="Visibility" Value="Collapsed" />
<Setter Property="Width" Value="150" />
<Setter Property="Canvas.ZIndex" Value="100" />
</Style>
<Style x:Key="RightClickMenuItemStyle" TargetType="TextBlock">
<Setter Property="Margin" Value="5" />
<Setter Property="Cursor" Value="Hand" />
</Style>
<Style x:Key="RightClickMenuBorderStyle" TargetType="Border">
    <Setter Property="BorderThickness" Value="2" />
    <Setter Property="Margin" Value="5" />
    <Setter Property="HorizontalAlignment" Value="Left" />
    <Setter Property="VerticalAlignment" Value="Top" />
    <Setter Property="Canvas.Top" Value="0" />
    <Setter Property="Canvas.Left" Value="0" />
    <Setter Property="BorderBrush" Value="#FF000000" />
    <Setter Property="Background" Value="#FFFFFFFF" />
</Style>
<Canvas x:Name="RightClickMenu" Style="{StaticResource RightClickMenuStyle}">
    <Border x:Name="RightClickMenuBorder" Style="{StaticResource
RightClickMenuBorderStyle}" />
    <StackPanel>
        <TextBlock x:Name="DeleteEntryMenu"
            Text="Delete selected Entries" Style="{StaticResource RightClickMenuItemStyle}" />
        <TextBlock Text="Cancel" Style="{StaticResource RightClickMenuItemStyle}" />
    </StackPanel>
</Canvas>
```

### 代码片段 FoodLog.xaml

如您所见，这实际上没什么复杂的。也许最有趣的部分是，Canvas 控件的 Canvas.ZIndex 属性被设置为一个较高的数字，以便在上下文菜单可见时，它出现在 DataGrid 控件之上。在代码隐藏文件中，就在菜单变为可见之前，您会看到 Canvas 被扩展到与屏幕相同的高度和宽度，并且 Border 控件被重新定位，使其相对于 DataGrid 控件出现在鼠标光标旁边。显然，这是一个非常简单的上下文菜单，足以满足此应用程序的需求。但是，在您自己的应用程序中，您可能希望使用一些悬停画笔和各种 TextBlock 样式技术来对其进行美化。

好了，这就基本涵盖了所需的用户界面控件。图 5-2 显示了已创建一些食物日志条目的用户界面实际效果。图 5-3 显示了 AutoCompleteBox 也在正常工作。请注意，如果 GlobalCalendar 上的日期有有效的日志条目，则这些日期的背景会有所不同。

用户界面实现完成后，您现在可以转向数据库实现。食物日志页面设计要求创建几个新表，所以让我们开始吧。

