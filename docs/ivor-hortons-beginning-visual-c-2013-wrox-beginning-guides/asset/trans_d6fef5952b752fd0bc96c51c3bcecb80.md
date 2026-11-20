

这定义了一个名为 `circle` 的 `Ellipse` 元素，因此你可以使用 `circle` 在 C++ 中引用该形状。`Margin` 属性指定 `Ellipse` 元素与其父单元格四个边缘之间的距离。该属性的单个值适用于所有四个边缘，因此这里椭圆与其父级之间的距离将为 10。不过，你并不局限于单个边距值。当你指定多个值时，这些值可以用空格或逗号分隔。对于边距属性的两个值，第一个值指定左边距和右边距，第二个值指定上边距和下边距。如果你指定四个值，它们分别是左、上、右、下边距。

该椭圆将显示为直径为 100 且填充蓝色的圆。形状内部的颜色填充由嵌套的 `Ellipse.Fill` 元素指定，该元素定义了 `Ellipse` 元素的 `Fill` 属性值。`Ellipse` 元素不能拥有独立内容，但可以拥有定义其属性值的元素。`Ellipse` 元素的 `Fill` 属性的颜色值由进一步嵌套的类型为 `SolidColorBrush` 的 `XAML` 元素指定。`SolidColorBrush` 对象的 `Color` 属性值为 `Blue`，这是一种标准颜色。`SolidColorBrush` 元素有一个作为 `x:Name` 值的名称，因此你可以在代码中将画笔对象引用为 `blueBrush`。示例如下：

```
if (circle->Fill == blueBrush)
 circle->Fill = redBrush;
```

该语句将 `circle` 对象的 `Fill` 属性与 `blueBrush` 进行比较。如果匹配，则将 `Fill` 属性值更改为另一个 `SolidColorBrush` 对象：`redBrush`。

你可以尝试在 `MemoryTest` 项目中输入椭圆的 XAML。在 `MainPage.xaml` 文件中，在 `</Grid>` 结束标记之前立即输入 XAML。你将在设计窗格中看到显示的蓝色圆圈。之后你可以删除 XAML，圆圈将从设计窗格中消失。

## 附加属性

在 XAML 中设置属性值时，你正在为定义该元素的 WinRT 对象设置属性成员的值。XAML 元素还可以具有 _附加属性_。_附加属性_ 允许子元素为属于父元素的属性设置值。子元素通过使用父元素的类型名称限定属性名称来引用属于父元素的属性。附加属性的值可以作为子元素中的属性指定，也可以作为另一个子元素指定。以下是使用附加属性的示例：

```
<Grid Margin="0, 10, 0, 0">
 <Grid.RowDefinitions>
 <RowDefinition Height="100*"/>
 <RowDefinition Height="100*"/>
 </Grid.RowDefinitions>
 <Grid.ColumnDefinitions>
 <ColumnDefinition Width="75*"/>
 <ColumnDefinition Width="75*"/>
 </Grid.ColumnDefinitions>
 <Rectangle Height="70" Width="70" Grid.Row="0" Grid.Column="0"/>
 <Rectangle Height="70" Width="70" Grid.Row="0" Grid.Column="1"/>
</Grid>
```

Rectangle 元素中的 Grid.Row 和 Grid.Column 规范是附加属性。它们为父 Grid 元素中的 Row 和 Column 属性指定值，并定义 Rectangle 元素在网格中的位置。

前一部分中的代码片段显示了由子元素指定的附加属性：

```xml
<Ellipse Height="100" Margin="10" Width="100"
    HorizontalAlignment="Center" VerticalAlignment="Center">
    <Ellipse.Fill>
        <SolidColorBrush x:Name="blueBrush" Color="Blue" />
    </Ellipse.Fill>
</Ellipse>
```

Ellipse.Fill 子元素为父 Ellipse 元素指定 Fill 属性。

## 父元素和子元素

