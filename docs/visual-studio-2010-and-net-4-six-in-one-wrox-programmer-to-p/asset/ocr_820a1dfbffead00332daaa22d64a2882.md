The lion's share of the work is done by the DataBindCrossTable method:

```
Chart1.DataBindCrossTable(
    reader,
    "Category",
    "Period",
    "Total",
    ");
```

This method reads the content represented by the reader object and groups the records into a series according to the field name passed in the second argument. The third and fourth arguments define the fields providing the values for the XValue and YValues properties of data points, respectively. The fifth argument allows setting up data bindings for any other data point properties. So, this sample creates separate data series according to the Category field using Period as the X value and Total as the Y value of data points.

Because DataBindCrossTable creates a new series, you must define the visual properties of these newly instantiated series. This is why the DataBindCrossTable invocation is followed by a foreach cycle:

```
foreach (var series in Chart1.Series)
{
    series.ChartType = SeriesChartType.Spline;
    series.BorderWidth = 4;
}
```

The DataBindCrossTable.aspx file contains several other visual properties for the chart, but those do not influence data binding. When you run the application and navigate to the sample page, you can see that five series are created as a result of the DataBindCrossTable call, as shown in Figure 16-4.

![](bbox=[0.1, 0.62, 0.73, 0.9])

FIGURE 16-4: Chart created with DataBindCrossTable