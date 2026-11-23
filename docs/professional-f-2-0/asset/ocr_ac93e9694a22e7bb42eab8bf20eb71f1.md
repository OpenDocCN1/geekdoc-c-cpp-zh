LineSeries. The LineSeries can be declared with XAML, loaded from a static resource at design time, or created at runtime programmatically. See Figure 22-3 for an example of a line chart.

![](bbox=[0.092, 0.172, 0.66, 0.352])

FIGURE 22-3

To add the chart to the user control, an XML namespace is added to the UserControl element.

```
xmlns:chartingToolkit="clr-
namespace:System.Windows.Controls.DataVisualization.
Charting;assembly=System.Windows.Controls.DataVisualization.Toolkit"
```

Then add the Chart element to the contents of the Grid element.

```
<chartingToolkit:Chart
    Title="Chart Title"
    Name="chart1"
    Margin="12, 41,12, 0"
    Height="274">
    </chartingToolkit:Chart>
```

XAML is used to declaratively add a line series using a point collection by placing it inside the Chart element. Visual Studio 2010 automatically displays the chart in the designer (see Figure 22-4).

```
<chartingToolkit:LineSeries
    DependentValuePath="Y"
    IndependentValuePath="X"
    <chartingToolkit:LineSeries.ItemsSource>
    <PointCollection>
    <Point>0,15</Point>
    <Point>35, 5</Point>
    <Point>60, 3</Point>
    <Point>85, 15</Point>
    <Point>100,50</Point>
    </PointCollection>
    </chartingToolkit:LineSeries.ItemsSource>
    </chartingToolkit:LineSeries>
```

# Designer Tools

Visual Studio 2010 includes a built-in designer to enable WYSIWYG (what you see is what you get) design of the Silverlight XAML. (See Figure 22-5.) This allows for adjusting the background