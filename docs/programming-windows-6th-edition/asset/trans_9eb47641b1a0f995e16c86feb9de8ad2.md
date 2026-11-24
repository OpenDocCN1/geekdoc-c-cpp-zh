

```
// Foreground
gray = (byte)(255 - gray);
txtblkBrush.Color = Color.FromArgb(255, gray, gray, gray);
}
```

乍一看，这似乎没什么不同，因为两个 Color 对象正在以视频帧率被创建和丢弃。但这里说对象是不对的，因为 Color 是一个结构体而不是类。更准确地说，是 Color 值。这些 Color 值存储在栈上，而不是需要从堆分配内存。

尽可能避免频繁从堆分配内存，尤其是当这种情况每秒发生 60 次时。但我最喜欢这个例子的一点是，SolidColorBrush 对象在 Windows 运行时合成系统中保持存活的理念。这个程序实际上是深入到那个合成层，更改画笔的一个属性，以便它以不同的方式呈现。

这个程序还说明了依赖属性的部分奇妙之处。依赖属性的设计目的是以非常结构化的方式响应更改。正如你将发现的，Windows 运行时内置的动画设施只能针对依赖属性，而使用 CompositionTarget.Rendering 进行的“手动”动画几乎有相同的限制。幸运的是，TextBlock 的 Foreground 属性和 Grid 的 Background 属性都是 Brush 类型的依赖属性，SolidColorBrush 的 Color 属性也是一个依赖属性。

确实，每当你遇到一个依赖属性时，可能会问自己：“我该如何为其添加动画？” 例如，GradientStop 类中的 Offset 属性是一个依赖属性，你可以为其添加动画以产生一些有趣的效果。

以下是 RainbowEight 项目的 XAML 文件：

```
Project: RainbowEight File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Name="txtblk"
        Text="8"
        FontFamily="Cooper Black"
        FontSize="1"
        HorizontalAlignment="Center">
    </TextBlock>
    <TextBlock Foreground>
    <LinearGradientBrush x:Name="gradientBrush">
        <GradientStop Offset="0.0" Color="Red" />
        <GradientStop Offset="0.14" Color="Orange" />
        <GradientStop Offset="0.28" Color="Yellow" />
        <GradientStop Offset="0.43" Color="Green" />
        <GradientStop Offset="0.57" Color="Blue" />
        <GradientStop Offset="0.71" Color="Indigo" />
        <GradientStop Offset="0.86" Color="Violet" />
        <GradientStop Offset="1.00" Color="Red" />
        <GradientStop Offset="1.14" Color="Orange" />
        <GradientStop Offset="1.28" Color="Yellow" />
        <GradientStop Offset="1.43" Color="Green" />
        <GradientStop Offset="1.57" Color="Blue" />
        <GradientStop Offset="1.71" Color="Indigo" />
        <GradientStop Offset="1.86" Color="Violet" />
        <GradientStop Offset="2.00" Color="Red" />
    </LinearGradientBrush>
    </TextBlock.Foreground>
    </TextBlock>
</Grid>
```

其中许多 GradientStop 对象的 Offset 值高于 1，因此它们不会可见。此外，TextBlock 本身也不太明显，因为它的 FontSize 为 1。但是，在其 Loaded 事件期间，Page 类会获取该微小 TextBlock 的 ActualHeight 并将其保存在一个字段中。然后它启动一个 CompositionTarget.Rendering 事件：

```
Project: RainbowEight | File: BlankPage.xaml (excerpt)
public sealed partial class BlankPage : Page
{
    double txtblkBaseSize; // ie, for 1-pixel FontSize

    public BlankPage()
    {
        this.InitializeComponent();
        Loaded += OnPageLoaded;
    }

    void OnPageLoaded(object sender, RoutedEventArgs args)
    {
        txtblkBaseSize = txtblk.ActualHeight;
        CompositionTarget.Rendering += OnCompositionTargetRendering;
    }

    void OnCompositionTargetRendering(object sender, object args)
    {
        // Set FontSize as large as it can be
        txtblk.FontSize = this.ActualHeight / txtblkBaseSize;

        // Calculate t from 0 to 1 repetitively
        RenderingEventArgs renderingArgs = args as RenderingEventArgs;
        double t = (0.25 * renderingArgs.RenderingTime.TotalSeconds) % 1;

        // Loop through GradientStop objects
        for (int index = 0; index < gradientBrush.GradientStops.Count; index++)
        {
            gradientBrush.GradientStops[index].Offset = index / 7.0 - t;
        }
    }
}
```

在 CompositionTargetRendering 处理程序中，TextBlock 的 FontSize 根据 Page 的 ActualHeight 属性进行增大。它不会是页面的完整高度，因为 TextBlock 的 ActualHeight 包含下降字符和变音符号的空间，但它会尽可能地大，并且在显示切换方向时会发生变化。

此外，CompositionTargetRendering 处理程序还会更改 LinearGradientBrush 的所有 Offset 属性，以实现动画彩虹效果，恐怕这个效果无法在本书的静态页面上完全呈现：

![](img/9d61d99743d35bdf4f16b955a5508be2_104_0.png)

你可能会问：以视频显示的帧率更改 TextBlock 的 FontSize 属性是不是效率低下？为 Page 设置 SizeChanged 处理程序并在那时执行是不是更合理？

也许有一点。但是，依赖属性的另一个特性是，除非属性真正发生更改，否则对象不会注册更改。如果将属性设置为它已经具有的值，则什么都不会发生，你可以通过在 TextBlock 本身上附加 SizeChanged 处理程序来验证这一点。

## 使用面板的布局

Windows 运行时程序通常由一个或多个从 Page 派生的类组成。每个页面都包含一个由父子层次结构连接的元素可视化树。Page 对象只能将其 Content 属性设置为一个子项，但在大多数情况下，这个子项是从 Panel 派生的类的实例。Panel 定义了一个名为 Children 的属性，其类型为 UIElementCollection——一个 UIElement 派生项的集合，包括其他面板。

这些 Panel 派生类构成了 Windows 运行时动态布局系统的核心。当页面的大小或方向发生变化时，面板可以重新组织其子项以最佳方式填充可用空间。每种类型的面板安排其子项的方式不同。例如，Grid 以行和列排列其子项。StackPanel 水平或垂直堆叠其子项。VariableSizedWrapGrid 也水平或垂直堆叠其子项，但如果需要，则会使用额外的行或列，很像 Windows 8 开始屏幕。Canvas 允许其子项位于特定的像素位置。

使布局系统变得复杂的是平衡父项和子项之间冲突的需求。在某种程度上，布局系统需要是“子驱动”的，即每个子项都应该被允许确定自己需要多大，并为自己获取足够的屏幕空间。但布局系统也需要是“父驱动”的。随时，页面的大小都是固定的，不能给可视化树中的后代提供比它可用空间更多的空间。

例如，一个简单的 HTML 页面的宽度是父驱动的，因为它受视频显示或浏览器窗口宽度的限制。但是，页面的高度是子驱动的，因为它取决于页面的内容。如果该高度超过了浏览器窗口的高度，则需要滚动条。

Windows 8 开始屏幕则正好相反：能够垂直容纳的应用程序磁贴数量是父驱动的，因为它基于屏幕高度。此磁贴显示的宽度是子驱动的。如果磁贴水平延伸到屏幕之外，则必须通过滚动将其移入视图中。

## 边框元素

与布局相关的两个最重要的属性是 HorizontalAlignment 和 VerticalAlignment。这些属性由 FrameworkElement 定义，并设置为同名枚举的成员：HorizontalAlignment 和 VerticalAlignment。

如你在第 3 章“基本事件处理”中所见，HorizontalAlignment 和 VerticalAlignment 的默认值不是 Left 和 Top。相反，它们是 HorizontalAlignment.Stretch 和

