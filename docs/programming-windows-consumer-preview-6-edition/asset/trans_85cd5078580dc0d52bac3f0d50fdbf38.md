

```xml
</Style>
<Style TargetType="TextBox">
    <Setter Property="Width" Value="320" />
    <Setter Property="VerticalAlignment" Value="Center" />
    <Setter Property="Margin" Value="0 6" />
</Style>
<Page.Resources>
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<Grid HorizontalAlignment="Center">
<Grid.RowDefinitions>
    <RowDefinition Height="Auto" />
    <RowDefinition Height="Auto" />
    <RowDefinition Height="Auto" />
    <RowDefinition Height="Auto" />
    <RowDefinition Height="Auto" />
    <RowDefinition Height="Auto" />
    <RowDefinition Height="Auto" />
    <RowDefinition Height="Auto" />
    <RowDefinition Height="Auto" />
    <RowDefinition Height="Auto" />
    <RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
    <ColumnDefinition Width="Auto" />
    <ColumnDefinition Width="Auto" />
</Grid.ColumnDefinitions>
<!-- Multiline with Return, no wrapping -->
<TextBlock Text="Multiline (accepts Return, no wrap):"
    Grid.Row="0" Grid.Column="0" />
<TextBox AcceptsReturn="True"
    Grid.Row="0" Grid.Column="1" />
<!-- Multiline with no Return, wrapping -->
<TextBlock Text="Multiline (ignores Return, wraps):"
    Grid.Row="1" Grid.Column="0" />
<TextBox TextWrapping="Wrap"
    Grid.Row="1" Grid.Column="1" />
<!-- Multiline with Return and wrapping -->
<TextBlock Text="Multiline (accepts Return, wraps):"
    Grid.Row="2" Grid.Column="0" />
<TextBox AcceptsReturn="True"
    TextWrapping="Wrap"
    Grid.Row="2" Grid.Column="1" />
<!-- Default input scope -->
<TextBlock Text="Default input scope:"
    Grid.Row="3" Grid.Column="0" />
<TextBox Grid.Row="3" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="Default" />
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
<!-- Email address input scope -->
<TextBlock Text="Email address input scope:"
    Grid.Row="4" Grid.Column="0" />
<TextBox Grid.Row="4" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="EmailSmtpAddress" />
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
<!-- Number input scope -->
<TextBlock Text="Number input scope:"
    Grid.Row="5" Grid.Column="0" />
<TextBox Grid.Row="5" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="Number" />
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
<!-- Search input scope -->
<TextBlock Text="Search input scope:"
    Grid.Row="6" Grid.Column="0" />
<TextBox Grid.Row="6" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="Search" />
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
<!-- Telephone number input scope -->
<TextBlock Text="Telephone number input scope:"
    Grid.Row="7" Grid.Column="0" />
<TextBox Grid.Row="7" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="TelephoneNumber" />
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
<!-- URL input scope -->
<TextBlock Text="URL input scope:"
    Grid.Row="8" Grid.Column="0" />
<TextBox Grid.Row="8" Grid.Column="1">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="Url" />
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
<!-- PasswordBox -->
<TextBlock Text="PasswordBox:"
    Grid.Row="9" Grid.Column="0" />
<PasswordBox Grid.Row="9" Grid.Column="1" />
</Grid>
</Page>
```

这是一个你会想在选择多行模式或 InputScope 值之前进行实验的程序。

## 触摸和 Thumb

在未来章节中，我将讨论触摸输入以及如何使用它来操作屏幕上的对象。与此同时，一个名为 Thumb 的简易控件提供了一些基本的触摸功能。Thumb 定义在 Windows.UI.Controls.Primitives 命名空间中，主要旨在作为 Slider 和 Scrollbar 的构建基块。在第 7 章中，我将在自定义控件中使用它。

