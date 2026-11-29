Just like area charts, using multiple series with range charts and spline range charts can result in series covering each other, so you must be careful with them, or use semi-transparent coloring.

# Special Chart Types

The chart control implements a few chart types for special purposes (for example, statistical and financial scenarios). Let's take a look at a few of them.

Step line charts are special forms of line charts that use horizontal and vertical lines to connect data points, resulting in a step-like progression. Figure 14-33 shows an example of a step line chart.

![](bbox=[0.54, 0.23, 0.93, 0.43])

A candlestick chart is a style of bar chart used primarily to describe, over time, price movements of a security (finance, derivative, or currency). It is a combination of a line chart and a bar chart, in that each bar represents the range of price movement over a given time interval. It is most often used in technical analysis of equity and currency price patterns.

The candlestick chart type uses four Y values (high, low, open, and close values) related to stock information. The size of the line is determined by the high and low values, while the size of the bar is determined by the open and close values. The open and close bars are displayed using different colors. The color used depends on whether the stock's price has gone up or down. Figure 14-34 shows an example of a candlestick chart.

![](bbox=[0.54, 0.48, 0.93, 0.68])

When specifying Y values for data points, be careful, because you can specify inconsistent Y values for a data point. For example, in Figure 14-34 the data point with X value of 4 has lower open and close values than the low value, and, obviously, it cannot be so in reality.

A candlestick chart is actually a special form of stock chart. A stock chart uses the same four Y values (high, low, open and close), but the markers for open and close values can be lines, triangles, or candlestick bars. Figure 14-35 shows a stock chart with data points customized so that you can see all available styles for markers.

![](bbox=[0.54, 0.7, 0.93, 0.93])