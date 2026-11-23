
```xml
<Border BorderThickness="1" BorderBrush="Black" Margin="3">
<StackPanel Orientation="Vertical">
<RadioButton x:Name="easingModeIn" GroupName="EasingMode" Content="In" />
<RadioButton x:Name="easingModeOut" GroupName="EasingMode"
Content="Out" IsChecked="True" />
<RadioButton x:Name="easingModeInOut" GroupName="EasingMode"
Content="InOut" />
</StackPanel>
</Border>
```

The list of easing functions that are shown in the ComboBox and activated with the animation is returned from the EasingFunctionModels property of the EasingFunctionManager. This manager converts the easing function to an EasingFunctionModel for display (code file Animation/EasingFunctionsManager.cs):

```csharp
public class EasingFunctionManager
{
private static IEnumerable<EasingFunctionBase> s_easingFunctions =
new List<EasingFunctionBase>()
{
new BackEase(),
new SineEase(),
new BounceEase(),
new CircleEase(),
new CubicEase(),
new ElasticEase(),
new ExponentialEase(),
new PowerEase(),
new QuadraticEase(),
new QuinticEase()
};
public IEnumerable<EasingFunctionModel> EasingFunctionModels =>
s_easingFunctions.Select(f => new EasingFunctionModel(f));
}
```

The class EasingFunctionModel defines a ToString method that returns the name of the class that defines the easing function. This name is shown in the combo box (code file Animation/EasingFunctionModel.cs):

```csharp
public class EasingFunctionModel
{
public EasingFunctionModel(EasingFunctionBase easingFunction) =>
EasingFunction = easingFunction;
public EasingFunctionBase EasingFunction { get; }
public override string ToString() => EasingFunction.GetType().Name;
}
```

The ComboBox is filled in the constructor of the code-behind file (code file Animation/EasingFunctions.xaml.cs):

```csharp
private EasingFunctionManager _easingFunctions = new EasingFunctionManager();
private const int AnimationTimeSeconds = 6;
private EasingFunctions()
{
this.InitializeComponent();
foreach (var easingFunctionModel in _easingFunctions.EasingFunctionModels)
{
    comboEasingFunctions.Items.Add(easingFunctionModel);
}
}
```

From the user interface you can not only select the type of easing function that should be used for the animation, but you also can select the easing mode. The base class of all easing functions (EasingFunctionBase) defines the EasingMode property that can be a value of the EasingMode enumeration.

Clicking the button to start the animation invokes the OnStartAnimation method. This in turn invokes the StartAnimation method. With this method a Storyboard containing a DoubleAnimation is created programmatically. You've seen similar code earlier using XAML. The animation animates the X property of the translated element (code file animation/EasingFunctionsPage.xaml.cs):

```csharp
private void OnStartAnimation(object sender, RoutedEventArgs e)
{
    var easingFunctionModel =
        comboEasingFunctions.SelectedItem as EasingFunctionModel;
    if (easingFunctionModel != null)
    {
        EasingFunctionBase easingFunction = easingFunctionModel.EasingFunction;
        easingFunction.EasingMode = GetEasingMode();
        StartAnimation(easingFunction);
    }
}

private void StartAnimation(EasingFunctionBase easingFunction)
{
    var storyboard = new Storyboard();
    var ellipseMove = new DoubleAnimation();
    ellipseMove.EasingFunction = easingFunction;
    ellipseMove.Duration = new
        Duration(TimeSpan.FromSeconds(AnimationTimeSeconds));
    ellipseMove.From = 0;
    ellipseMove.To = 460;
    Storyboard.SetTarget(ellipseMove, translate);
    Storyboard.SetTargetProperty(ellipseMove, "X");
    // start the animation in 0.5 seconds
    ellipseMove.BeginTime = TimeSpan.FromSeconds(0.5);
    // keep the position of the animation
    ellipseMove.FillBehavior = FillBehavior.HoldEnd;
    storyboard.Children.Add(ellipseMove);
    storyboard.Begin();
}
```

Now you can run the application and see the ellipse move from the left to the right rectangle in different ways—with different easing functions. With some of the easing functions, such as BackEase, BounceEase, or ElasticEase, the difference is obvious. The difference is not as noticeable with some of the other easing functions. To better understand how the easing values behave, a line chart is created that shows a line with the value that is returned by the easing function based on time.

To display the line chart, you create a user control that defines a Canvas element. By default, the x direction goes from left to right and the y direction from top to bottom. To change the y direction to go from bottom to top, you define a transformation (code file animation/EasingChartControl.xaml):

```xml
<Canvas x:Name="canvas" Width="500" Height="500" Background="Yellow">
    <Canvas.RenderTransform>
    <TransformGroup>
    <ScaleTransform ScaleX="1" ScaleY="-1" />
    <TranslateTransform X="0" Y="500" />
    </TransformGroup>
    </Canvas.RenderTransform>
</Canvas>
```

