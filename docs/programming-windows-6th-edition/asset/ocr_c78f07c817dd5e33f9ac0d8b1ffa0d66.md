calculation, the center would be in the upper-left corner of the page and ¼ of the figure would not be visible. If you keep HorizontalAlignment and VerticalAlignment set to Center but remove the adjustment for the spiral's center, you'll see the figure positioned so that the lower-right quadrant is centered.

The spiral almost fills the screen, but that's only because the screen I'm using for these images has a height of 768 pixels. What if we wanted to ensure that the spiral filled the screen regardless of the screen's size?

One solution is to base the numbers going into the calculation of the spiral coordinates directly on the pixel size of the screen. You'll see how to do that in Chapter 3, "Basic Event Handling."

Another solution requires noticing that the Shape class defines a property named Stretch that you use in exactly the same way you use the Stretch property of Image. By default, the Stretch property for Polyline is the enumeration member Stretch.None, which means no stretching, but you can set it to Uniform so that the figure fills the container while maintaining its aspect ratio.

The StretchedSpiral project demonstrates this. The XAML file sets a larger stroke width as well:

```
Project: StretchedSpiral\ File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Polyline Name="polyLine"
              Stroke="{StaticResource ApplicationTextBrush}"
              StrokeThickness="6"
              Stretch="Uniform" />
</Grid>
```

The code-behind file calculates the coordinates of the spiral using arbitrary coordinates, which in this case I've chosen on a radius of 1000:

```
Project: StretchedSpiral\ File: BlankPage.xaml.cs (excerpt)
public BlankPage()
{
    this.InitializeComponent();

    for (int angle = 0; angle < 3600; angle++)
    {
        double radians = Math.PI * angle / 180;
        double radius = angle / 3.6;
        double x = 1000 + radius * Math.Sin(radians);
        double y = 1000 - radius * Math.Cos(radians);
        polyLine.Points.Add(new Point(x, y));
    }
}
```

You might also notice that I changed a plus to a minus in the y calculation so that the spiral ends at the top rather than the bottom. The switch to the light theme demonstrates the convenience of using ApplicationTextBrush for the Stroke color: