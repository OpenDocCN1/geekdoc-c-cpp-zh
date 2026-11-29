Most properties can be used very easily. When you change their values, the design surface refreshes immediately, and so you can check the effect of changes. However, there are a few properties that need further explanation.

# Strip Lines

Strip lines are used to draw rectangular strips across a ChartArea object, and are always drawn across the entire area. You can draw unlimited numbers of strip lines in a chart area. Listing 14-8 shows an example of setting up strip lines.

# LISTING 14-8: Windows Forms Code Setting Up Strip Lines

```
using System;
using System.Windows.Forms;
using System.Windows.Forms.DataVisualization.Charting;
using System.Drawing;
namespace StripLinesSample
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }
    }
    private void Form1_Load(object sender, EventArgs e)
    {
        // --- Set up data points
        var series = chart1.Series[0];
        series.Color = Color.Red;
        series.BorderColor = Color.DimGray;
        series.BorderWidth = 2;
        for (int i = 0; i < 6; i++)
        {
            series.Points.Add(new DataPoint(10 * i + 10, 5 * i + 5));
        }
        // --- Set up X-axis
        var xAxis = chart1.ChartAreas[0].Axes[(int)AxisName.X];
        xAxis.MinorGrid.Enabled = true;
        xAxis.MinorGrid.Interval = 5;
        xAxis.MinorTickMark.Enabled = true;
        xAxis.MinorTickMark.Interval = 5;
        // --- Set up strip line #1
        var stripLine1 = new StripLine();
        stripLine1.BackColor = Color.LightSalmon;
        stripLine1.Interval = 10;
        stripLine1.IntervalOffset = 6;
        stripLine1.StripWidth = 3;
        stripLine1.Text = "#1";
```