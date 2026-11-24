

特定 GradientButton 实例中的属性。

在静态属性更改方法中，我喜欢做的是调用同名的实例方法，并将其作为第二个参数传递：

```csharp
static void OnColorChanged(DependencyObject obj, DependencyPropertyChangedEventArgs args)
{
    (obj as GradientButton).OnColorChanged(args);
}

void OnColorChanged(DependencyPropertyChangedEventArgs args)
{
}
```

然后这个第二个方法完成所有工作，访问类的实例字段和属性。

DependencyPropertyChangedEventArgs 对象包含一些有用信息。Property 属性的类型是 DependencyProperty，并指示更改的属性。在此示例中，Property 属性将是 Color1Property 或 Color2Property。DependencyPropertyChangedEventArgs 还具有名为 OldValue 和 NewValue 的属性，类型为 object。

在 GradientButton 中，属性更改处理程序从 NewValue 设置相应 GradientStop 对象的 Color 属性：

```csharp
void OnColorChanged(DependencyPropertyChangedEventArgs args)
{
    if (args.Property == Color1Property)
        gradientStop1.Color = (Color)args.NewValue;

    if (args.Property == Color2Property)
        gradientStop2.Color = (Color)args.NewValue;
}
```

GradientButton 就这些了。剩下的唯一工作是以对你有意义的方式将所有这些部分排列在类中。我喜欢把所有字段放在最上面，接着是静态构造函数，然后是静态属性，接着是实例构造函数、实例属性和所有方法。以下是 DependencyProperties 项目中的完整 GradientButton 类：

项目：DependencyProperties | 文件：GradientButton.cs
```csharp
using Windows.UI;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Media;

namespace DependencyProperties
{
    public class GradientButton : Button
    {
        GradientStop gradientStop1, gradientStop2;

        static GradientButton()
        {
            Color1Property =
                DependencyProperty.Register("Color1",
                    typeof(Color),
                    typeof(GradientButton),
                    new PropertyMetadata(Colors.White, OnColorChanged));

            Color2Property =
                DependencyProperty.Register("Color2",
                    typeof(Color),
                    typeof(GradientButton),
                    new PropertyMetadata(Colors.Black, OnColorChanged));
        }

        public static DependencyProperty Color1Property { private set; get; }
        public static DependencyProperty Color2Property { private set; get; }

        public GradientButton()
        {
            gradientStop1 = new GradientStop
            {
                Offset = 0,
                Color = this.Color1
            };

            gradientStop2 = new GradientStop
            {
                Offset = 1,
                Color = this.Color2
            };

            LinearGradientBrush brush = new LinearGradientBrush();
            brush.GradientStops.Add(gradientStop1);
            brush.GradientStops.Add(gradientStop2);

            this.Foreground = brush;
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

        static void OnColorChanged(DependencyObject obj,
            DependencyPropertyChangedEventArgs args)
        {
            (obj as GradientButton).OnColorChanged(args);
        }

        void OnColorChanged(DependencyPropertyChangedEventArgs args)
        {
            if (args.Property == Color1Property)
                gradientStop1.Color = (Color)args.NewValue;

            if (args.Property == Color2Property)
                gradientStop2.Color = (Color)args.NewValue;
        }
    }
}
```

编写属性更改处理程序还有其他一些方法。如果为每个属性指定单独的处理程序，则不需要查看事件参数的 Property 属性。与其访问 NewValue 属性，不如直接从类中获取属性值，例如：

```csharp
gradientStop1.Color = this.Color1;
```

在调用属性更改处理程序时，Color1 属性已经设置为新值。

此项目中的 XAML 文件定义了几个样式，一个带有用于 Color1 和 Color2 的 Setter 元素，并将这些样式应用于两个 GradientButton 实例。此 XAML 文件中对 GradientButton 的任何引用都必须前置与定义 GradientButton 的 DependencyProperties 命名空间关联的本地 XML 命名空间。请注意 Style 的 TargetType 和实例化按钮时的 local 前缀：

项目：DependencyProperties | 文件：BlankPage.xaml（摘录）
```xml
<Page ...
    xmlns:... >
    ...
    <Style x:Key="baseButtonStyle" TargetType="local:GradientButton">
        <Setter Property="FontSize" Value="48" />
        <Setter Property="HorizontalAlignment" Value="Center" />
        <Setter Property="Margin" Value="0 12" />
    </Style>

    <Style x:Key="blueRedButtonStyle"
           TargetType="local:GradientButton"
           BasedOn="{StaticResource baseButtonStyle}">
        <Setter Property="Color1" Value="Blue" />
        <Setter Property="Color2" Value="Red" />
    </Style>
</Page.Resources>

<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel>
        <local:GradientButton Content="GradientButton #1"
                              Style="{StaticResource baseButtonStyle}" />
        <local:GradientButton Content="GradientButton #2"
                              Style="{StaticResource blueRedButtonStyle}" />
    </StackPanel>
</Grid>
</Page>
```

第一个获取 Color1 和 Color2 的默认设置，第二个获取样式中定义的设置。如下所示：

![](img/6954614f8f991964a7238f0df4510617_184_0.png)

我无法做到的是在 GradientButton 标记中本地设置 Color1 和 Color2，但我假设这只是一个在 Windows 8 发布前就会消失的小怪癖。

我想向你展示一种创建 GradientButton 类的替代方法，它允许你在 XAML 中定义 LinearGradientBrush 并消除属性更改处理程序。感兴趣吗？

在单独的项目中，不要添加新项并从列表中选择 Class，而是添加新项，从列表中选择 User Control，并将其命名为 GradientButton。和往常一样，你会得到一对文件：GradientButton.xaml 和 GradientButton.xaml.cs。GradientButton 类派生自 UserControl。以下是 GradientButton.xaml.cs 文件中的类定义：

```csharp
public sealed partial class GradientButton : UserControl
{
    public GradientButton()
    {
        this.InitializeComponent();
    }
}
```

将基类从 UserControl 更改为 Button：

```csharp
public sealed partial class GradientButton : Button
{
    public GradientButton()
    {
        this.InitializeComponent();
    }
}
```

这个类的主体与第一个 GradientButton 类非常相似，只是实例构造函数除了调用 InitializeComponent 外不做任何事情。没有属性更改处理程序。它在 DependencyPropertiesWithBindings 项目中的样子如下：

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

初次创建时，GradientButton.xaml 文件有一个根元素，指示该类派生自

