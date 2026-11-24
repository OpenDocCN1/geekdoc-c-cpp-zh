

采用 DataContext 方法的一大优势是简化了数据绑定。由于不再需要 Source 设置，它们可以如下所示：

```
<Slider Value="{Binding Path=Red, Mode=TwoWay}" />
```

此外，如果 Path 项是绑定标记中的第一个项目，则可以删除 Path= 部分：

```
<Slider Value="{Binding Red, Mode=TwoWay}" />
```

这才是简单的 Binding 语法！

无论数据源如何，你都可以删除任何绑定规范中的 Path= 部分，但前提是 Path 是第一个项目。每当我使用 Source 或 ElementName 时，我都希望绑定规范的那部分出现在第一位，因此只有在使用 DataContext 时才会删除 Path=。

下面是 XAML 文件中显示新绑定的摘录。它们变得如此简短，以至于我已不再将它们拆分为多行：

```
Project: ColorScrollWithDataContext | File: BlankPage.xaml (excerpt)
<!-- Red -->
<TextBlock Text="{Binding Red}"
    Grid.Column="0"
    Grid.Row="0"
    Foreground="Red" />
<Slider Grid.Column="0"
    Grid.Row="1"
    Value="{Binding Red, Mode=TwoWay}"
    ThumbToolTipValueConverter="{StaticResource hexConverter}"
    Orientation="Vertical"
    Foreground="Red" />
<TextBlock Text="{Binding Red, Converter={StaticResource hexConverter}}"
    Grid.Column="0"
    Grid.Row="2"
    Foreground="Red" />
...
<!-- Result -->
<Rectangle Grid.Column="3"
    Grid.Row="0"
    Grid.RowSpan="3">
    <Rectangle.Fill>
    <SolidColorBrush Color="{Binding Color}" />
    </Rectangle.Fill>
</Rectangle>
```

可以混合使用这两种方法。例如，你可以在 XAML 文件的资源集合中实例化 View Model：

```
<Page.Resources>
...
<local:RgbViewModel x:Key="rgbViewModel" />
...
</Page.Resources>
```

然后在可视化树中最早方便的位置，你可以设置 `DataContext` 属性：

```
<Grid ... DataContext="{StaticResource rgbViewModel}" ... >
```

或者：

```
<Grid ... DataContext="{Binding Source={StaticResource rgbViewModel}}" ... >
```

如果你想将 `DataContext` 设置为 View Model 的某个属性，第二种形式特别有用。当我开始讨论集合时，你会看到示例。

## 绑定和 TextBox

隔离底层业务逻辑的一大优势是，可以在不触及 View Model 的情况下彻底改造用户界面。例如，假设你想要一个类似于 ColorScroll 的颜色选择程序，但每个颜色分量都在 `TextBox` 中输入。这样的程序使用起来可能有点笨拙，但应该是可行的。

`ColorTextBoxes` 项目与 `ColorScrollWithDataContext` 程序具有相同的 `RgbViewModel` 类。代码隐藏文件也具有与该项目相同的构造函数：

项目：ColorTextBoxes | 文件：BlankPage.xaml.cs（摘录）

```
public BlankPage()
{
    this.InitializeComponent();
    this.DataContext = new RgbViewModel();

    // Initialize to highlight color
    (this.DataContext as RgbViewModel).Color =
        (this.Resources["ControlHighlightBrush"] as SolidColorBrush).Color;
}
```

XAML 文件实例化三个 `TextBox` 控件，并定义 `RgbViewModel` 的 `Red`、`Green` 和 `Blue` 属性之间的数据绑定：

项目：ColorTextBoxes | 文件：BlankPage.xaml（摘录）

