

protected override void OnLaunched(LaunchActivatedEventArgs args)
{
    TextBlock txtblk = new TextBlock
    {
        Text = "Stripped-Down Windows 8",
        FontFamily = new FontFamily("Lucida sans Typewriter"),
        FontSize = 96,
        Foreground = new SolidColorBrush(Colors.Red),
        HorizontalAlignment = Windows.UI.Xaml.HorizontalAlignment.Center,
        VerticalAlignment = Windows.UI.Xaml.VerticalAlignment.Center
    };

    Window.Current.Content = txtblk;
    Window.Current.Activate();
}
}

这就是你所需要的全部（如果你希望TextBlock使用默认属性，那显然还要少得多）。静态Main方法是入口点，它创建一个新的App对象并启动它，而OnLaunched重写创建一个TextBlock并将其设为应用程序默认窗口的内容。我不会在本书中继续探讨这种创建Metro风格应用程序的方法，但显然它是可行的。

## XAML 语法

Metro风格应用程序被分为代码和标记，因为各有所长。尽管标记在执行复杂逻辑或计算任务方面存在局限，但还是应该尽可能将程序放入标记中。标记更易于使用工具进行编辑，并且能更清晰地展示页面的视觉布局。当然，标记中的一切都是字符串，因此标记在表示复杂对象时有时会变得笨拙。由于标记没有编程语言中常见的循环处理，它也容易出现重复。

### 代码中的渐变画刷

Grid中的Background属性和TextBlock的Foreground属性均为Brush类型。目前为止展示的程序已将这些属性设置为名为SolidColorBrush的Brush派生类。如第1章“标记与代码”中所示，你可以在代码中创建SolidColorBrush并为其赋予Color值；在XAML中，这会在幕后为你完成。

SolidColorBrush仅是四种可用画刷中的一种，如下所示的类层级结构：

- Object
    - DependencyObject
        - Brush
            - SolidColorBrush
            - GradientBrush
                - LinearGradientBrush
            - TileBrush
                - ImageBrush
                - WebViewBrush

只有SolidColorBrush、LinearGradientBrush、ImageBrush和WebViewBrush可实例化。与许多其他图形相关类一样，这些画刷大多数定义在Windows.UI.Xaml.Media命名空间中，尽管WebViewBrush定义在Windows.UI.Xaml.Controls中。

LinearGradientBrush在两种或多种颜色之间创建渐变。例如，假设你想显示一些文本，从左侧的蓝色逐渐过渡到右侧的红色。顺便提一下，我们也可以在Grid的Background属性上设置类似的渐变，但方向相反。

在GradientBrushCode程序中，TextBlock在XAML中被实例化，Grid和TextBlock都有名称：

```
Project: GradientBrushCode | File: BlankPage.xaml (excerpt)
<Grid Name="contentGrid"
    Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Name="txtblk"
        Text="Hello, Windows 8!"
        FontSize="96"
        FontWeight="Bold"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

代码隐藏文件的构造函数创建两个独立的LinearGradientBrush对象，分别用于设置Grid的Background属性和TextBlock的Foreground属性：

```
Project: GradientBrushCode | File: BlankPage.xaml.cs (excerpt)
public BlankPage()
{
    this.InitializeComponent();

    // Create the foreground brush for the TextBlock
    LinearGradientBrush foregroundBrush = new LinearGradientBrush();
    foregroundBrush.StartPoint = new Point(0, 0);
    foregroundBrush.EndPoint = new Point(1, 0);

    GradientStop gradientStop = new GradientStop();
    gradientStop.Offset = 0;
    gradientStop.Color = Colors.Blue;
    foregroundBrush.GradientStops.Add(gradientStop);

    gradientStop = new GradientStop();
    gradientStop.Offset = 1;
    gradientStop.Color = Colors.Red;
    foregroundBrush.GradientStops.Add(gradientStop);

    txtblk.Foreground = foregroundBrush;

    // Create the background brush for the Grid
    LinearGradientBrush backgroundBrush = new LinearGradientBrush
    {
        StartPoint = new Point(0, 0),
        EndPoint = new Point(1, 0)
    };
    backgroundBrush.GradientStops.Add(new GradientStop
    {
        Offset = 1,
        Color = Colors.Blue
    });
    contentGrid.Background = backgroundBrush;
}
```

这两个画刷采用两种不同的属性初始化样式创建，但除此之外它们基本相同。LinearGradientBrush类定义了名为StartPoint和EndPoint的两个属性，类型为Point，这是一个带有X和Y属性的结构，表示二维坐标点。StartPoint和EndPoint属性相对于画刷应用的对象，基于标准绕组坐标系统：X值向右增加，Y值向下增加。相对点(0, 0)是左上角，(1, 1)是右上角，因此画刷渐变沿着这两点之间的想象线延伸，以及所有与该线平行的线。StartPoint和EndPoint的默认值分别为(0, 0)和(1, 1)，这定义了从目标对象左上角到右下角的渐变。

LinearGradientBrush还有一个名为GradientStops的属性，它是GradientStop对象的集合。每个GradientStop指示相对于渐变线的Offset以及该偏移处的Color。通常偏移范围从0到1，但出于特殊目的，它们可以超出画刷涵盖的范围。LinearGradientBrush定义了其他属性，以指示渐变的计算方式以及在最小Offset和最大Offset之外会发生什么。

结果如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_43_0.png)

如果你现在考虑在XAML中定义相同的画刷，标记的局限性立刻变得显而易见。XAML允许你仅通过指定颜色来定义SolidColorBrush，但你究竟如何将Foreground或Background属性设置为定义两个点以及两个或多个偏移和颜色的文本字符串呢？

## 属性元素语法

幸运的是，有办法。如你所见，在XAML中，你通常只需指定画刷的颜色即可表示想要SolidColorBrush：

```
<TextBlock Text="Hello, Windows 8!"
			Foreground="Blue"
			FontSize="96" />
```

SolidColorBrush会在幕后为你创建。

然而，可以使用这种语法的变体，让你更明确地说明画刷的性质。删除该Foreground属性，并将TextBlock元素分为开始标签和结束标签：

```
<TextBlock Text="Hello, Windows 8!"
			FontSize="96">
</TextBlock>
```

在这些标签内，插入由元素名、句点和属性名组成的额外开始和结束标签：

```
<TextBlock Text="Hello, Windows 8!"
			FontSize="96">
		<TextBlock.Foreground>
		</TextBlock.Foreground>
</TextBlock>
```

然后在这些标签内放置你想要设置到该属性的对象：

```
<TextBlock Text="Hello, Windows 8!"
			FontSize="96">
		<TextBlock.Foreground>
			<SolidColorBrush Color="Blue" />
		</TextBlock.Foreground>
</TextBlock>
```

现在明确Foreground被设置为SolidColorBrush的一个实例。

这被称为属性元素语法，是XAML的一个重要特性。起初你可能会觉得（就像我当初一样）这种语法是标准XML的扩展或变体，但绝非如此。句点在XML元素名称中是完全有效的字符。

有了最后这段XAML代码片段，现在可以将XAML语法分为三种类型：

- TextBlock和SolidColorBrush都是“对象元素”的示例，因为它们是导致创建对象的XML元素。

- Text、FontSize和Color设置是“属性特性”的示例。它们是XML

