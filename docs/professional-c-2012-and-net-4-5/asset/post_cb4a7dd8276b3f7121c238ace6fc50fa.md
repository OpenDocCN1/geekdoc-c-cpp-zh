
</EventTrigger>
</DockPanel.Triggers>
<DockPanel x:Name="LayoutRoot">
<Button x:Name="btnBeginMoveEyes" Content="Start Move Eyes" Margin="5" />
<Button x:Name="btnStopMoveEyes" Content="Stop Move Eyes" Margin="5" />
<Button x:Name="btnResize" Content="Resize" Margin="5" />
</StackPanel>
</DockPanel>
<Canvas.LayoutTransform>
<ScaleTransform ScaleX="1" ScaleY="1" />
</Canvas.LayoutTransform>
<Canvas.LayoutTransform>
<Ellipse Canvas.Left="10" Canvas.Top="10" Width="100" Height="100" Fill="Yellow" StrokeThickness="4" />
<Ellipse Canvas.Left="30" Canvas.Top="12" Width="60" Height="30" Fill="Yellow" />
<Ellipse.Fill>
<LinearGradientBrush StartPoint="0.5,0" EndPoint="0.5,1">
<GradientStop Offset="0.1" Color="DarkGreen" />
<GradientStop Offset="0.7" Color="Transparent" />
</LinearGradientBrush>
</Ellipse.Fill>
</Ellipse>
<Ellipse Canvas.Left="30" Canvas.Top="35" Width="25" Height="20" Stroke="Blue" StrokeThickness="3" Fill="White" />
<Ellipse x:Name="eyeLeft" Canvas.Left="40" Canvas.Top="43" Width="6" Height="5" Fill="Black" />
<Ellipse x:Name="eyeRight" Canvas.Left="75" Canvas.Top="43" Width="6" Height="5" Fill="Black" />
<Ellipse Canvas.Left="50" Canvas.Top="55" Width="15" Height="20" Fill="White" StrokeThickness="4" Data="M 40,74 Q 57.95 80,74 /" />
<Path Name="mouth" Stroke="Blue" StrokeThickness="4" />
</Canvas>
</DockPanel>
</Window>

Figure 35-33 shows the output after running the application.

Rather than start and stop the animation directly from event triggers in XAML, you can easily control the animation from code-behind. You just need to assign a name to the Storyboard and invoke the Begin, Stop, Pause, and Resume methods.

## Keyframe Animations

With acceleration and deceleration ratio as well as the ease functions, you've seen how animations can be built in a nonlinear fashion. If you need to specify several values for an animation, you can use keyframe animations. Like normal animations, keyframe animations are various animation types that exist to animate properties of different types.

DoubleAnimationUsingKeyFrames is the keyframe animation for double types. Other keyframe animation types are Int32AnimationUsingKeyFrames, PointAnimationUsingKeyFrames, ColorAnimationUsingKeyFrames, SizeAnimationUsingKeyFrames, and ObjectAnimationUsingKeyFrames.

![](img/9fdff676649c44eb6299d9627f96c2c3_1153_0.png)

FIGURE 35-33

The following example XAML code (code file AnimationDemo/KeyFrameWindow.xaml) animates the position of an ellipse by animating the x and y values of a TranslateTransform element. The animation starts when the ellipse is loaded by defining an EventTrigger to the RoutedEvent Ellipse.Loaded. The event trigger starts a Storyboard with the BeginStoryboard element. The storyboard contains two keyframe animations of type DoubleAnimationUsingKeyFrame. A keyframe animation consists of frame elements. The first keyframe animation uses a LinearKeyFrame, a DiscreteDoubleKeyFrame, and a SplineDoubleKeyFrame; the second animation is an EasingDoubleKeyFrame. The LinearDoubleKeyFrame makes a linear change of the value. The KeyTime property defines when in the animation the value of the Value property should be reached.

Here, the LinearDoubleKeyFrame has three seconds to move the property x to the value 30. DiscreteDoubleKeyFrame makes an immediate change to the new value after four seconds. SplineDoubleKeyFrame uses a Bézier curve whereby two control points are specified by the KeySpline property. EasingDoubleKeyFrame is a frame class that supports setting an easing function such as BounceBase to control the animation value.

```
<Canvas>
<Ellipse Fill="Red" Canvas.Left="20" Canvas.Top="20" Width="25" Height="25">
<Ellipse.RenderTransform>
<TranslateTransform X="50" Y="50" x:Name="ellipseMove" />
</Ellipse.RenderTransform>
<Ellipse.Triggers>
<EventTrigger RoutedEvent="Ellipse.Loaded">
<BeginStoryboard>
<Storyboard>
<DoubleAnimationUsingKeyFrames Storyboard.TargetProperty="X"
Storyboard.TargetName="ellipseMove">
<LinearDoubleKeyFrame KeyTime="0:0:2" Value="30" />
<DiscreteDoubleKeyFrame KeyTime="0:0:4" Value="80" />
<SplineDoubleKeyFrame KeySpline="0.1,0.9 0.9,0.0" KeyTime="0:0:10" Value="300" />
<LinearDoubleKeyFrame KeyTime="0:0:20" Value="150" />
</DoubleAnimationUsingKeyFrames>
<DoubleAnimationUsingKeyFrames Storyboard.TargetProperty="Y"
Storyboard.TargetName="ellipseMove">
<SplineDoubleKeyFrame KeySpline="0.5,0.0 0.9,0.0" KeyTime="0:0:2" Value="50" />
<EasingDoubleKeyFrame KeyTime="0:0:20" Value="300">
<EasingDoubleKeyFrame.EasingFunction>
<BounceEase />
</EasingDoubleKeyFrame.EasingFunction>
</EasingDoubleKeyFrame>
</DoubleAnimationUsingKeyFrames>
</Storyboard>
</BeginStoryboard>
</EventTrigger>
</Ellipse.Triggers>
</Ellipse>
</Canvas>
```

