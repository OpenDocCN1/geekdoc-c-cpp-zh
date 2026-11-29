
}
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    ChartHost.Child = new SimpleChart();
}
}

Code file [MainWindow.xaml.cs] available for download at Wrox.com

Your chart is now hosted in the WPF MainWindow, and your application is ready to run. Figure 14-15 shows that it works as expected.

![](img/82380937858cf194794c233587bd3c1e_646_0.png)

FIGURE 14-15: Chart hosted in a WPF window

> Although the chart is hosted in a WPF window, it uses GDI+ technology to render the chart. Right now, Microsoft does not ship a WPF chart with Visual Studio 2010. When you need to use one, you can buy one from your preferred UI control vendor or examine free WPF chart solutions.

## USING CHART CONTROLS

Earlier in this chapter, you read an overview of chart creation, and you became familiar with a few chart elements (such as chart areas, series, data points, titles, and so on). Now, let's dive deeper into the use of chart controls.

### Elements of a Chart

A chart has many elements, each playing a specific role in rendering the final view of the chart. Table 14-1 describes various chart elements, as shown in Figure 14-16.

### TABLE 14-1: Chart Elements

| ELEMENT | DESCRIPTION |
| :--- | :--- |
| Chart picture | This is the entire image that is produced, and corresponds to the root Chart class. |
| Series | This is a related group of data points. Each series has an associated chart type. The number of series that a chart can display, as well as how it displays the series, depends on the chart type you specify. This element corresponds to the Series class. |
| Chart area | This is a rectangular area that is used to draw the series, labels, axes, grid lines, tick marks, and so on. Depending on the chart type, multiple series can be plotted in one chart area. This element corresponds to the ChartArea class. |
| Plot area | This is the rectangular area in a chart area that is used to plot the chart series and grid lines. Labels, tick marks, and axes titles are drawn outside of the plotting area, but inside the chart area. The plot area can be set using the InnerPlotPosition property of the hosting ChartArea. |
| Title | This is a title on the chart picture. You can add any number of titles to a chart picture. This element corresponds to the Title class, an item in the chart's Titles collection. |
| Axis label | This is a label on an axis. It is generated automatically if no custom labels are supplied. This element corresponds to the Label class. |
| Axis title | This is the title of an axis, which describes what the axis represents. |
| Legend | This is a legend for the chart picture. There can be more than one legend in a chart picture. This element corresponds to an item in the chart's Legends collection. |
| Grid lines | These are the horizontal and vertical grid lines, which usually occur in conjunction with tick marks. This element corresponds to the Grid class. |
| Tick marks | These are marks on the axes, which usually occur in conjunction with grid lines. This element corresponds to the TickMark class. |
| Data label | This is a label that describes a data point. |

![](img/82380937858cf194794c233587bd3c1e_648_0.png)

### FIGURE 14-16: Overview of chart elements

### The Chart Class

The Chart class is a Windows Forms control class. When you intend to add charting functionality to your applications, you must add one or more Chart controls to your forms, and set up their properties. The Chart control has dozens of properties, many of which are the common Windows Forms control properties (such as the ones in the Behavior, Design, and Layout categories), while others influence the appearance of chart elements.

The chart class has a few properties that you can use to set up the data and the structure of the chart, they can be found under the Chart and Data categories. Table 14-2 describes them.

### TABLE 14-2: Properties Defining the Structure and Data of a Chart

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| Annotations | You can add annotations to the chart or to the data points in the chart. The chart control comes with 13 types of annotations, including lines, arrows, texts, rectangles, borders, and many more. |
| ChartAreas | Each chart may contain one or more chart areas. A chart area is a rectangular area where you can plot a specific chart type for one or more data series belonging to a chart. Earlier in this chapter, Figure 14-6 showed a chart with one chart area displaying the two data series of the chart. Figure 14-7 showed how these series were assigned to separate chart areas. |
| Legends | Each chart can have zero, one, or more legends that may belong either to the chart, or to a specific chart area. Earlier in this chapter, Figure 14-8 showed a single legend assigned with the chart. Figure 14-9 showed how this legend was split into two, each associated with one chart area. |
| Series | Series are sets of data points from which the entire data content of the chart is composed. One chart may have one or more series. Each series can be assigned to exactly one chart area, and can be shown in one legend or without a legend. The series also should be assigned to exactly one chart area. |
| Titles | Titles are text decorations that can belong either to the chart, or to one of the chart areas. You can add an unlimited number of titles to the chart, and you can dock, align, and position them relatively to the chart or chart area to which they belong. |
| DataSource | You can bind the chart to a data source, just like any other data-aware controls. The DataSource property defines the source from which the chart obtains its data. |

Figure 14-17 shows a simplified Unified Modeling Language (UML) class diagram of the entities related to the Chart class. This figure helps you visualize the relations among the entities described in Table 14-2.

![](img/82380937858cf194794c233587bd3c1e_649_0.png)

### FIGURE 14-17: Class diagram of Chart-related entities

### Chart Types

The Chart control can display more than 30 types of charts. Some of them are general-purpose chart types — like Column, Bar, and Area charts — but there are a few of them that have special applications — such as Stock, Polar, or Radar charts. You can set the chart type separately for each series, and one series has exactly one chart type.

The ChartType property of a Series instance holds the chart type defining how the specific series should be displayed. It gets its value from the SeriesChartType enumeration. One chart area may contain one or more series, and each series within a chart area may use separate chart types.

However, not all chart types are compatible with each other — they cannot be shown in the same chart area. If you try to use incompatible chart types together, you will get the following error messages:

- > In design mode, the chart disappears and the following message is displayed in the chart placeholder: “Chart Preview is not available. An action that you performed has caused failure in Chart Preview.”
- > At run-time, an InvalidOperationException is raised with the following message: “The chart area contains incompatible chart types.”

When you add data points to a series, each DataPoint instance may have exactly one X value (defined by the XValue property) and one or more Y values (defined by the YValues property). Earlier in this chapter, you saw samples that utilized only one Y value per data point, but there are chart types (for example Range, Bubble, Candlestick, and Stock charts) that require more (two or four) Y values.

Series has a property named YValuesPerPoint with a default value of 1. When you select the chart type, this value will be automatically updated to the required number of Y values for the selected chart type. When you declare a data point manually, you can set a comma-separated list of double values in the YValues property of a DataPoint. If you set the values programmatically, YValues is represented as a double array (double[], in C#), so you can use an array to set this property.

Series and their DataPoint instances have custom properties that vary with chart types. For example, column and bar charts have a DrawStyle property defining how the column or bar should be drawn (flat, cylinder, emboss, and so on).

Let's take a closer look at chart types, and how you should set up data points depending on the chart type used for a specific series.

#### Column and Bar Charts

The most frequently used charts are column charts representing each value as a column. This is the default type for a series. Figure 14-18 shows a column chart with two series.

![](img/82380937858cf194794c233587bd3c1e_650_0.png)

### FIGURE 14-18: Column chart example
