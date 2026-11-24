
在我的 GradientButton 控件中，我希望 Foreground 属性是一个 LinearGradientBrush，并且希望 Color1 和 Color2 属性是两个 GradientStop 对象的颜色。因此定义了两个 GradientStop 对象作为字段：

```
GradientStop gradientStop1, gradientStop2;
```

类的常规实例构造函数会创建这些对象以及 LinearGradientBrush，并将其设置为 Foreground 属性：

```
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
```

请注意，两个 GradientStop 对象的属性初始化器如何访问 Color1 和 Color2 属性。LinearGradientBrush 中的颜色就是通过这种方式设置为两个依赖属性所定义的默认颜色的。

你可能还记得，在定义两个依赖属性时，指定了一个名为 OnColorChanged 的方法，以便在 Color1 或 Color2 属性值更改时调用。由于此属性更改方法在静态构造函数中被引用，因此该方法本身也必须是静态的：

```
static void OnColorChanged(DependencyObject obj, DependencyPropertyChangedEventArgs args)
{
```

现在这有点奇怪，因为定义这个 GradientButton 类的整个目的是在应用程序中多次使用它，而现在我们却定义了一个静态属性，每当此类实例中的 Color1 或 Color2 属性更改时就会调用它。你怎么知道此方法调用适用于哪个实例？

简单：它是第一个参数。传递给此 OnColorChanged 方法的第一个参数始终是一个 GradientButton 对象，你可以安全地将其强制转换为 GradientButton，然后访问特定 GradientButton 实例中的字段和属性。

我在静态属性更改方法中喜欢做的事情是调用同名的实例方法，并将第二个参数传递给它：

```
static void OnColorChanged(DependencyObject obj, DependencyPropertyChangedEventArgs args)
{
    (obj as GradientButton).OnColorChanged(args);
}

void OnColorChanged(DependencyPropertyChangedEventArgs args)
{
    OnColorChanged(DependencyPropertyChangedEventArgs args)
}
```

然后，第二个方法完成所有工作，访问类的实例字段和属性。

DependencyPropertyChangedEventArgs 对象包含一些有用信息。Property 属性的类型是 DependencyProperty，指示更改的属性。在此示例中，Property 属性将是 Color1Property 或 Color2Property。DependencyPropertyChangedEventArgs 还具有名为 OldValue 和 NewValue 的属性，类型为 object。

在 GradientButton 中，属性更改处理程序从 NewValue 设置相应 GradientStop 对象的 Color 属性：

```
void OnColorChanged(DependencyPropertyChangedEventArgs args)
{
    if (args.Property == Color1Property)
        gradientStop1.Color = (Color)args.NewValue;

    if (args.Property == Color2Property)
        gradientStop2.Color = (Color)args.NewValue;
}
```

GradientButton 就介绍完了。剩下的唯一工作是以对你有意义的方式将所有这些部分排列在类中。我喜欢将所有字段放在顶部，然后是静态构造函数、静态属性，接着是实例构造函数、实例属性和所有方法。以下是 DependencyProperties 项目中的完整 GradientButton 类：

项目：DependencyProperties | 文件：GradientButton.cs

```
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

```
gradientStop1.Color = this.Color1;
```

在调用属性更改处理程序时，Color1 属性已经设置为新值。

此项目中的 XAML 文件定义了几个样式，其中一个样式包含用于 Color1 和 Color2 的 Setter 元素，并将这些样式应用于两个 GradientButton 实例。此 XAML 文件中对 GradientButton 的任何引用都必须前面加上与定义 GradientButton 的 DependencyProperties 命名空间关联的本地 XML 命名空间。请注意 Style 的 TargetType 中以及实例化按钮时的 local 前缀：

项目：DependencyProperties | 文件：BlankPage.xaml（摘录）

```
<Page ...
    xmlns:... >
    <Page.Resources>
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

![](img/9d61d99743d35bdf4f16b955a5508be2_184_0.png)

我无法做到的是在 GradientButton 标记中本地设置 Color1 和 Color2，但我假设这只是一个怪癖，会在 Windows 8 发布之前消失。

我想向你展示一种创建 GradientButton 类的替代方法，它允许你在 XAML 中定义 LinearGradientBrush 并消除属性更改处理程序。感兴趣吗？

在单独的项目中，不要添加新项目并从列表中选择类，而是添加新项目，从列表中选择用户控件，并将其命名为 GradientButton。和往常一样，你会得到一对文件：GradientButton.xaml 和 GradientButton.xaml.cs。GradientButton 类派生自 UserControl。以下是 GradientButton.xaml.cs 文件中的类定义：

```
public sealed partial class GradientButton : UserControl
{
public GradientButton()
{
this.InitializeComponent();
}
}
```

将基类从 UserControl 更改为 Button：