## VISUAL STATE MANAGER

Beginning with .NET 4, Visual State Manager offers an alternative way to control animations. Controls can have specific states. The state defines a look that is applied to controls when the state is reached. A state transition defines what happens when one state changes to another one.

With a data grid you can use Read, Selected, and Edit states to define different looks for a row, depending on user selection. MouseOver and IsPressed are states that replace the triggers, which have been discussed earlier.

The following example (code file VisualStateDemo/Style.xaml) creates a custom template for the Button type whereby visual states are used instead of the triggers used earlier. The XAML code in this snippet defines a template for the Button type that consists of Ellipse elements with gradient brushes. As the code stands here, nothing happens when the user moves the mouse over a button or clicks it. This is going to be changed using visual states.

```
<Style TargetType="Button">
<Setter Property="Width" Value="100" />
<Setter Property="Height" Value="100" />
<Setter Property="Foreground" Value="White" />
<Setter Property="Template">
<ControlTemplate TargetType="{x:Type Button}">
<Grid>
<Ellipse Name="gelBackground" StrokeThickness="0.5" >
<Ellipse.Fill>
<LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
<GradientStop Offset="0" Color="Black" />
<GradientStop Offset="1" Color="Black" />
</LinearGradientBrush>
</Ellipse.Fill>
</Ellipse>
<Ellipse Stroke="Transparent">
<Ellipse.Stroke>
<LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
<GradientStop Offset="0" Color="#FF7e7e" />
<GradientStop Offset="1" Color="Black" />
</LinearGradientBrush>
</Ellipse.Stroke>
</Ellipse>
<Ellipse Margin="15,15,50,50">
<Ellipse.Fill>
<LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
<GradientStop Offset="0" Color="#ffffff" />
<GradientStop Offset="1" Color="Transparent" />
</LinearGradientBrush>
</Ellipse.Fill>
</Ellipse>
<ContentPresenter Name="gelButtonContent" VerticalAlignment="Center"
HorizontalAlignment="Center"
Content="{TemplateBinding Content}" />
</Grid>
</ControlTemplate>
</Setter>
</Style>
```

## Visual States

The Button type defines several state groups and states. The state group CommonStates defines the states Normal, MouseOver, and Pressed. The state group FocusedStates defines Focused and Unfocused. As shown in the following example (code file VisualStateDemo/Style.xaml), the implementation of the Button class changes the states using the VisualStateManager—you just have to define a look for these states.

For defining a different appearance for the controls using visual states, the attached property VisualStateManager.VisualStateGroups is defined within the template. The first group defined is CommonStates. Within this group, looks for the MouseOver and Pressed states are defined. Within the MouseOver state, a key frame color animation changes the fill color of the ellipse to a gradient color from lime to dark green. The Pressed state has a similar implementation: the fill color changes to a new range from #ffcc34 to #cc9900.

```
<ContentPresenter Name="GelButtonContent" VerticalAlignment="Center"
HorizontalAlignment="Center" Grid.Row="1">
<VisualStateManager.VisualStateGroups>
<VisualStateGroup Name="CommonStates">
<VisualState Name="Normal" />
<VisualState Name="MouseOver">
<Storyboard>
<ColorAnimationUsingKeyFrames
Storyboard.TargetProperty="(Shape.Fill).(GradientBrush.GradientStops)[0].(GradientStop.Color)"
<ColorAnimationUsingKeyFrames>
<Storyboard.TargetName="GelBackground" />
<EasingColorKeyFrame KeyTime="0" Value="Lime" />
</ColorAnimationUsingKeyFrames>
<ColorAnimationUsingKeyFrames
Storyboard.TargetProperty="(Shape.Fill).(GradientBrush.GradientStops)[1].(GradientStop.Color)"
<EasingColorKeyFrame KeyTime="0" Value="DarkGreen" />
</ColorAnimationUsingKeyFrames>
</Storyboard>
</VisualState>
<VisualState Name="Pressed">
<Storyboard>
<ColorAnimationUsingKeyFrames
Storyboard.TargetProperty="(Shape.Fill).(GradientBrush.GradientStops)[0].(GradientStop.Color)"
<ColorAnimationUsingKeyFrames>
<Storyboard.TargetName="GelBackground" />
<EasingColorKeyFrame KeyTime="0" Value="#ffcc34" />
</ColorAnimationUsingKeyFrames>
<ColorAnimationUsingKeyFrames
Storyboard.TargetProperty="(Shape.Fill).(GradientBrush.GradientStops)[1].(GradientStop.Color)"
<EasingColorKeyFrame KeyTime="0" Value="#cc9900" />
</ColorAnimationUsingKeyFrames>
</Storyboard>
</VisualState>
</VisualStateGroup>
<VisualStateGroup Name="FocusedStates">
<VisualState Name="Focused" />
<VisualState Name="Unfocused" />
</VisualStateGroup>
</VisualStateManager.VisualStateGroups>
```

The state change is already evident. Moving the mouse over a Button or clicking the Button changes its user interface. Next, an animation between state transitions is added.

## Transitions

With state transitions you can define what should happen when a change into a state occurs. Transitions are added by using VisualStateGroup.Transitions. In the following example (code file VisualStateDemo/Style.xaml), the first transition is a global transition specifying that the state change should take 0.2 seconds, and a quadraticEase function should be used for the animation. The second defined transition is specified if the state changes into the MouseOver state. With the implementation of this state transition, the
