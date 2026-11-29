
You can customize the stock chart so that you can enable or disable open and closing price values. The data point with X value of 6 is displayed with a disabled close value.

The polar chart type is a circular graph on which data points are displayed using the angle, and the distance from the center point — according to the polar coordinate system. The X axis is located on the boundaries of the circle, and the Y axis connects the center of the circle with the X axis. Figure 14-36 shows an example of this chart type.

The radar chart is used to display multivariate data in the form of a two-dimensional chart of three or more quantitative variables represented on axes starting from the same point. The relative position and angle of the axes is typically uninformative. It is also known as web chart, spider chart, and star chart. Unlike most other chart types, the radar chart type uses the circumference of the chart as the X axis. Figure 14-37 shows you an example of this chart type.

![](img/82380937858cf194794c233587bd3c1e_657_0.png)

![](img/82380937858cf194794c233587bd3c1e_657_1.png)

## More About Custom Properties

Most chart types have a few custom properties you can use to customize chart rendering. When you set the ChartType property of a Series instance, you’ll find a CustomProperties category that holds special properties interpreted in the context of the selected chart type. In Figure 14-38 you can see the custom properties of a column chart (on the left) and a stock chart (on the right) side by side.

If a custom property is applicable to both the chart’s Series and DataPoint objects, any custom property that is set for a series is applied to all data points contained within that series. Data points belonging to the series inherit these custom properties, but you can change them on a data-point basis. Custom properties that apply to DataPoint objects have a higher priority than those that apply to Series objects. If the same custom property is set for a Series object and one of its DataPoint objects, the setting for the DataPoint object takes precedence.

For example, this feature was used when creating Figure 14-35, where a few data points have different rendering style from the others.

![](img/82380937858cf194794c233587bd3c1e_657_2.png)

There are many properties and custom properties you can use to tailor chart types to your needs. You can read more about them in the MSDN documentation of the chart control at http://msdn.microsoft.com/en-us/library/dd489233 (VS.100).aspx.

## Chart Coordinate System

The Chart control uses a coordinate system to position titles, legends, annotations, and chart areas in the chart picture. To do this, it uses each element's Position property. The chart coordinate system has the following characteristics:

- The chart coordinate system has its origin (0, 0) in the upper-left corner of the chart picture.
- In the (X, Y) coordinates, the X value points to the horizontal axis, and the Y value points to the vertical axis.

The unit of measure is a percentage of the chart picture's width and height. Coordinate values must be between 0 and 100. Relative coordinates ensure that objects remain relative to one another when the chart is resized.

A chart area positions each of its elements using a similar coordinate system. Coordinates (0, 0) represent the upper-left corner of the chart area, and coordinates (100, 100) represent the lower-right corner of the chart area. When a legend is docked to a chart area, it is positioned using the chart area's coordinate system.

Understanding how the coordinate system works is especially useful when you want to implement custom drawing or user interactions (for example, mouse hit testing). To perform custom drawing using GDI+ functions in your code, you must convert the relative coordinates to absolute pixel coordinates. The ChartGraphics class contains methods for absolute-to-relative and relative-to-absolute conversion of PointF, RectangleF, and SizeF structures. To demonstrate these concepts, you can change the WpfSimpleChart sample program to add custom drawings.

Open the WpfSimpleChart project, and then open the SimpleChart.cs user control in design view. In the Properties window, add an event handler method for the PostPaint event, and write the method body as shown in Listing 14-7.

![](img/82380937858cf194794c233587bd3c1e_658_0.png)

### LISTING 14-7: SimpleChart.cs (chart1_PostPaint Method Added)

```csharp
using System.Drawing;
using System.Windows.Forms;
using System.Windows.Forms.DataVisualization.Charting;
using System;

namespace WpfSimpleChart
{
    public partial class SimpleChart : UserControl
```

### LISTING 14-7 (continued)

```csharp
{
    public SimpleChart()
    {
        InitializeComponent();
        SetupChart();
    }

    private void SetupChart()
    {
        var title = new Title("This is a Windows Forms chart in WPF");
        title.Font = new System.Drawing.Font("Calibri", 18F, FontStyle.Bold);
        chart1.Titles.Add(title);

        var datapoints = chart1.Series[0].Points;
        for (int i = 0; i < 10; i++)
            datapoints.Add(new DataPoint(i,
                Math.Pow(Math.Abs(5 - i), 2.5)));
    }

    private void chart1_PostPaint(object sender, ChartPaintEventArgs e)
    {
        // --- Uncomment this code to see how custom paint works
        // (e.ChartElement is ChartArea)
        {
            var chartArea = e.ChartElement as ChartArea;
            var absRect = new RectangleF(10.0F, 10.0F, 80.0F, 80.0F);
            var absAreaRect = e.ChartGraphics.GetAbsoluteRectangle(absRect);
            var rect = new Rectangle((int)absAreaRect.X, (int)absAreaRect.Y,
                (int)absAreaRect.Width, (int)absAreaRect.Height);
            e.ChartGraphics.Graphics.DrawRectangle(System.Drawing.Pens.Red, rect);
        }
        else if (e.ChartElement is Series)
        {
            var series = e.ChartElement as Series;
            foreach (DataPoint point in series.Points)
            {
                var position = new PointF();
                position.X = (float)e.ChartGraphics.GetPositionFromAxis(
                    "ChartArea1", AxisName.X, point.XValue);
                position.Y = (float)e.ChartGraphics.GetPositionFromAxis(
                    "ChartArea1", AxisName.Y, point.Values[0]);
                position = e.ChartGraphics.GetAbsolutePoint(position);
                for (int rad = 5; rad <= 30; rad += 10)
                {
                    e.ChartGraphics.Graphics.DrawEllipse(System.Drawing.Pens.Purple,
                        position.X - rad / 2, position.Y - rad / 2, rad, rad);
                }
            }
        }
    }
}
```

This code draws a bounding rectangle around the chart area defined by the `absRect` rectangle and leaves 10 percent padding within the chart area. The `GetAbsoluteRectangle` method of the `ChartGraphics` class is used to translate relative coordinates to absolute ones stored in `absAreaRect`.

The cycle that iterates through data points draws concentric circles around data points. This cycle uses the `GetPositionFromAxis` method to translate the X value and Y value of a data point to absolute coordinates.

When you build and run the application, you can see the result of custom drawing, as shown in Figure 14-39.

![](img/82380937858cf194794c233587bd3c1e_660_0.png)

FIGURE 14-39: Custom drawings

## Three-Dimensional Charts

As you have seen, the Chart control supports displaying three-dimensional charts. The `ChartArea` class has a property named `Area3DStyle` with the type of `ChartArea3DStyle`. This is the property you can use to set up and customize how the specific chart area should display a three-dimensional chart. Figure 14-40 shows how the properties in `ChartArea.Area3DStyle` correspond to the appearance of the three-dimensional chart area.

![](img/82380937858cf194794c233587bd3c1e_660_1.png)

FIGURE 14-40: Three-dimensional style properties
