

## 创建标题

你可以向现有网格添加一个子 Grid 元素，为应用程序标题提供背景。单击 Visual Studio 应用程序窗口右侧的“工具箱”将其显示。如果未显示，可以按 Ctrl+Alt+X 将其显示。在列表中单击 Grid。单击当前网格顶行单元格之间的边界，将新 Grid 元素添加到该行，并将其移动到原始网格的顶行内。现在可以通过删除除了 Grid.ColumnSpan="2*" 之外的所有属性来编辑新网格的 XAML。将光标放在新网格元素末尾的 /> 之前，输入一个空格，然后输入 Background。IntelliSense 将提示一个列表，以便你可以从列表中选择，而不是输入完整的属性名称。在双引号之间输入 B 以查看颜色列表——我选择了 Bisque，因为它听起来相当不错。新的属性值 Background="Bisque" 设置了元素的背景颜色。新网格元素的 XAML 应如下所示：

```xml
<!-- The title for the game -->
<Grid Grid.ColumnSpan="2*" Background="Bisque" />
```

第一行是我添加的注释。新网格现在应该填充原始网格的顶行，并具有漂亮的背景颜色。Grid.ColumnSpan 附加属性的值指定网格覆盖父级的两列。未指定尺寸，因此它们由父级网格顶行的大小决定。

若要在元素的 XAML 中输入新的属性值，只需在要放置属性的元素中输入一个空格，然后输入属性名称的前几个字母。IntelliSense 将显示属性名称列表，你可以使用箭头键从中选择，如图 18-7 所示。

![](img/a15a882028969bf2beb78a417e3d0eec_887_0.png)

图 18-7

选中某项后按 Enter 将创建该属性。当值来自预定义集合时，IntelliSense 也会提示。

你将使用 RichTextBlock 元素来显示标题文本，只是为了介绍这个元素。这是一个用于呈现文本的强大元素，但你将以简单的方式使用它。它可以显示多个文本块，每个文本块由 Paragraph 子元素定义，该子元素可以有自己的字体规范和对齐方式。确保通过单击其 XAML 元素来选中新网格。在“工具箱”窗格中单击 RichTextBlock，然后单击 Grid 元素内部。新元素将包含一个 Paragraph 子元素；如果需要更多，可以手动将它们添加到 XAML 中。编辑 RichTextBlock XAML 及其子元素，使其如下所示：

```xml
<RichTextBlock FontFamily="Freestyle Script" FontWeight="Bold"
    FontSize="90" TextAlignment="Center" VerticalAlignment="Center" Foreground="Red"
    >
<Paragraph>
<Run Text="Test Your Memory!"/>
</Paragraph>
</RichTextBlock>
```

FontFamily 属性值标识字体。我为应用程序标题选择了 "Freestyle Script" 作为有趣的字体。我还将 FontWeight 属性设置为 "Bold"。FontSize 属性值为 "90"，因此你有一个足够大的标题。TextAlignment 属性值为 "Center"，Foreground 属性值为 "Red"，因此文本将居中并显示为红色。VerticalAlignment 属性值决定 RichTextBlock 元素在其父级中的对齐方式。Paragraph 元素的 Run 子元素定义一个格式化或非格式化的文本块。你可以这样写 Run 元素：

```xml
<Run>Test Your Memory!</Run>
```

标题的完整 XAML 现在应该如下所示：

```xml
<!-- The title for the game -->
<Grid Grid.ColumnSpan="2" Background="Bisque">
<RichTextBlock FontFamily="Freestyle Script" FontWeight="Bold"
    FontSize="90" TextAlignment="Center" Foreground="Red"
    VerticalAlignment="Center">
<Paragraph>
<Run Text="Test Your Memory!"/>
</Paragraph>
</RichTextBlock>
</Grid>
```

我在 XAML 块的开头添加了一个注释来标识它。接下来你将向基础网格的单元格 (1,0) 和 (2,0) 添加一些内容。

## 添加游戏控件

你将添加两个游戏控制按钮。如果你想进一步开发游戏，还有空间添加更多按钮。一个按钮将是“开始”按钮，用于用新的随机发牌重置游戏；另一个按钮将显示如何玩游戏的说明。你将稍后为这些按钮添加功能。

首先选择基础网格，并从“工具箱”向单元格 (1,0) 添加一个子 Grid 元素。添加一个水平分割线，使网格具有两个等高行和一列。调整属性，使 XAML 如下：

```xml
<Grid Grid.Row="1" Grid.RowSpan="2" Background="Bisque"
      Margin="0,10,0,0">
    <RowDefinitions>
        <RowDefinition Height="1*" />
        <RowDefinition Height="1*" />
    </RowDefinitions>
</Grid>
```

网格背景颜色与保存标题的网格相同。当网格行高属性值为 "1*" 时，行将具有相同的高度，并会自动调整以适应父级网格中的空间。