```
<Page ... >
    <Style TargetType="TextBlock">
        <Setter Property="FontSize" Value="24" />
        <Setter Property="Margin" Value="24 0 0 0" />
        <Setter Property="VerticalAlignment" Value="Center" />
    </Style>

    <Style TargetType="TextBox">
        <Setter Property="Margin" Value="24 48 96 48" />
        <Setter Property="VerticalAlignment" Value="Center" />
    </Style>
</Page.Resources>
<Page Background="{StaticResource ApplicationPageBackgroundBrush}">
<Grid.ColumnDefinitions>
<ColumnDefinition Width="*" />
<ColumnDefinition Width="*" />
</Grid.ColumnDefinitions>
<Grid Grid.Column="0">
<Grid.RowDefinitions>
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
<RowDefinition Height="Auto" />
</Grid.RowDefinitions>
<Grid.ColumnDefinitions>
<ColumnDefinition Width="Auto" />
<ColumnDefinition Width="*" />
</Grid.ColumnDefinitions>
<TextBlock Text="Red: "
Grid.Row="0"
Grid.Column="0" />
<TextBox Text="{Binding Red, Mode=TwoWay}"
Grid.Row="0"
Grid.Column="1" />
<TextBlock Text="Green: "
Grid.Row="1"
Grid.Column="0" />
<TextBox Text="{Binding Green, Mode=TwoWay}"
Grid.Row="1"
Grid.Column="1" />
<TextBlock Text="Blue: "
Grid.Row="2"
Grid.Column="0" />
<TextBox Text="{Binding Blue, Mode=TwoWay}"
Grid.Row="2"
Grid.Column="1" />
</Grid>
<!--- Result --->
<Rectangle Grid.Column="1">
<Rectangle.Fill>
<SolidColorBrush Color="{Binding Color}" />
</Rectangle.Fill>
</Rectangle>
</Grid>
</Page>
```

程序运行时，各个 TextBox 控件将用带有过多小数位数的颜色值进行初始化（这我们现在可能已经预料到了），但这些值是正确的：

![](img/9d61d99743d35bdf4f16b955a5508be2_219_0.png)

现在点击其中一个 TextBox 控件，尝试输入另一个数字。没有任何反应。现在点击另一个 TextBox，或按 Tab 键将输入焦点移至下一个 TextBox。啊哈！你在第一个 TextBox 中输入的数字终于被确认，并用于更新颜色。

在尝试使用此程序时，你会发现 Windows Runtime 对在这些文本字符串中接受字母和符号非常宽松，而不会引发异常，但你输入的任何新值只有在 TextBox 失去输入焦点时才会生效。

这种行为是出于设计考虑。假设绑定到 TextBox 的 View Model 正在使用 Model 通过网络连接更新数据库。当用户在 TextBox 中输入文本时——也许会出错并退格删除——你真的希望每一次更改都通过网络传输吗？出于这个原因，只有在 TextBox 失去输入焦点时，其中的用户输入才被视为已完成并准备好进行处理。

不幸的是，目前没有选项可以更改此行为。此外，无法在这些数据绑定中包含验证。如果 TextBox 的绑定行为无法接受，你唯一的真正选择是放弃此情况的绑定，改用 TextChanged 事件处理程序。

ColorTextBoxesWithEvents 项目展示了一种可能的方法。该项目仍然使用相同的 RgbViewModel 类。XAML 文件与之前的项目类似，只是 TextBox 控件现在有名称并分配了 TextChanged 处理程序：

项目：ColorTextBoxesWithEvents | 文件：BlankPage.xaml（摘录）

```
<TextBlock Text="Red: "
 Grid.Row="0"
 Grid.Column="0" />

<TextBox Name="redTextBox"
 Grid.Row="0"
 Grid.Column="1"
 Text="0"
 TextChanged="OnTextBoxTextChanged" />

<TextBlock Text="Green "
 Grid.Row="1"
 Grid.Column="0" />

<TextBox Name="greenTextBox"
 Grid.Row="1"
 Grid.Column="1"
 Text="0"
 TextChanged="OnTextBoxTextChanged" />

<TextBlock Text="Blue "
 Grid.Row="2"
 Grid.Column="0" />

<TextBox Name="blueTextBox"
 Grid.Row="2"
 Grid.Column="1"
 Text="0"
 TextChanged="OnTextBoxTextChanged" />
```

不过，Rectangle 仍然与早期程序中具有相同的数据绑定。

由于我们正在替换双向绑定，不仅需要在 TextBox 控件上添加事件处理程序，还需要为 RgbViewModel 的 PropertyChanged 事件安装处理程序。当 View Model 属性更改时更新 TextBox 相当容易——这可以防止出现小数点和一串零——但我还决定要实际验证用户输入的文本：

项目：ColorTextBoxesWithEvents | 文件：BlankPage.xaml.cs（摘录）

```
public sealed partial class BlankPage : Page
{
    RgbViewModel rgbViewModel;
    Brush textBoxTextBrush;
    Brush textBoxErrorBrush = new SolidColorBrush(Colors.Red);

    public BlankPage()
    {
        this.InitializeComponent();

        // Get TextBox brush
        textBoxTextBrush = this.Resources["TextBoxTextBrush"] as SolidColorBrush;

        // Create RgbViewModel and save as field
        rgbViewModel = new RgbViewModel();
        rgbViewModel.PropertyChanged += OnRgbViewModelPropertyChanged;
        this.DataContext = rgbViewModel;
    }
```