Thumb 控件根据相对于自身的鼠标、触控笔或触摸移动生成三个事件：DragStarted、DragDelta 和 DragCompleted。当你将手指放在 Thumb 控件上或将鼠标移动到其表面并单击时，会发生 DragStarted 事件。此后，DragDelta 事件指示手指或鼠标的移动方式。你可以使用这些事件来移动 Thumb（以及任何其他内容），最方便的是在 Canvas 上。

在 AlphabetBlocks 程序中，一系列标有字母、数字和一些标点符号的按钮环绕在边缘。单击其中一个，将出现一个字母块，你可以用手指或鼠标拖动它。我知道你不会想用手指轻弹一下就让这个字母块在屏幕上飞速滑动，但它不会以这种方式响应。Thumb 不包含触摸惯性。对于惯性，你需要利用实际的触摸事件。

对于字母块本身，一个名为 Block 的 UserControl 派生类拥有一个 XAML 文件，该文件定义了一个带有 Thumb、一些图形和一个 TextBlock 的 144 像素正方形图像：

## 项目：AlphabetBlocks | 文件：Block.xaml

```xml
<UserControl
    x:Class="AlphabetBlocks.Block"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:lc="using:AlphabetBlocks"
    Width="144"
    Height="144"
    Name="root">

    <Grid>
        <Thumb DragStarted="OnThumbDragStarted"
               DragDelta="OnThumbDragDelta"
               Margin="18 6 6 6" />

        <!-- Left -->
        <Polygon Points="0 6, 12 18, 12 138, 0 126"
                 Fill="#E0C080" />

        <!-- Top -->
        <Polygon Points="6 0, 18 12, 138 12, 126 0"
                 Fill="#F0D090" />

        <!-- Edge -->
        <Polygon Points="6 0, 18 12, 12 18, 18 6"
                 Fill="#EBC888" />

        <Border Brush="{Binding ElementName=root, Path=Foreground}"
                BorderThickness="12"
                Background="#FFE0A0"
                CornerRadius="12 0 0 0"
                Margin="12 0 0 0"
                IsHitTestVisible="False" />

        <TextBlock FontFamily="Courier New"
                   FontSize="156"
                   FontWeight="Bold"
                   Text="{Binding ElementName=root, Path=Text}"
                   HorizontalAlignment="Center"
                   VerticalAlignment="Center" />
<Grid
    Margin="12 18 0 0"
    IsHitTestVisible="False" />
</UserControl>
```

Polygon 与 Polyline 类似，不同之处在于它会自动闭合图形，然后使用 Fill 属性引用的画笔填充图形。

Thumb 已安装 DragStarted 和 DragDelta 事件处理程序。位于 Thumb 之上的两个元素——Border 和 TextBlock——在视觉上隐藏了 Thumb，但将其 IsHitTestVisible 属性设置为 false，以便它们不会阻止触摸输入到达 Thumb。

Border 的 BorderBrush 属性与根元素的 Foreground 属性进行绑定。你会回想，Foreground 由 Control 类定义，由 UserControl 继承并通过可视化树传播。TextBlock 的 Foreground 属性会自动获得相同的画笔。TextBlock 元素的 Text 属性绑定到控件的 Text 属性。UserControl 没有 Text 属性，这强烈暗示 Block 定义了它。

代码隐藏文件证实了这一推测。该类的大部分内容用于定义由依赖属性支持的 Text 属性：

```csharp
Project: AlphabetBlocks | File: Block.xaml.cs
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;

namespace AlphabetBlocks
{
    public sealed partial class Block : UserControl
    {
        static int zindex;

        static Block()
        {
            TextProperty = DependencyProperty.Register("Text",
                typeof(string),
                typeof(Block),
                new PropertyMetadata("?"));
        }

        public static DependencyProperty TextProperty { private set; get; }

        public static int ZIndex
        {
            get { return ++zindex; }
        }

        public Block()
        {
            this.InitializeComponent();
        }
    }
}
```