现在在新 Grid 元素的顶单元格中从“工具箱”添加一个按钮，Content 值为 "Start"。调整按钮 XAML 中的属性，使其如下：

```xml
<Button Grid.Row="0" Content="Start" FontSize="32" Foreground="Red"
        Background="Gray" BorderBrush="Black" Height="90" Width="150"
        HorizontalAlignment="Center" VerticalAlignment="Center"/>
```

背景为灰色，边框为黑色。按钮的高度和宽度如你所见。HorizontalAlignment 和 VerticalAlignment 属性值决定按钮相对于其容器（即网格的顶行）的定位方式。

你将使用第二个按钮实现更多 UI 功能，并为以后添加此功能，你可以将按钮放置在位于网格第二行的 StackPanel 元素中。确保保存游戏控件的网格已被选中后，在“工具箱”窗格中单击 StackPanel，然后单击网格的单元格 (1,0)。将 StackPanel 的 XAML 编辑为：

```xml
<StackPanel x:Name="ButtonPanel" Grid.Row="1"/>
```

x:Name 属性值指定了在代码中引用 StackPanel 对象时使用的名称。

在底单元格中添加一个按钮，Content 值为 "How to Play"。使其与“开始”按钮具有相同的高度和宽度。你可以将两个按钮的 Background 属性值更改为 "Gray"，BorderBrush 属性值更改为 "Black"。底按钮的 FontSize 属性值可以为 "20"。我现在的游戏控件 XAML 如下：

```xml
<!-- Game controls -->
<Grid Grid.Row="1" Grid.RowSpan="2" Background="Bisque" Margin="0,10,0,0">
    <RowDefinitions>
        <RowDefinition Height="1*" />
        <RowDefinition Height="1*" />
    </RowDefinitions>
    <Button Grid.Row="0" Content="Start" FontSize="32" Foreground="Red"
            Background="Gray" BorderBrush="Black" Height="90" Width="150"
            HorizontalAlignment="Center" VerticalAlignment="Center"/>
    <StackPanel x:Name="ButtonPanel" Grid.Row="1">
        <Button Grid.Row="1" Content="Play" FontSize="32" Foreground="Red"
                Background="Gray" BorderBrush="Black" Height="90" Width="150"
                HorizontalAlignment="Center"/>
    </StackPanel>
</Grid>
```

在 XAML 左侧，你会看到一条垂直线，其上与父级元素在同一行有一个减号。单击减号会将 XAML 折叠为单行。单击折叠父级元素的加号会将其恢复。在处理大量 XAML 时，这非常有用，你将在后面看到。

你可以添加另一个名为 "messageArea" 的子 Grid 元素，以覆盖顶级网格的单元格 (2,1)，并将 Background 属性值设置为 "Bisque"。我的 XAML 如下：

```xml
<!-- Message area -->
<Grid x:Name="messageArea" Grid.Column="1" Grid.Row="2" Margin="10,0,0,0"
      Background="Bisque"/>
```

你将稍后在此网格中放置一些元素。你将能够在代码中使用其句柄 messageArea 访问该网格。此处的 Margin 属性值指定四个值，因此左边距为 10，其他三个为 0。

## 创建包含卡片的网格

你将在现有网格的单元格 (1,1) 内放置另一个用于包含卡片的网格。在“工具箱”窗格的列表中单击 Grid，然后单击现有网格的 (1,1)。这将在设计窗格中显示网格元素，并将其定义添加到 MainPage.xaml。均匀添加五个列分隔线和三个行分隔线，使网格具有四行六列的单元格。然后你可以将新网格的 XAML 编辑为如下内容：

```xml
<!-- Grid holding the cards -->
<Grid x:Name="cardGrid" Grid.Row="1" Grid.Column="1" Margin="32">
<Grid.RowDefinitions>
<RowDefinition Height="4*"/>
<RowDefinition Height="4*"/>
<RowDefinition Height="4*"/>
<RowDefinition Height="4*"/>
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="6*"/>
<ColumnDefinition Width="6*"/>
<ColumnDefinition Width="6*"/>
<ColumnDefinition Width="6*"/>
<ColumnDefinition Width="6*"/>
<ColumnDefinition Width="6*"/>
</Grid.ColumnDefinitions>
</Grid>
```

现在你已经定义了一个用于保存卡片的网格；下一步是决定如何表示卡片。

## 定义卡片

卡片有两面。正面将显示三种形状之一，填充四种颜色之一。背面将仅显示字符串 "???"。有多种方法可以表示卡片。例如，你可以将每张卡片的正面和背面定义为单独的元素，每个元素都有一个合适的子元素。这意味着完整的一副卡片需要 48 个元素。或者，你可以将卡片的正面定义为包含三种可能形状的元素，背面定义为另一个带有子元素的元素

