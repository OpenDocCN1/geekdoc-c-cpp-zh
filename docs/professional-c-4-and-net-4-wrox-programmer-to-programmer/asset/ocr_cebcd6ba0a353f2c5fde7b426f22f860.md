```
<Ellipse.Fill>
   <LinearGradientBrush StartPoint="-0.5,0" EndPoint="-0.5, 1">
      <GradientStop Offset="0.1" Color="DarkGreen" />
      <GradientStop Offset="0.7" Color="Transparent" />
   </LinearGradientBrush>
</Ellipse.Fill>
<Ellipse>
<Ellipse Canvas.Left="30" Canvas.Top="35" Width="25" Height="20" Stroke="Blue"
   StrokeThickness="3" Fill="White" />
<ellipse Canvas.Left="40" Canvas.Top="43" Width="6" Height="5" Fill="Black" />
<Ellipse Canvas.Left="65" Canvas.Top="35" Width="25" Height="20" Stroke="Blue"
   StrokeThickness="3" Fill="White" />
<ellipse Canvas.Left="75" Canvas.Top="43" Width="6" Height="5" Fill="Black" />
<Ellipse Name="mouth" Stroke="Blue" StrokeThickness="4"
   Data="M 40,74 Q 57,95 80,74 * />
</Canvas>
</Window>
```

Figure 35-2 shows the result from the XAML code.

All these WPF elements can be accessed programmatically, even if they are buttons or shapes such as lines or rectangles. Setting the Name or x:Name property with the Path element to mouth allows you to access this element programmatically with the variable name mouth:

![](bbox=[0.82, 0.38, 0.95, 0.45])

FIGURE 35-2

```
<Path Name="mouth" Stroke="Blue" StrokeThickness="4"
   Data="M 40,74 Q 57,95 80,74 * />
```

In the code-behind data property of the Path element, mouth is set to a new geometry. For setting the path, the Path class supports GeometryMarkup with path markup syntax. The letter x defines the starting point for the path; the letter Q specifies a control point and an endpoint for a quadratic Bezier curve. Running the application, you see the window shown in Figure 35-3.

![](bbox=[0.82, 0.49, 0.95, 0.55])

FIGURE 35-3

```
public MainWindow()
{
   InitializeComponent();
   mouth.Data = Geometry.Parse("M 40,92 Q 57,75 80,92");
}
```

code snippet ShapesDemo/MainWindow.xaml.cs

Following are the shapes available in the namespace System.Windows.Shapes.

| SHAPE CLASS | DESCRIPTION |
|---|---|
| Line | You can draw a line from the coordinates X1.Y1 to X2.Y2. |
| Rectangle | With the Rectangle class, you can draw a rectangle by specifying Width and Height. |
| Ellipse | With the Ellipse class, you can draw an ellipse. |
| Path | You can use the Path class to draw a series of lines and curves. The Data property is a Geometry type. You can do the drawing by using classes that derive from the base class Geometry, or you can use the path markup syntax to define geometry. |
| Polygon | You can draw a closed shape formed by connected lines with the Polygon class. The polygon is defined by a series of Point objects assigned to the Points property. |
| Polyline | Similar to the Polygon class, you can draw connected lines with the PolyLine. The difference is that the polyline does not need to be a closed shape. |