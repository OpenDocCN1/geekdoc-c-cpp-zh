```
xClient[i] = xUserToxClient(p, x[i], xMin, xMax);
yClient[i] = yUserToyClient(p, y[i], yMin, yMax);
}
}
```

```
public void Draw(System.Windows.Forms.Panel p, System.Drawing.Color c) {
// Draws a line in p
// p - panel control to draw plot
// n - number of points to plot
// xclient - array of x points (lower index is 0, upper index is n-1) // yclient - array of y points (lower index is 0, upper index is n-1) // c - color of line
System.Drawing.Graphics lineChart;
System.Drawing.Pen myPen;
lineChart = p.CreateGraphics();
myPen = new System.Drawing.Pen(c);
lineChart.Clear(p.BackColor);
for (int i = 0; i < xClient.Length - 1; i++)
{
// plot in client coordinates
lineChart.DrawLine(myPen, xClient[i], yClient[i], xClient[i + 1], yClient[i + 1]); }
lineChart.Dispose();
myPen.Dispose();
}
```

```
public int xUserToxClient(System.Windows.Forms.Panel p, double xUser, double xMin, double xMax) {
return ((int)((p.ClientSize.Width - 1) * (xUser - xMin) / (xMax - xMin))); }
public int yUserToyClient(System.Windows.Forms.Panel p, double yUser, double yMin, double yMax) {
return ((int)((p.ClientSize.Height - 1) * (yMax - yUser) / (yMax - yMin))); }
}
```

Each of the drawing object/methods is prefaced with System.Drawing. This can be avoided by placing this line: using System.Drawing;

at the top of the class definition file with the other using statements.

To use the LineChart class in your application, first add the class to your project. Then determine the number of points (n), the arrays of points (x and y) and a line color (c). Of course, you can name these variables anything you'd like. The line chart is then constructed for use in a panel control named myPanel using: LineChart myLineChart;

```
myLineChart = new LineChart(myPanel, n, x, y);
```