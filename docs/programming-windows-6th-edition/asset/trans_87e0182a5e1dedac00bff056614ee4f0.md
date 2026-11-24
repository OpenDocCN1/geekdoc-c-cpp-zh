

当你更改页面的方向或大小时，数字会被更新。这就是数据绑定如此出色的原因。在内部，当源属性发生变化时，数据绑定会收到通知，以便它可以更改目标属性，但应用程序源代码似乎没有事件处理程序和活动部件。

不幸的是，由于放弃了对 Run 的绑定，我们也失去了信息箭头。那么，为什么数据绑定在 TextBlock 的 Text 属性上有效，但在 Run 的 Text 属性上无效呢？

这很简单。数据绑定的目标必须是依赖属性。当你在代码中使用 SetBinding 方法定义数据绑定时，这一事实显而易见。这就是区别：TextBlock 的 Text 属性由 TextProperty 依赖属性支持，但 Run 的 Text 属性不是。它是一个普通的旧属性，不能作为数据绑定的目标。XAML 解析器可能不应该允许在 Run 的 Text 属性上设置绑定，但它确实允许。

在第 4 章中，我将向你展示如何使用 StackPanel 在使用数据绑定的 WhatSize 版本中找回箭头。

## 计时器和动画

有时，Metro 风格的应用程序需要以固定间隔接收周期性事件。例如，时钟应用程序可能需要每秒更新一次显示。DispatcherTimer 类非常适合这项工作。设置计时器间隔，为 Tick 事件设置处理程序，然后开始运行。

下面是数字时钟应用程序的 XAML 文件。它只是一个大的 TextBlock：

```
Project: DigitalClock | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Name="txtblk"
    FontFamily="Lucida Console"
    FontSize="120"
    HorizontalAlignment="Center"
    VerticalAlignment="Center" />
</Grid>
```

代码隐藏文件创建一个间隔为 1 秒的 DispatcherTimer，并在事件处理程序中设置 TextBlock 的 Text 属性。

项目：DigitalClock | 文件：BlankPage.xaml.cs (摘录)

```
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        DispatcherTimer timer = new DispatcherTimer();
        timer.Interval = TimeSpan.FromSeconds(1);
        timer.Tick += OnTimerTick;
        timer.Start();
    }

    void OnTimerTick(object sender, object e)
    {
        txtblk.Text = DateTime.Now.ToString("h:mm:ss tt");
    }
}
```

效果如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_98_0.png)

对 Tick 处理程序的调用发生在与用户界面其余部分相同的执行线程中，因此如果程序正在该线程中忙于做某事，这些调用不会中断该工作，并且可能会变得有些不规律，甚至会跳过几个节拍。在多页应用程序中，你可能希望在 OnNavigatedTo 重写中启动计时器，并在 OnNavigatedFrom 中停止它，以避免程序在页面不可见时浪费时间执行工作。

这很好地说明了桌面 Windows 应用程序和 Metro 风格应用程序更新视频显示的方式之间的区别。两种类型的应用程序都使用计时器来实现时钟，但 Metro 风格应用程序不是通过每秒无效化窗口内容来绘制和重绘文本，而是仅通过更改现有元素的某个属性来改变其视觉外观。

你可以将 DispatcherTimer 设置为任意低的间隔，但你无法以快于视频显示帧率的速度收到 Tick 处理程序的调用，该帧率可能是 60 Hz 或大约 17 毫秒的周期。当然，以快于帧率的速度更新视频显示没有意义。在帧率处精确更新显示可以让你获得尽可能平滑的动画。如果你想以这种方式执行动画，请不要使用 DispatcherTimer。更好的选择是静态 CompositionTarget.Rendering 事件，它专门设计为在屏幕刷新之前被调用。

比 CompositionTarget.Rendering 更好的选择是 Windows Runtime 提供的所有动画类。这些类允许你在 XAML 或代码中定义动画，它们有很多选项，并且其中一些在后台线程中执行。

但在我介绍动画类之前——也许即使在介绍之后——CompositionTarget.Rendering 事件也非常适合执行动画。这些动画有时被称为“手动”动画，因为程序本身必须根据经过时间执行一些计算。

下面是一个名为 ExpandingText 的小项目，它在 CompositionTarget.Rendering 事件处理程序中更改 TextBlock 的 FontSize，使文本大小变化。XAML 文件只是实例化一个 TextBlock：

```
Project: ExpandingText | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Name="txtblk"
        Text="Hello, Windows 8!"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

在代码隐藏文件中，构造函数只需设置一个事件处理程序即可启动 CompositionTarget.Rendering 事件。传递给该处理程序的第二个参数定义为 object 类型，但实际上是 RenderingEventArgs 类型，它有一个名为 RenderingTime 的 TimeSpan 属性，可让你获取应用程序启动以来的经过时间：

```
Project: ExpandingText | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
        CompositionTarget.Rendering += OnCompositionTargetRendering;
    }
    void OnCompositionTargetRendering(object sender, object args)
    {
        RenderingEventArgs renderingArgs = args as RenderingEventArgs;
        double t = (0.25 * renderingArgs.RenderingTime.TotalSeconds) % 1;
        double scale = t < 0.5 ? 2 * t : 2 - 2 * t;
        txtblk.FontSize = 1 + scale * 143;
    }
```

我稍微对这段代码进行了泛化。对 t 的计算会使其在 4 秒内反复从 0 增加到 1。在同样的 4 秒内，scale 的值从 0 变到 1 再变回 0，因此 FontSize 从 1 变到 144 再变回 1。（代码确保 FontSize 永远不会设置为零，否则会引发异常）当你运行此程序时，一开始可能会看到一点卡顿，因为字体需要以多种不同的大小进行光栅化。但一旦进入节奏，它就相当平滑，而且绝对没有闪烁。

还可以对颜色进行动画，我将向你展示两种不同的方法。第二种方法比第一种更好，但我想在这里说明一个问题，因此下面是 ManualBrushAnimation 项目的 XAML 文件：

```
Project: ManualBrushAnimation | File: BlankPage.xaml (excerpt)
<Grid Name="contentGrid">
    <TextBlock Name="txtblk"
        Text="Hello, Windows 8!"
        FontFamily="Times New Roman"
        FontSize="96"
        FontWeight="Bold"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

Grid 和 TextBlock 都没有定义显式画笔。根据动画颜色创建这些画笔是 CompositionTarget.Rendering 事件处理程序的工作：

```
Project: ManualBrushAnimation | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();
        CompositionTarget.Rendering += OnCompositionTargetRendering;
    }
    void OnCompositionTargetRendering(object sender, object args)
    {
        RenderingEventArgs renderingArgs = args as RenderingEventArgs;
        double t = (0.25 * renderingArgs.RenderingTime.TotalSeconds) % 1;
        t = t < 0.5 ? 2 * t : 2 - 2 * t;
    }
```

// Background
byte gray = (byte)(255 * t);
Color clr = Color.FromArgb(255, gray, gray, gray);
contentGrid.Background = new SolidColorBrush(clr);

// Foreground
gray = (byte)(255 - gray);
clr = Color.FromArgb(255, gray, gray, gray);
txtblk.Foreground = new SolidColorBrush(clr);
}
}

随着 Grid 的背景颜色从黑色变为白色再变回，TextBlock 的前景颜色从白色变为黑色再变回，两者在中途相遇。

效果不错，但请注意，两个 SolidColorBrush 对象正在以视频显示的帧率（可能是每秒约 60 次）创建，并且这些对象也同样迅速被丢弃。这不是必须的。一种更好的方法是在 XAML 文件中最初创建两个 SolidColorBrush 对象：

```
Project: ManualColorAnimation | File: BlankPage.xaml (excerpt)
<Grid>
    <Grid.Background>
        <SolidColorBrush x:Name="gridBrush" />
    </Grid.Background>

    <TextBlock Text="Hello, Windows 8!"
        FontFamily="Times New Roman"
        FontSize="96"
        FontWeight="Bold"
        HorizontalAlignment="Center"
        VerticalAlignment="Center">
        <TextBlock.Foreground>
            <SolidColorBrush x:Name="txtblkBrush" />
        </TextBlock.Foreground>
    </TextBlock>
</Grid>
```

这些 SolidColorBrush 对象在整个程序运行期间都存在，并且它们被赋予名称，以便从 CompositionTarget.Rendering 处理程序轻松访问：

```
Project: ManualColorAnimation | File: BlankPage.xaml.cs (excerpt)
void OnCompositionTargetRendering(object sender, object args)
{
    RenderingEventArgs renderingArgs = args as RenderingEventArgs;
    double t = (0.25 * renderingArgs.RenderingTime.TotalSeconds) % 1;
    t = t < 0.5 ? t * 2 : t * 2 - 2 * t;

    // Background
    byte gray = (byte)(255 * t);
    gridBrush.Color = Color.FromArgb(255, gray, gray, gray);

