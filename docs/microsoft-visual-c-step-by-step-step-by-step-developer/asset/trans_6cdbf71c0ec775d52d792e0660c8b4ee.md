

如果你吹毛求疵，你可能会选择在表单主体内定义更多网格，以使这些项目适配。但是，你应该牢记这个网格的目的：定义元素的相对位置和间距。因此，元素超出网格布局中单元格边界是可以接受的。

在下一个练习中，你将修改 Customers 应用的布局，以使用这种网格格式来定位控件。

## 修改布局以适应不同的外形规格和方向

- 1. 在 Customers 应用的 XAML 窗格中，在现有 Grid 控件内部、第一个 TextBlock 控件之前添加另一个 Grid。为这个新 Grid 控件设置边距：距父 Grid 控件左侧和右侧边缘 10 像素，距顶部和底部 20 像素，如以下代码中加粗所示：

```
<Grid>
    <Grid Margin="10,20,10,20">
    </Grid>
    <TextBlock HorizontalAlignment="Left" TextWrapping="Wrap"
    Text="Adventure Works Customers" ... />
    ...
</Grid>
```

> 注意 你可以将行和列定义为现有 Grid 控件的一部分，但为了与其他 UWP 应用保持一致的外观和体验，你应该在页面的左侧和顶部留出一些空白空间。

- 2. 将以下加粗的 `<Grid.RowDefinitions>` 部分添加到新 Grid 控件中：

```
<Grid Margin="10,20,10,20">
<Grid.RowDefinitions>
    <RowDefinition Height="2*"/>
    <RowDefinition Height="auto"/>
    <RowDefinition Height="10*"/>
    <RowDefinition Height="2*"/>
    <RowDefinition Height="72*"/>
</Grid.RowDefinitions>
</Grid>
```

`<Grid.RowDefinitions>` 部分定义了网格的行。在此示例中，你已定义了四行。你可以将行大小指定为像素中的绝对值，也可以使用 * 运算符来指示大小是相对的，并且 Windows 应在应用运行时根据屏幕的外形规格和分辨率计算行大小。此示例中使用的值对应于前面图中所示的 Customers 表单的标题、主体、间距和底部边距的相对行大小。

- 3. 将包含文本 "Adventure Works Customers" 的 TextBlock 控件移动到 Grid 控件中，位置在 `</Grid.RowDefinitions>` 闭合标签之后、`</Grid>` 闭合标签之前。

- 4. 为 TextBlock 控件添加 Grid.Row 属性并将值设置为 0。

```
<Grid Margin="10,20,10,20">
    <Grid.RowDefinitions>
    </Grid.RowDefinitions>
    <TextBlock Grid.Row="0" ... Text="Adventure Works Customers" ... />
    ...
</Grid>
```

这表示 TextBlock 元素应定位在 Grid 控件的第一行中。（Grid 控件的行和列编号从 0 开始）

> 注意 Grid.Row 属性是附加属性的一个示例。附加属性是控件从其所在的容器控件中接收的属性。在网格之外，TextBlock 控件没有 Row 属性，因为这将毫无意义。但是，当定位在网格中时，Row 属性会附加到 TextBlock 控件，TextBlock 控件可以为其赋值。然后，Grid 控件使用此值来确定在哪里显示 TextBlock 控件。附加属性很容易识别，因为它们采用 ContainerType.PropertyName 的形式。

- 5. 删除 TextBlock 控件的 Margin 属性，并将 HorizontalAlignment 和 VerticalAlignment 属性设置为 Center。这将导致 TextBlock 在行中居中显示。Grid 和 TextBlock 控件的 XAML 标记应如下所示（对 TextBlock 控件的更改已加粗突出显示）：

```
<Grid Margin="10,20,10,20">
    ...
    <TextBlock Grid.Row="0" HorizontalAlignment="Center" TextWrapping="Wrap" Text="Adventure Works Customers" VerticalAlignment="Center" FontSize="50"/>
    ...
</Grid>
```

- 6. 在 TextBlock 控件之后，添加另一个嵌套 Grid 控件。此 Grid 控件将用于布局表单主体中的控件。它应出现在外部 Grid 控件的第三行中（大小为 10* 的行），因此将 Grid.Row 属性设置为 2，如以下代码中加粗所示：

```
<Grid Margin="10,20,10,20">
    <Grid.RowDefinitions>
        <RowDefinition Height="2*"/>
        <RowDefinition Height="auto"/>
        <RowDefinition Height="10*"/>
        <RowDefinition Height="2*"/>
    </Grid.RowDefinitions>
    <TextBlock Grid.Row="0" HorizontalAlignment="Center" ... />
    <Grid Grid.Row="2">
    ...
    </Grid>
</Grid>
```

- 7. 将以下 `<Grid.RowDefinitions>` 和 `<Grid.ColumnDefinitions>` 部分添加到新 Grid 控件中：

