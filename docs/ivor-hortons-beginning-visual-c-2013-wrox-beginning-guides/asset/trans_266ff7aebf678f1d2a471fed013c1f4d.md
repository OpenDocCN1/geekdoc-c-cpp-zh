

childGrid->RenderTransformOrigin = Point(0.5, 0.5); // Center of object
childGrid->RenderTransform = scaleTransform;
}
}

这会遍历 cardGrid 的所有子元素，这些子元素是外部 Grid 元素。内部 Grid 元素（用于容纳图形）的缩放需要根据游戏是以横向还是纵向显示而有所不同。在横向模式下，你将内部元素的高度和宽度定义为外部和内部 Grid 高度比率的 80%；在纵向模式下，则定义为宽度比率。缩放是通过使用 ScaleTransform 对象实现的。ScaleTransform 类定义在 Windows::UI::Xaml::Media 命名空间中。ScaleX 和 ScaleY 属性值指定要在 x 和 y 方向上应用的缩放因子。你通过将 childGrid 的 RenderTransform 属性值定义为你创建的 ScaleTransform 对象来应用缩放变换。RenderTransform 属性值指定在呈现 childGrid 及其子元素时要应用的变换。变换是相对于由 RenderTransformOrigin 属性值指定的原点应用的，其中 0.0 表示元素的左上角，1,1 表示右下角。

RenderTransform 属性继承自 UIElement，因此你可以为任何以 UIElement 为基础的元素类型定义变换，该变换将在呈现时应用于该元素及其任何子元素。变换还可以对元素执行其他操作。例如，将 ScaleX 设置为 -1 会围绕呈现变换原点翻转元素。如果你再次尝试游戏并旋转到纵向模式，效果不佳。你可以通过将左侧列的 Width 属性值更改为 200 来改进这一点：

```
<Grid.ColumnDefinitions>
<ColumnDefinition Width="200"/>
<ColumnDefinition Width="*"/>
</Grid.ColumnDefinitions>
```

当然，游戏还有巨大的改进潜力。我将以介绍在 Windows 应用商店应用中可以做的一件事作为结尾。

## 过渡效果

过渡效果是提供 UI 元素动画功能的元素。过渡效果元素的 WinRT 类型位于 Windows::UI::Xaml::Media::Animation 命名空间中。我将向你介绍 MemoryTest 中的几种动画。

### 应用程序启动过渡效果

EntranceThemeTransition 元素在首次显示控件时提供动画。当你将其应用于带有子元素（如 cardGrid）的元素时，子元素将依次出现，而不是全部同时出现。这使得游戏窗口的初始展示更加悦目。以下是为 cardGrid 子元素实现 EntranceThemeTransition 的方法：

```
<Grid x:Name="cardGrid" Grid.Row="1" Grid.Column="1" Margin="32">
<Grid.RowDefinitions>
<!-- Elements defining the rows... -->
</Grid.RowDefinitions>

<Grid.ColumnDefinitions>
<!-- Elements defining the columns... -->
</Grid.ColumnDefinitions>

<!-- Animate the display of the cards -->
<Grid.ChildrenTransitions>
<TransitionCollection>
<EntranceThemeTransition/>
</TransitionCollection>
</Grid.ChildrenTransitions>

<!-- Child elements defining the cards... -->
</Grid>
```

Grid.ChildrenTransitions 是 Grid 元素的附加属性，继承自 Panel 类。其属性值类型为 TransitionCollection，表示一个或多个过渡效果的集合。过渡效果是以 Transition 为基类的对象。Transition 类位于 Windows::UI::Xaml::Media::Animation 命名空间中。cardGrid 的 TransitionCollection 中只有一个元素，即 EntranceThemeTransition。此过渡效果实现了元素首次显示时的效果。在 cardGrid 中添加这些元素后，应用程序启动时卡片将依次动画显示。你可以将此应用于任何元素或元素集，以在首次显示应用程序时获得此行为。

### 分镜动画

我希望我将要介绍的第二个过渡效果能为你探索更多可能性打开大门。我将把这个过渡效果应用到显示如何玩游戏的按钮上。这比 cardGrid 过渡效果复杂得多，因为它引入了定义过渡效果所涉及的多个元素。该过渡效果应用于游戏控件网格中 StackPanel 元素内按钮的变换。Content 值为 "How to Play" 的 Button 元素将有一个指定变换的子元素。按钮的 XAML 现在如下：

```
<Button Content="How to Play" FontSize="20" Foreground="Red"
        Background="Gray" BorderBrush="Black" Height="90" Width="150"
        HorizontalAlignment="Center" Tapped="Show_How_Tapped">

<!-- This defines a transform that applies to the button -->
<Button.RenderTransform>
<RotateTransform x:Name="buttonRotate" />
</Button.RenderTransform>
</Button>
```

Button.RenderTransform 是一个附加属性，此处其值类型为 RotateTransform。内容可以是任何以 Transform 为基类的类型，其中包括 ScaleTransform、SkewTransform 或 TranslateTransform。变换元素可以受到作用于变换属性的动画影响。在 RenderTransform 的情况下，你将对 Angle 属性值进行动画处理，该值指定应用变换的元素（在此例中为按钮）旋转的角度。

用于对应用于按钮的 RotateTransform 的 Angle 属性值进行动画处理的机制，将由 Storyboard 元素提供，该元素控制指定为其子元素的一个或多个动画。你将为按钮的 StackPanel 父元素定义 Storyboard 元素作为资源。它将是 StackPanel.Resources 元素的子元素，而 StackPanel.Resources 是 StackPanel 元素的一个附加属性。

> NOTE 作为 StackPanel 元素附加属性值的 Resource 元素是局部的，但你也可以在应用程序全局级别定义资源。

Storyboard 元素具有各自定义一个动画的子元素。Storyboard 元素可以通过其 Duration 和 BeginTime 属性值控制其子元素动画的开始时间和持续时间，子元素也可以独立指定这些属性。你将保持非常简单，只应用一个动画。这将是一个 DoubleAnimation 元素，它可以对任何 double 类型的属性值进行动画处理。此动画在两个限制之间线性变化其应用的值。你通过 DoubleAnimation 元素的 From 和 To 属性值指定范围。你通过其 Duration 属性值指定变化发生的时间，其形式为 "hh:mm:ss[.fractional second]"，其中 hh 为 0 到 23 小时，mm 为 0 到 59 分钟，ss 为 0 到 59 秒，并且可以选择性地指定秒的小数部分。BeginTime 值的指定方式相同。BeginTime 属性值是动画开始前的延迟时间。

以下是包含按钮的网格元素的完整 XAML 集，包括动画：

```
<!-- Game controls -->
<Grid Grid.Row="1" Grid.RowSpan="2" Background="Bisque" Margin="0,10,0,0">
<Grid.RowDefinitions>
<RowDefinition Height="1*" />
<RowDefinition Height="1*" />
</Grid.RowDefinitions>
<Button Grid.Row="0" Content="Start" FontSize="32" Foreground="Red" Background="Gray" BorderBrush="Black" Height="90" Width="150" HorizontalAlignment="Center" VerticalAlignment="Center" Tapped="Start_Tapped" />
<StackPanel x:Name="ButtonPanel" Grid.Row="1">
<!-- This Child element contains resources that can be used in the panel -->
<StackPanel.Resources>
<!-- This defines one or more animations as a resource.
The value for x:Name is the name you use in C++ to start
the animation.
-->
<Storyboard x:Name="playButtonTurn">
<!-- This defines an animation that will start 5 seconds after
the animation is initiated. The animation and its reverse
will each last 3 seconds.