父元素知道其子元素，子元素知道其父元素。以 Windows::UI::Xaml::FrameworkElement 为基础的元素继承 Parent 属性，该属性的值是对父对象的引用。父引用的类型为 DependencyObject^，它是定义在 Windows::UI::Xaml 命名空间中的 UIElement 类的基础。因此，当你想在代码中处理它时，需要一种方法来确定实际的父元素类型。

可以拥有子元素的元素以 Windows::UI::Xaml::Controls::Panel 为基础，从中继承 Children 属性。Children 具有一个定义子元素集合的值。该值是对定义在 Windows::UI::Xaml::Controls 命名空间中的 UIElementCollection 类型对象的引用。子元素的引用作为 UIElement 类型存储在集合中。你可以使用 Children 属性值在代码中访问子元素，而无需在 XAML 中指定单个名称。你将在 MemoryTest 示例中看到如何访问和使用子元素集合。

## 控件元素

有许多控件元素，如你在图 18-1 所示的工具箱窗格中所见。其中大多数包含在 Windows::UI::Xaml::Controls 命名空间中，但定义形状的类型位于 Windows::UI::Xaml::Shapes 命名空间中。如你所料，其中几个在功能上与桌面应用程序的控件非常相似，这些包括 Button、CheckBox、ComboBox、ListBox 和 TextBox 元素。Rectangle 元素定义一个可选填充的矩形，它与 Ellipse 元素具有类似的属性集；Rectangle 元素还比 Ellipse 具有额外的属性，例如 RadiusX 和 RadiusY，用于指定如何圆角。

FlipView 控件很有趣。它可以在你的代码控制下依次翻转集合中的项目。项目可以是任何内容；例如文本或图像。项目集合可以是静态集，也可以以编程方式添加项目。此控件还具有内置动画功能。

## 布局元素

控制控件元素在 UI 页面上如何排列的主要布局元素是来自 Windows::UI::Xaml::Controls 命名空间的 Grid 和 StackPanel。它们以不同的方式排列元素。Grid 提供一个可放置元素的矩形单元格网格，而 StackPanel 提供一个可以是水平或垂直的线性元素堆栈。Grid 元素可能是最常用的布局控件。你通常会在 UI 页面中至少有一个覆盖整个页面区域的 Grid，如 MemoryTest 项目中的默认空白页所示。这提供了一种主要布局，你可以在其中添加其他元素。Grid 元素可以有一个或多个行和列，你可以通过索引引用单个行或列，索引值从零开始。你通过行索引加上列索引来标识特定的 Grid 单元格，并通过为控件指定行索引和列索引来在网格单元格中定位控件。Grid 单元格可以包含任何类型的元素，包括 Grid 和 StackPanel 元素，你可以在单元格中放置多个元素使它们重叠。网格中的子元素可以跨越多个网格单元格。你将在 MemoryTest 示例中使用网格。

Canvas 元素可以包含多个作为子元素的 UI 元素，这些元素相对于 Canvas 元素的左侧和顶部定位。这意味着你可以完全自由地安排子元素。示例如下：

```
<Canvas Background="Azure" Height="200" Width="200">
    <Rectangle Fill="Blue" Canvas.Left="20" Canvas.Top="55"
               Height="70" Width="70" />
    <Ellipse Fill="Green" Canvas.Left="100" Canvas.Top="100"
             Height="30" Width="70" />
</Canvas>
```

Left 和 Top 是附加属性，因此在子元素中由父名称限定。这里的值以像素为单位。

## 处理 UI 元素的事件

UI 元素具有标识其事件处理程序的属性。每种类型的事件都有一个唯一的属性。例如，Tapped 属性值定义了在触摸屏上轻触元素或在桌面环境中单击元素时发生的事件的处理程序。元素的大多数事件属性都是继承的。大多数 UI 元素都以位于 Windows::UI::Xaml 命名空间中的 UIElement 类为基类。UIElement 具有许多事件属性，包括以下内容：

- PointerEntered
- PointerExited
- PointerMoved
- PointerPressed
- Tapped
- DoubleTapped
- RightTapped

