

## 1.8.2. 网格控件

网格控件定义了一个由列和行组成的灵活网格区域。网格的工作方式与表格略有不同。以下示例演示了如何通过指定 ShowGridLines、RowDefinitions、ColumnDefinitions、Width 和 Height 属性来创建网格。

### 网格控件 - XAML 代码

```
<DockPanel>
<Grid
    ShowGridLines="True"
    DockPanel.Dock="Top" Height="300">
    <Grid.RowDefinitions>
        <RowDefinition Height="29" />
        <RowDefinition Height="29" />
        <RowDefinition Height="29" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="80" />
        <ColumnDefinition Width="170" />
        <ColumnDefinition Width="80" />
        <ColumnDefinition Width="100*" />
    </ColumnDefinitions>
</Grid>
<StackPanel Orientation="Horizontal"
    DockPanel.Dock="Bottom">
<Button x:Name="buttonLoad" Width="50"
    Height="26" Content="Load" />
<TextBlock Text="" />
<Button x:Name="buttonSave" Width="50"
    Height="26" Content="Save" />
</StackPanel>
</DockPanel>
```

默认情况下，行和列将占用容纳给定行或列中任何单元格内最大内容所需的最少空间。

例如，有三行指定高度 <RowDefinition Height="29" />，有三列指定宽度 <ColumnDefinition Width="80" />。

> 注意：在 Grid 中定义的列和行可以利用 * 大小调整来按比例分配剩余空间。当 * 被选为行或列的高度或宽度时，该列或行将获得剩余可用空间的加权比例。

以下是包含四列和四行的 Grid 控件演示。

![](img/f685298421d5753c51fd9d68f58028f7_113_0.png)

Grid 包含一组 UIElement 对象或控件，它们通过指示行和列索引位于 Children 属性中，如下所示。

### Grid.Column 和 Row 属性 - XAML 代码

```
<TextBlock
    Name="textBlock1" Grid.Column="0"
    Height="23" Text="First Name"
    HorizontalAlignment="Left" Margin="12,6,0,0" VerticalAlignment="Top" />
<TextBlock
    Grid.Column="1" Grid.Row="0" Height="23" HorizontalAlignment="Left"
    Margin="11,3,0,0" Name="textBox1" VerticalAlignment="Top" Width="120"
    />
<TextBlock
    Grid.Row="1" Height="23" HorizontalAlignment="Left" Margin="12,6,0,0"
    Name="textBlock2" Text="Last Name" VerticalAlignment="Top"
    Grid.Column="0" />
<TextBox
    Grid.Column="1" Grid.Row="1" Height="23" Width="120"
    HorizontalAlignment="Left" Margin="11,4,0,0" Name="textBox2"
    VerticalAlignment="Top" />
<TextBlock
    Grid.Row="2" Height="23" HorizontalAlignment="Left" Margin="12,6,0,0"
    Name="textBlock3" Text="Email" VerticalAlignment="Top" />
<TextBlock
    Grid.Column="1" Grid.Row="2" Width="150" Height="23"
    HorizontalAlignment="Left" Margin="11,4,0,0" Name="textBox3"
    VerticalAlignment="Top" />
```

再次运行应用，你可以看到包含 TextBlock 和 TextBox 控件的四列四行 Grid 控件演示。

![](img/f685298421d5753c51fd9d68f58028f7_114_0.png)

在 Grid 控件中合并单元格时，可以使用 Grid.ColumnSpan 或 Grid.RowSpan 属性。

> 注意：Grid 是唯一能以这种方式分配空间的布局面板。

让我们添加最后一行并将前三列合并为一列，这样你就能看到 Grid 控件中的实际差异了。

### ColumnSpan 和 RowSpan 属性 - XAML 代码

```
<TextBlock
    Grid.ColumnSpan="3" Grid.Row="3"
    Height="23" HorizontalAlignment="Right"
    Margin="12,6,0,0" Name="textBlockSummary"
    Text="Grand Total Amount: "
    VerticalAlignment="Top" />
```

再次运行应用，你可以看到 TextBlock 控件位于合并后的三列上。

![](img/f685298421d5753c51fd9d68f58028f7_115_0.png)

## 1.8.3. 树视图控件

TreeView 控件表示一个以树结构显示层次数据的控件，其中包含可展开和折叠的项。

> 注意：TreeView 是一个 ItemsControl，这意味着它可以包含任何类型对象的集合（例如字符串、图像或面板）。