```
<Grid.RowDefinitions>
    <RowDefinition Height="40*"/>
    <RowDefinition Height="7*"/>
    <RowDefinition Height="12*"/>
    <RowDefinition Height="4*"/>
    <RowDefinition Height="12*"/>
    <RowDefinition Height="7*"/>
    <RowDefinition Height="40*"/>
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
    <ColumnDefinition Width="1*"/>
    <ColumnDefinition Width="16*"/>
    <ColumnDefinition Width="20*"/>
    <ColumnDefinition Width="4*"/>
    <ColumnDefinition Width="16*"/>
    <ColumnDefinition Width="20*"/>
    <ColumnDefinition Width="4*"/>
    <ColumnDefinition Width="16*"/>
    <ColumnDefinition Width="20*"/>
    <ColumnDefinition Width="4*"/>
    <ColumnDefinition Width="16*"/>
</Grid.ColumnDefinitions>
</Grid>
```

这些行和列定义指定了前面描绘表单主体结构的图中所示的每行和每列的高度和宽度。将容纳控件的每列之间有 20 像素的小间距。

- 8. 将显示 ID、标题、名和姓标签的 TextBlock 控件移动到嵌套 Grid 控件内部，位置紧跟在 `</Grid.ColumnDefinitions>` 闭合标签之后。

- 9. 将每个 TextBlock 控件的 Grid.Row 属性设置为 0（这些标签将出现在网格的第一行中）。然后，将 ID 标签的 Grid.Column 属性设置为 1，将标题标签的 Grid.Column 属性设置为 3，将名标签的 Grid.Column 属性设置为 5，将姓标签的 Grid.Column 属性设置为 7。

- 10. 从每个 TextBlock 控件中删除 Margin 属性，并将 HorizontalAlignment 和 VerticalAlignment 属性设置为 Center。这些控件的 XAML 标记应如下所示（更改已加粗突出显示）：

```
<Grid.RowDefinitions>
...
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
...
</Grid.ColumnDefinitions>
<TextBlock Grid.Row="0" Grid.Column="1" HorizontalAlignment="Center"
TextWrapping="Wrap" Text="ID" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="0" Grid.Column="3" HorizontalAlignment="Center"
TextWrapping="Wrap" Text="Title" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="0" Grid.Column="5" HorizontalAlignment="Center"
TextWrapping="Wrap" Text="First Name" VerticalAlignment="Center" FontSize="20"/>
<TextBlock Grid.Row="0" Grid.Column="7" HorizontalAlignment="Center"
TextWrapping="Wrap" Text="Last Name" VerticalAlignment="Center" FontSize="20"/>
```

- 11. 将 id、firstName 和 lastName TextBox 控件以及 title ComboBox 控件移动到嵌套 Grid 控件内部，位置紧跟在 Last Name TextBlock 控件之后。将这些控件放置在 Grid 控件的第 1 行中。将 id 控件放在列 1，title 控件放在列 3，firstName 控件放在列 5，lastName 控件放在列 7。

- 12. 删除每个控件的 Margin，并将 VerticalAlignment 属性设置为 Center。删除 Width 属性，并将 HorizontalAlignment 属性设置为 Stretch。这会导致控件在显示时占据整个单元格，并且控件会随单元格大小的变化而缩小或增大。

这些控件的完整 XAML 标记应如下所示，更改已加粗突出显示：

```
<Grid Grid.Row="2">
    <Grid.RowDefinitions>
        ...
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        ...
    </Grid.ColumnDefinitions>
    <TextBox Grid.Row="1" Grid.Column="1" x:Name="id" HorizontalAlignment="Stretch" TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20" IsReadOnly="True"/>
    <TextBox Grid.Row="1" Grid.Column="5" x:Name="firstName" HorizontalAlignment="Stretch" TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
    <TextBox Grid.Row="1" Grid.Column="7" x:Name="lastName" HorizontalAlignment="Stretch" TextWrapping="Wrap" Text="" VerticalAlignment="Center" FontSize="20"/>
    <ComboBox Grid.Row="1" Grid.Column="3" x:Name="title" HorizontalAlignment="Stretch" VerticalAlignment="Center" FontSize="20">
    <ComboBoxItem Content="Mr"/>
    <ComboBoxItem Content="Ms"/>
    <ComboBoxItem Content="Miss"/>
    </ComboBox>
</Grid>
```

- 13. 将 Email 标签的 TextBlock 控件和 email TextBox 控件移动到嵌套 Grid 控件中，位置紧跟在 title ComboBox 控件的闭合标签之后。将这些控件放置在 Grid 控件的第 3 行中。将 email 标签放在列 1，email TextBox 控件放在列 3。此外，将 email TextBox 控件的 Grid.ColumnSpan 属性设置为 5；这样，该列可以跨越五列，延伸到其 width 属性指定的值，如前面的图所示。

- 14. 将 Email 标签控件的 HorizontalAlignment 属性设置为 Center，但保持 email TextBox 控件的 HorizontalAlignment 属性设置为 Left。该控件应保持相对于其跨越的第一列左对齐，而不是在所有列中居中。

