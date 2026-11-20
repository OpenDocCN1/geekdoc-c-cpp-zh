# Pie Charts

The example just discussed suggests an immediate application for such capabilities – drawing pie charts. Pie charts are used to compare values of like information or to show what makes up a particular quantity. For example, a pie chart could illustrate what categories your monthly expenses fit into. Or, here is a pie chart with 12 segments illustrating monthly rainfall (in inches) for my hometown of Seattle (the segments

![](bbox=[0.3, 0.15, 0.75, 0.4])

for the winter months are very big!):

This chart was created with Visual C#, by the way.

The steps for drawing a pie chart are straightforward. Assume you have n pieces of data (monthly rainfall, categorized expenditures, seasonal air traffic, various income sources). Follow these steps to create a pie chart using the Visual C# graphics methods:

+   > Generate n pieces of data to be plotted. Store this data in an array y[n] (a 0-based array).
+   > Sum the n elements of the y array to obtain a total value.
+   > Divide each y element by the computed total to obtain the proportional contributions of each.
+   > Multiply each proportion by 360 degrees – the resulting values will be the sweepAngle arguments in the DrawPie and FillPie functions.
+   > Draw each pie segment (pick a unique, identifying color) using FillPie and DrawPie (fill then draw to maintain border). Initialize the startAngle at zero. After drawing each segment, the next startAngle will be the previous value incremented by the current sweepAngle.

This code is a general class (PieChart) to draw a pie chart in a panel control. It uses another class (PieSlice, from Example 8-8) which is used to define each slice. You should be able to identify each of the steps listed above. The constructor has as arguments: n, the number of pie segments, y, the array of data (double data type) and c, an array of pie segment colors. Once constructed, the Draw method is used to draw the pie chart in p, the panel hosting the chart.

```
class PieChart
{
    PieSlice[] slice;
    public PieChart(int n, double[] y, System.Drawing.Color[] c) {
```