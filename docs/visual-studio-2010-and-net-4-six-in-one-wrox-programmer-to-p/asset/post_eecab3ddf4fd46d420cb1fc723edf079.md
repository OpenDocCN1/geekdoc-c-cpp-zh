
## Storyboards and Animations

The best tool for creating complex animations is Blend. However, to understand how animations work, it is enough to start with a simple example in XAML, as shown in Listing 8-16.

```
LISTING 8-16: BouncingCircle.xaml

<UserControl
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    xmlns:i="clr-namespace:System.Windows.Interactivity; assembly=System.Windows.Interactivity"
    xmlns:clr="clr-namespace:Microsoft.Expression.Interactivity.Media; assembly=Microsoft.Expression.Interactivity"
    x:Class="AnimationDemo.BouncingCircle"
    d:DesignHeight="300" d:DesignWidth="400">
    <UserControl.Resources>
        <Storyboard x:Name="Storyboard1">
            <DoubleAnimationUsingKeyFrames Storyboard.TargetProperty="(Canvas.Left)" Storyboard.TargetName="ellipse" To="320" />
            <DoubleAnimationUsingKeyFrames Storyboard.TargetProperty="(Canvas.Top)" Storyboard.TargetName="ellipse" To="230" />
        </Storyboard>
    </UserControl.Resources>
    <Grid x:Name="LayoutRoot">
        <Canvas>
            <!-- This Action launches the storyboard when the left mouse button is pressed in the Canvas -->
            <i:Interaction.Triggers>
                <i:EventTrigger EventName="MouseLeftButtonDown">
                    <clr:ControlStoryboardAction Storyboard="{StaticResource Storyboard1}" />
                </i:EventTrigger>
            </i:Interaction.Triggers>
            <Ellipse x:Name="ellipse" Fill="Black" Height="50" Canvas.Left="20" Canvas.Top="20" Width="50" />
        </Canvas>
    </Grid>
</UserControl>
```

This code generates the animation as illustrated in Figure 8-25. To start the animation, you need to click on the ellipse. The click is handled by a ControlStoryboardAction. The Action requires the Microsoft.Expression.Interactions assembly, which you can add via the Add Reference dialog, on the .NET tab. The assembly is part of the Blend SDK. If you do not have Blend or the Blend SDK installed, you can still launch the Storyboard from code-behind by adding Storyboard1.Begin(); to the end of the constructor. You'll learn more about triggers, actions and behaviors later in this chapter.

![](img/82380937858cf194794c233587bd3c1e_384_0.png)

The root animation entity is called a Storyboard. The Storyboard has one or more child Animations that, in turn, animate a single property on a single element. In the previous sample, Storyboard has two animations that control the Canvas.Left and Canvas.Top properties of the Ellipse. A single Storyboard can have child animations that affect properties of different elements.

Child animations share the same clock. This means that starting the animations happens simultaneously. A Storyboard can also be repeated, reversed, seeked, paused, or the common clock's speed can be changed (via the SpeedRatio property), thus making the entire Storyboard run slower or faster.

Animations can change properties of any type. However, they only work with dependency properties. There are different animations for different property types:

- DoubleAnimation for animating double properties (such as position and opacity).
- ColorAnimation for animating colors (Brushes).
- PointAnimation for Points.
- ObjectAnimation for changing properties of other types. ObjectAnimation does not support interpolation, though, because you cannot only set 30 percent of the Visibility property to Collapsed.

Another important aspect of Silverlight and WPF animations is that the From property can be omitted. In this case, the value will navigate from its current value to the specified To value. This feature helps a lot in situations when an animation must start before another one is finished — as in the case of a panel sliding out when hovered over, and sliding in when the mouse leaves it. Without relative animations, extra code would have to be written to stop the panel from jumping when the mouse is moved off it before it fully opens.

To make animations even more natural, Silverlight has keyframe and easing functionality. Keyframes help in cases when a simple value-to-value animation is not enough, and several, precisely controlled in-between points are needed. Keyframes can also be used for discrete jumps between values, without interpolation.

Easings can make an animation slow down, bounce, or even behave spring-like. For example, by adding BounceBase easing function to the previous Canvas.Top animation, you can achieve the bouncing ball effect, as shown in Figure 8-26. Here is the part of the XAML that has changed:

