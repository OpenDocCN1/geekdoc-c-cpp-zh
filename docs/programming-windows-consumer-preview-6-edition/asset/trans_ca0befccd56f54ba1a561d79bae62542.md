

虽然 RangeBaseValueChangedEventArgs 派生自 RoutedEvent，但这并不是一个路由事件。该事件不会沿视觉树向上传递。sender 参数始终是 Slider，而事件参数的 OriginalSource 属性始终为 null。

运行程序时，你会注意到 TextBlock 元素最初不显示任何内容。ValueChanged 事件不会在 Value 从其默认值零实际更改之前触发。

当你用手指触摸 Slider 或用鼠标单击它时，值会跳转到该位置。然后你可以来回滑动手指或鼠标指针以更改值。在操作 Slider 控件时，你会发现它们允许你选择 0 到 100（包含）之间的值：

![](img/6954614f8f991964a7238f0df4510617_153_0.png)

此默认范围是 Minimum 和 Maximum 属性默认值的结果，它们分别为 0 和 100……虽然 Value 属性是 double 类型，但由于默认 StepFrequency 属性为 1，它会采用整数值。

默认情况下，Slider 是水平方向的，但你可以使用 Orientation 属性切换为垂直方向。滑块区域的高度无法更改（除非使用模板重新定义视觉效果）。控件在布局中的总高度包含一些额外空间。在布局中，水平 Slider 的默认高度为 60 像素；垂直 Slider 的默认宽度为 45 像素。在使用中，这些尺寸足以满足触摸目的。

如果在程序运行时反复按 Tab 键，你可以将键盘输入焦点从一个 Slider 切换到另一个，然后使用键盘箭头键使值上升或下降。按 Home 和 End 键可跳转到最小值和最大值。

SliderBindings 项目中展示了一些其他变体，其中所有更新逻辑都直接包含在 XAML 文件中。三个 Slider 控件在 StackPanel 中实例化，并与绑定到每个 Slider Value 属性的 TextBlock 元素交替出现。为 TextBlock 定义了一个隐式样式以减少标记：

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Grid.Resources>
        <Style TargetType="TextBlock">
            <Setter Property="FontSize" Value="48" />
            <Setter Property="HorizontalAlignment" Value="Center" />
        </Style>
    </Grid.Resources>

    <StackPanel>
        <Slider Name="slider1" />

        <TextBlock Text="{Binding ElementName=slider1, Path=Value}" />

        <Slider Name="slider2"
            IsDirectionReversed="True"
            StepFrequency="0.01" />

        <TextBlock Text="{Binding ElementName=slider2, Path=Value}" />

        <Slider Name="slider3"
            Minimum="-1"
            Maximum="1"
            StepFrequency="0.01"
            SmallChange="0.01"
            LargeChange="0.1" />

        <TextBlock Text="{Binding ElementName=slider3, Path=Value}" />
    </StackPanel>
</Grid>
```

绑定会获取初始值，而不会等待第一个 ValueChanged 事件触发。显然，绑定使用了一种略有不同的方法来将 double 值转换为字符串：

![](img/6954614f8f991964a7238f0df4510617_154_0.png)

第二个 Slider 的标记将 StepFrequency 属性设置为 0.01，并将 IsDirectionReversed 设置为 true，以便当拇指位于最右侧时出现最小值 0。对于水平滑块将 IsDirectionReversed 设置为 true 相当罕见，但对于垂直滑块则更常见。默认垂直滑块在滑块完全向下时具有最小值，对于某些目的来说，这应该是最大值。

然而，对于第二个 Slider，键盘箭头键会以 1 的增量更改值，而不是 StepFrequency 的 0.01。键盘界面由 SmallChange 属性控制，默认值为 1。

第三个 Slider 的范围是 –1 到 1。首次显示 Slider 时，拇指位于默认值 0 的中心位置。我已将 StepFrequency 和 SmallChange 都设置为 0.01，并将 LargeChange 设置为 0.1，但我未找到通过鼠标或键盘触发 LargeChange 跳转的方法。

Slider 类定义了 TickFrequency 和 TickPlacement 属性以在 Slider 旁边显示刻度标记，但根据我的经验，在当前的 Windows 8 版本中，这些刻度标记几乎不可见。它们处理颜色的方式有问题。

如果设置了 Slider 的 Background 和 Foreground 属性，Slider 会将 Foreground 用于与最小值关联的滑块区域，将 Background 用于与最大值关联的区域，但在操作 Slider 或鼠标悬停在其上方时，它会切换到默认颜色。

当我们开始创建更多 Slider 控件时，有必要在页面上找到更好的布局方式。是时候熟悉 Grid 了。

## Grid

此时，Grid 可能看起来像个老熟人，因为它几乎出现在本书的每个程序中，但显然我们并未深入了解它。本书其余部分的许多程序将使用 Grid，而非其单元格模式，而是使用实际的行和列。

Grid 与 HTML 表格有点相似，但差别很大。Grid 没有为单个单元格定义边框或边距的功能。它严格用于布局目的。任何用于演示的修饰都必须在父元素或子元素上进行。例如，Grid 可以位于 Border 中，而 Border 元素可以装饰各个 Grid 单元格的内容。

Grid 中的行数和列数必须明确指定；Grid 无法通过子元素的数量来确定此信息。Grid 的子元素通常位于特定单元格中（即行和列的交点），但子元素也可以跨越多行和多列。

虽然行数和列数可以在运行时以编程方式更改，但这并不常见。最常见的是在 XAML 文件中固定所需的行数和列数。这是通过将 RowDefinition 和 ColumnDefinition 类型的对象添加到 Grid 定义的两个集合（名为 RowDefinitions 和 ColumnDefinitions）中来实现的。

每行和每列的大小可以用以下三种方式之一定义：

- 以像素为单位的显式行高或列宽
- Auto，即基于子元素的大小
- 星号（或星），按比例分配剩余空间

在 XAML 中，使用属性元素语法来填充 RowDefinitions 和 ColumnDefinitions 集合，因此典型的 Grid 如下所示：

```
<Grid>
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="55" />
<RowDefinition Height="*" />
</Grid.RowDefinitions>

<Grid.ColumnDefinitions>
<ColumnDefinition Width="Auto" />
<ColumnDefinition Width="10*" />
<ColumnDefinition Width="20*" />
<ColumnDefinition Width="Auto" />
</Grid.ColumnDefinitions>

<!-- Children go here -->

</Grid>
```

请注意，Grid 集合属性名为 RowDefinitions 和 ColumnDefinitions（复数），但包含 RowDefinition 和 ColumnDefinition 类型的对象（单数）。对于只有一行或一列的 Grid，可以省略 RowDefinitions 或 ColumnDefinitions。

此特定 Grid 有三行四列，并展示了定义行和列大小的各种方式。单独的数字表示以像素为单位的宽度（或高度）。显式行高和列宽通常不如其他两种选项常用。

单词 Auto 意味着让子元素决定。该行的计算高度（或列的宽度）基于该行（或列）中子元素的最大高度（或宽度）。

与 HTML 一样，星号（读作 "star"）指示 Grid 分配可用空间。在此 Grid 中，第三行的高度是通过从 Grid 的总高度中减去第一行和第二行的高度来计算的。对于列，第二列和第三列分配的剩余空间是通过从 Grid 的总宽度中减去第一列和第四列的宽度来计算的。星号前面的数字表示比例，这里它们表示第三列的宽度是第二列的两倍。

星号值仅在 Grid 的大小由父元素驱动时才适用！例如，假设