以下是使用 TreeViewItem 元素显示 3 个国家及其城市的示例。

### 树视图控件 - XAML 代码

```
<TreeView
    x:Name="treeViewCountry"
    Width="150" Height="Auto" Grid.Column="0"
    Grid.RowSpan="2" Grid.Row="2">
    <TreeViewItem Header="United States">
        <TreeViewItem Header="New York" />
        <TreeViewItem Header="Los Angeles" />
        <TreeViewItem Header="Chicago" />
    </TreeViewItem>
    <TreeViewItem Header="French">
        <TreeViewItem Header="Paris" />
        <TreeViewItem Header="Marseille" />
        <TreeViewItem Header="Lyon" />
        <TreeViewItem Header="Toulouse" />
    </TreeViewItem>
    <TreeViewItem>
        <TreeViewItem Header="United Kingdom">
            <TreeViewItem Header="London" />
            <TreeViewItem Header="Birmingham" />
            <TreeViewItem Header="Cambridge" />
            <TreeViewItem Header="Manchester" />
        </TreeViewItem>
    </TreeViewItem>
</TreeView>
```

以下插图显示了带有 3 个国家及其城市的简单 TreeView。

![](img/f685298421d5753c51fd9d68f58028f7_117_0.png)

以下示例演示如何为 SelectedItemChanged 事件指定事件处理程序，以获取所选城市名称。

### SelectedItemChanged 事件 – C# 代码

```
private void treeViewCountry_SelectedItemChanged (object sender,
    RoutedPropertyChangedEventArgs<object> e)
{
    // Get selected tree view item
    TreeViewItem item = (TreeViewItem) e.NewValue;
    if (item!=null)
    {
        textBlockTitle.Text =
            Convert.ToString (item.Header);
    }
}
```

以下演示展示了如何使用 SelectedItemChanged 事件从 TreeViewItem 元素获取城市名称。

![](img/f685298421d5753c51fd9d68f58028f7_118_0.png)

在某些情况下，当用户通过 SelectChanged 事件选择城市名称时，无需从数据库读取数据。相反，应在用户每次双击时调用读取数据的方法。

### MouseDoubleClick 事件 - C# 代码

```
void treeViewCountry_MouseDoubleClick (object sender, MouseButtonEventArgs c)
{
    // Get selected tree view item
    TreeViewItem item = (TreeViewItem)
    treeViewCountry.SelectedValue;
    if (item != null)
    {
        string cityName =
        Convert.ToString (item.Header);
        textBlockTitle.Text =
        string.Format("Orders - {0} city", cityName);
        // Call ShowFolders method with specific city name
        ShowOrders(cityName);
    }
}
```

以下是双击事件的演示，ShowOrders() 方法的 C# 代码在第 5 章中。

![](img/f685298421d5753c51fd9d68f58028f7_119_0.png)

## 1.8.4. 列表视图控件

ListView 控件表示一个显示数据项列表的控件。它通常用于按视图模式显示数据项。

> 注意：ListView 是一个 ItemsControl，这意味着它可以包含任何类型对象的集合（例如字符串、图像或面板）。

以下示例演示如何创建将 GridView 作为其 View 的 ListView 控件。

### 列表视图控件 - XAML 代码

```
<ListView
    x:Name="listView" Height="324" DockPanel.Dock="Top"
    VerticalAlignment="Top" Width="640" >
    <ListView.View>
        <GridView>
            <GridViewColumn Header="Order No" Width="50"
            DisplayMemberBinding="{Binding OrderNo}" />
            <GridViewColumn Header="Order Date" Width="100"
            DisplayMemberBinding="{Binding OrderDate}" />
            <GridViewColumn Header="Client Name" Width="150"
            DisplayMemberBinding="{Binding ClientName}" />
            <GridViewColumn Header="Address" Width="225"
            DisplayMemberBinding="{Binding Address}" />
            <GridViewColumn Header="Amount" Width="80"
            DisplayMemberBinding="{Binding Amount}" />
        </GridView>
    </ListView.View>
</ListView>
```

以下插图显示了带有 3 个国家及其城市销售订单的简单 ListView。

![](img/f685298421d5753c51fd9d68f58028f7_120_0.png)

以下示例演示如何使用 C# 代码以编程方式向 ListView 控件添加项。

### Click 事件 – C# 代码

```
private void buttonLoad_Click(object sender, RoutedEventArgs e)
```

