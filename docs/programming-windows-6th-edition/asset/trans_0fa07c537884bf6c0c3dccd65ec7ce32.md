

```csharp
public sealed partial class GradientButton : Button
{
    public GradientButton()
    {
        this.InitializeComponent();
    }
}
```

这个类的主体与第一个 GradientButton 类非常相似，只是实例构造函数除了调用 InitializeComponent 之外不做任何其他操作。没有属性更改处理程序。它在 DependencyPropertiesWithBindings 项目中的样子如下：

项目：DependencyPropertiesWithBindings / 文件：GradientButton.xaml.cs

```csharp
public sealed partial class GradientButton : Button
{
    static GradientButton()
    {
        Color1Property =
            DependencyProperty.Register("Color1",
                                        typeof(Color),
                                        typeof(GradientButton),
                                        new PropertyMetadata(Colors.White));

        Color2Property =
            DependencyProperty.Register("Color2",
                                        typeof(Color),
                                        typeof(GradientButton),
                                        new PropertyMetadata(Colors.Black));
    }

    public static DependencyProperty Color1Property { private set; get; }
    public static DependencyProperty Color2Property { private set; get; }

    public GradientButton()
    {
        this.InitializeComponent();
    }

    public Color Color1
    {
        set { SetValue(Color1Property, value); }
        get { return (Color)GetValue(Color1Property); }
    }

    public Color Color2
    {
        set { SetValue(Color2Property, value); }
        get { return (Color)GetValue(Color2Property); }
    }
}
```

首次创建时，GradientButton.xaml 文件有一个根元素，指示该类派生自 UserControl：

```xaml
<UserControl
    x:Class="DependencyPropertiesWithBindings.GradientButton">
</UserControl>
```

同样将其更改为 Button：

```xaml
<Button
    x:Class="DependencyPropertiesWithBindings.GradientButton">
    ...
</Button>
```

通常，当你在 XAML 文件的根标签之间放置内容时，你隐式地设置了 Content 属性。但在这种情况下，我们不想设置 Button 的 Content 属性。我们想将 GradientButton 的 Foreground 属性设置为 LinearGradientBrush。这需要使用 Button.Foreground 的属性元素标签。以下是完整的 XAML 文件：

项目：DependencyPropertiesWithBindings | 文件：GradientButton.xaml

```xaml
<Button
    x:Class="DependencyPropertiesWithBindings.GradientButton"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Name="root">
    <Button.Foreground>
        <LinearGradientBrush>
            <GradientStop Offset="0"
                Color="{Binding ElementName=root,
                Path=Color1}" />
            <GradientStop Offset="1"
                Color="{Binding ElementName=root,
                Path=Color2}" />
        </LinearGradientBrush>
    </Button.Foreground>
</Button>
```

请注意设置 GradientStop 对象的 Color 属性的巧妙方式：根元素被命名为 "root"，以便它可以成为两个引用自定义依赖属性的数据绑定的源。

此项目的 BlankPage.xaml 文件与前一个项目相同，结果也相同。

## RadioButton 标签

一组 RadioButton 控件允许用户在多个互斥项中进行选择。从程序的角度来看，通常将特定组中的每个 RadioButton 与枚举的一个成员对应，并能从 RadioButton 对象识别枚举值是很方便的。这样可以让组中的所有按钮共享同一个事件处理程序。

Tag 属性非常适合此目的。例如，假设你想编写一个程序来试验由 Shape 类定义的 StrokeStartLineCap、StrokeEndLineCap 和 StrokeLineJoin 属性。在渲染粗线时，这些属性控制线条末端的形状以及两条线连接处的形状。前两个属性设置为 PenLineCap 枚举类型的成员，第三个属性设置为 PenLineJoin 枚举的成员。

例如，PenLineJoin 枚举的一个成员是 Bevel。你可以定义一个 RadioButton 来表示此选项，如下所示：

```xaml
<RadioButton Content="Bevel Join"
    Tag="Bevel" />
```

问题是，“Bevel”被 XAML 解析器解释为字符串，因此在代码隐藏文件的事件处理程序中，你需要使用 switch 和 case 来区分不同的字符串，或者使用 Enum.TryParse 将字符串转换为实际的 PenLineJoin.Bevel 值。

定义 Tag 属性的更好方法是将其拆分为属性元素，并明确指示它被设置为 PenLineJoin 类型的值：

```xaml
<RadioButton Content="Bevel Join">
    <RadioButton.Tag>
        <PenLineJoin>Bevel</PenLineJoin>
    </RadioButton.Tag>
</RadioButton>
```

当然，这有点麻烦。尽管如此，我在 LineCapsAndJoins 项目中使用了这种方法。XAML 文件为三个 Shape 属性定义了三组 RadioButton 控件。每组包含三个或四个控件，分别对应相应的枚举成员。

项目：LineCapsAndJoins | 文件：Page.xaml（摘录）

```xaml
<Grid Background="{StaticResource PageBackgroundBrush}">
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>

    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="Auto" />
    </Grid.ColumnDefinitions>

    <StackPanel Name="startLineCapPanel"
        Grid.Row="0" Grid.Column="0"
        Margin="24">
        <RadioButton Content="Flat start"
            Checked="OnStartLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Flat</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Round start"
            Checked="OnStartLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Round</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Square start"
            Checked="OnStartLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Square</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Triangle start"
            Checked="OnStartLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Triangle</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
    </StackPanel>
    <StackPanel Name="endLineCapPanel"
        Grid.Row="0" Grid.Column="2"
        Margin="24">
        <RadioButton Content="Flat end"
            Checked="OnEndLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Flat</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Round end"
            Checked="OnEndLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Round</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Square end"
            Checked="OnEndLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Square</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Triangle End"
            Checked="OnEndLineCapRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineCap>Triangle</PenLineCap>
            </RadioButton.Tag>
        </RadioButton>
    </StackPanel>
    <StackPanel Name="lineJoinPanel"
        Grid.Row="1" Grid.Column="1"
        HorizontalAlignment="Center"
        Margin="24">
        <RadioButton Content="Bevel join"
            Checked="OnLineJoinRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineJoin>Bevel</PenLineJoin>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Miter join"
            Checked="OnLineJoinRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineJoin>Miter</PenLineJoin>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="Round join"
            Checked="OnLineJoinRadioButtonChecked">
            <RadioButton.Tag>
                <PenLineJoin>Round</PenLineJoin>
            </RadioButton.Tag>
        </RadioButton>
    </StackPanel>
    <Polyline Name="polyline"
        Grid.Row="0"
        Grid.Column="1"
        Points="0 0, 500 0, 1000 0"
        Stroke="{StaticResource ApplicationTextBrush}"
        StrokeThickness="100"
        Stretch="Fill"
        Margin="24" />
</Grid>
```

三组 RadioButton 控件各自位于自己的 StackPanel 中，每个 StackPanel 内的所有控件都共享 Checked 事件的同一个处理程序。

标记中没有将任何 RadioButton 设置为选中状态。这是代码隐藏文件中构造函数的责任。在标记底部有一个粗线条 Polyline，等待设置其 StrokeStartLineCap、StrokeEndLineCap 和 StrokeLineJoin 属性。这发生在代码隐藏文件中的三个 Checked 事件处理程序中：