In the code-behind file, the line chart is drawn using line segments. Line segments were previously discussed using XAML code in this chapter in the section “Geometries Using Segments.” Here you see how they can be used from code. The Ease method of the easing function returns a value that is shown in the y axis passing a normalized time value that is shown in the x axis (code file Animation/EasingChartControl.xaml.cs):

```csharp
private const double SamplingInterval = 0.01;

public void Draw(EasingFunctionBase easingFunction)
{
    canvas1.Children.Clear();

    var pathSegments = new PathSegmentCollection();
    for (double i = 0; i < 1; i += _samplingInterval)
    {
        double x = i * canvas1.Width;
        double y = easingFunction.Ease(i) * canvas1.Height;
        var segment = new LineSegment();
        segment.Point = new Point(x, y);
        pathSegments.Add(segment);
    }

    var p = new Path();
    p.Stroke = new SolidColorBrush(Colors.Black);
    p.StrokeThickness = 1;
    p.StrokeEndLineCap = PenLineCap.Round;
    Figures.Add(new PathFigure() { Segments = pathSegments });
    p.Data = new PathGeometry() { Figures = figures };
    canvas1.Children.Add(p);
}
```

The Draw method of the EasingChartControl is invoked on the start of the animation (code file Animation/EasingFunctions.xaml.cs):

```csharp
private void StartAnimation(EasingFunctionBase easingFunction)
{
    // show the chart
    chartControl.Draw(easingFunction);
    ...
}
```

When you run the application, you can see in Figure 35-25 what it looks like to use CubicEase and EaseOut. When you select EaseIn, the value changes slower in the beginning of the animation and faster in the end, as shown in Figure 35-26. Figure 35-27 shows what it looks like to use CubicEase with EaseInOut. The chart for BounceEase, BackEase, and ElasticEase is shown in Figures 35-28, 35-29, and 35-30.

![](img/f39ef1cbdb002552be11a83e02969baf_1299_0.png)

FIGURE 35-25

![](img/f39ef1cbdb002552be11a83e02969baf_1299_1.png)

FIGURE 35-26

![](img/f39ef1cbdb002552be11a83e02969baf_1300_0.png)

FIGURE 35-27

![](img/f39ef1cbdb002552be11a83e02969baf_1300_1.png)

FIGURE 35-28

![](img/f39ef1cbdb002552be11a83e02969baf_1301_0.png)

FIGURE 35-29

![](img/f39ef1cbdb002552be11a83e02969baf_1301_1.png)

FIGURE 35-30

## Keyframe Animations

With ease functions, you've seen how animations can be built in a nonlinear fashion. If you need to specify several values for an animation, you can use keyframe animations. Like normal animations, keyframe animations are various animation types that exist to animate properties of different types.

DoubleAnimationUsingKeyFrames is the keyframe animation for double types. Other keyframe animation types are Int32AnimationUsingKeyFrames, PointAnimationUsingKeyFrames, ColorAnimationUsingKeyFrames, SizeAnimationUsingKeyFrames, and ObjectAnimationUsingKeyFrames.

The following example XAML code animates the position of an ellipse by animating the X and Y values of a TranslateTransform element. The animation starts when the ellipse is loaded by defining an EventTrigger to RoutedEvent Ellipse.Loaded. The event trigger starts a Storyboard with a BeginStoryboard element. The storyboard contains two keyframe animations of type DoubleAnimationUsingKeyFrame. A keyframe animation consists of frame elements. The first keyframe animation uses a LinearKeyFrame, a DiscreteDoubleKeyFrame, and a SplineDoubleKeyFrame; the second animation is a EasingDoubleKeyFrame. The LinearDoubleKeyFrame makes a linear change of the value. The keyTime property defines when in the animation the value of the Value property should be reached.

Here, the LinearDoubleKeyFrame has three seconds to move the property X to the value 30. DiscreteDoubleKeyFrame makes an immediate change to the new value after four seconds. SplineDoubleKeyFrame uses a Bézier curve whereby two control points are specified by the KeySpline property. EasingDoubleKeyFrame is a frame class that supports setting an easing function such as BounceEase to control the animation value (code file KeyframeAnimationPage.xaml):

```xml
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
                        <SplineDoubleKeyFrame KeySpline="0.5,0.0 0.9,0.0"
                            KeyTime="0:0:7" Value="150" />
                    </DoubleAnimationUsingKeyFrames>
                    <DoubleAnimationUsingKeyFrames
                        Storyboard.TargetProperty="Y"
                        Storyboard.TargetName="ellipseMove">
                        <DoubleAnimationUsingKeyFrames.KeyFrames>
                            <LinearDoubleKeyFrame KeyTime="0:0:2" Value="30" />
                            <DiscreteDoubleKeyFrame KeyTime="0:0:4" Value="80" />
                            <SplineDoubleKeyFrame KeySpline="0.5,0.0 0.9,0.0"
                                KeyTime="0:0:7" Value="150" />
                        </DoubleAnimationUsingKeyFrames.KeyFrames>
                    </DoubleAnimationUsingKeyFrames>
                </Storyboard>
            </BeginStoryboard>
        </EventTrigger>
    </Ellipse.Triggers>
</Ellipse>
```