```
<DoubleAnimation Storyboard.TargetProperty="(Canvas.Top)"
Storyboard.TargetName="ellipse" To="230" >
<DoubleAnimation.EasingFunction>
<BounceEase EasingMode="EaseOut" Bounces="4" />
</DoubleAnimation.EasingFunction>
</DoubleAnimation>
```

Easings can be applied to the beginning of the animation (BaseIn), end (BaseOut) of the animation, or to both (BaseInOut). There are a lot of built-in easings available for Silverlight. Figure 8-27 shows how they appear in Blend. Just like the built-in layout containers, these cover most of what a "normal" application needs. However, if these don't satisfy the needs of the designer, new easings can easily be created by inheriting from the EasingFunctionBase class.

![](img/82380937858cf194794c233587bd3c1e_385_0.png)

**FIGURE 8-26:** BounceEase applied to the animation

## Transformations

Transformations allow moving, rotating, scaling (changing the size), and skewing any UI element. Silverlight 3 also introduced a PlaneProjection transform that can rotate two-dimensional elements in three-dimension.

The animation sample shown earlier is created for easy understanding, but is not ideal in terms of performance. The reason for this is that the bouncing circle sample animates the Canvas.Left and Canvas.Top properties. This, in turn, triggers a recalculation of the layout for the Canvas and the Ellipse.

Even though it is probably not noticeable in the sample, layout recalculation is an expensive operation — the affected part of the visual tree must be traversed with the MeasureOverride and ArrangeOverride methods. It is easy to imagine that in the case of a complicated scene, this will take considerable amount of time, making the animation jerky.

Here is the revised Storyboard of the bouncing circle sample, using TranslateTransform to move the Ellipse:

```
<UserControl.Resources>
<Storyboard x:Name="Storyboard1">
<DoubleAnimation Storyboard.TargetProperty="Y"
Storyboard.TargetName="ellipseTranslateTransform" To="320" />
<DoubleAnimation Storyboard.TargetProperty="Y"
Storyboard.TargetName="ellipseTranslateTransform" To="230" >
<DoubleAnimation.EasingFunction>
<BounceEase EasingMode="EaseOut" />
</DoubleAnimation.EasingFunction>
</DoubleAnimation>
</Storyboard>
</UserControl.Resources>
```

![](img/82380937858cf194794c233587bd3c1e_385_1.png)

**FIGURE 8-27:** Built-in animation easings in Blend

The animations refer to the element ellipseTranslate, which is defined within the Ellipse tag:

```
<Ellipse x:Name="ellipse" Fill="Black" Height="50"
Canvas.Left="20" Canvas.Top="20" Width="50" >
<Ellipse.RenderTransform>
<TranslateTransform x:Name="ellipseTranslate" />
</Ellipse.RenderTransform>
</Ellipse>
```

Changing the size, position, rotation, or other transform properties via Silverlight's render transformations does not trigger a layout recalculation. This results in much less work for the CPU to do; therefore, more complex animations can be performed before the performance starts to degrade. WPF has the notion of layout transformations that do affect the layout — this can be very useful in certain cases. For Silverlight, the Silverlight Toolkit has a LayoutTransformer that does pretty much the same thing.

![](img/82380937858cf194794c233587bd3c1e_386_0.png)

FIGURE 8-28: Render transformations in Silverlight

Figure 8-28 shows the available transformations in Silverlight, except TranslateTransform, which simply relocates the element.

## Media

Media in Silverlight includes playing back audio and video files, access to the microphone and the webcam on the computer, DRM, and Deep Zoom. This section describes the basics of Silverlight media.

## Audio and Video Playback

Just playing an audio or video file is very simple when using the MediaElement control. When compiled and run, this code plays back a Designer-versus-Developer video from Channel9:

```
<UserControl x:Class="MediaDemos.MainPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
mc:Ignorable="d"
d:DesignHeight="300" d:DesignWidth="400">
<Grid x:Name="LayoutRoot" Background="White">
<MediaElement Source="http://mschnlnine.vo.llnwd.net/d1/ch9/0/8/7/7/7/4/
SL3ExpressionLaunch_ch9.wmv"
Stretch="Uniform" />
</Grid>
</UserControl>
```
