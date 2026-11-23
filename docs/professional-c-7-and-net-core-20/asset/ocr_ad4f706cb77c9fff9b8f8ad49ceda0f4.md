```
<ScaleTransform ScaleX="1*" ScaleY="-1*" />
<TranslateTransform X="0*" Y="500*" />
</TransformGroup>
</Canvas.RenderTransform>
<Canvas>
```

In the code-behind file, the line chart is drawn using line segments. Line segments were previously discussed using XAML code in this chapter in the section “Geometries Using Segments.” Here you see how they can be used from code. The Base method of the easing function returns a value that is shown in the y axis passing a normalized time value that is shown in the x axis (code file Animation/EasingChartControl.xaml.cs):

```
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

```
private void StartAnimation(EasingFunctionBase easingFunction)
{
    // show the chart
    chartControl.Draw(easingFunction);
    ...
}
```

When you run the application, you can see in Figure 35-25 what it looks like to use CubicEase and EaseOut. When you select BaseIn, the value changes slower in the beginning of the animation and faster in the end, as shown in Figure 35-26. Figure 35-27 shows what it looks like to use CubicEase with EaseInOut. The chart for BounceBase, BackBase, and ElasticBase is shown in Figures 35-28, 35-29, and 35-30.