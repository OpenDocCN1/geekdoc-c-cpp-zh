# # Chart Types

The Chart control can display more than 30 types of charts. Some of them are general-purpose chart types — like Column, Bar, and Area charts — but there are a few of them that have special applications — such as Stock, Polar, or Radar charts. You can set the chart type separately for each series, and one series has exactly one chart type.

The ChartType property of a Series instance holds the chart type defining how the specific series should be displayed. It gets its value from the SeriesChartType enumeration. One chart area may contain one or more series, and each series within a chart area may use separate chart types.

However, not all chart types are compatible with each other — they cannot be shown in the same chart area. If you try to use incompatible chart types together, you will get the following error messages:

+   > In design mode, the chart disappears and the following message is displayed in the chart placeholder: “Chart Preview is not available. An action that you performed has caused failure in Chart Preview.”

+   > At run-time, an InvalidOperationException is raised with the following message: “The chart area contains incompatible chart types.”

When you add data points to a series, each DataPoint instance may have exactly one X value (defined by the XValue property) and one or more Y values (defined by the YValues property). Earlier in this chapter, you saw samples that utilized only one Y value per data point, but there are chart types (for example Range, Bubble, Candlestick, and Stock charts) that require more (two or four) Y values.

Series has a property named YValuesPerPoint with a default value of 1. When you select the chart type, this value will be automatically updated to the required number of Y values for the selected chart type. When you declare a data point manually, you can set a comma-separated list of double values in the YValues property of a DataPoint. If you set the values programmatically, YValues is represented as a double array (double[], in C#), so you can use an array to set this property.

Series and their DataPoint instances have custom properties that vary with chart types. For example, column and bar charts have a DrawStyle property defining how the column or bar should be drawn (flat, cylinder, emboss, and so on).

Let's take a closer look at chart types, and how you should set up data points depending on the chart type used for a specific series.

# ## Column and Bar Charts

The most frequently used charts are column charts representing each value as a column. This is the default type for a series. Figure 14-18 shows a column chart with two series.

![](bbox=[0.53, 0.7, 0.93, 0.9])

FIGURE 14-18: Column chart example