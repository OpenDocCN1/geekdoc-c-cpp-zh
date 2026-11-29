```
LISTING 14-5: SimpleChart.cs

using System.Drawing;
using System.Windows.Forms;
using System.Windows.Forms.DataVisualization.Charting;
using System;

namespace WpfSimpleChart
{
    public partial class SimpleChart : UserControl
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
            for (int i = 0; i <= 10; i++)
            {
                datapoints.Add(new DataPoint(i,
                    Math.Pow(Math.Abs(5 - i), 2.5)));
            }
        }
    }
}
```

Code file [SimpleChart.cs] available for download at Wrox.com

The initialization code sets up five data points in the chart and adds a title. When you instantiate SimpleChart, it will show up in the chart. The last step to allow this chart to be displayed in a WPF window is to embed it into the ChartHost control. Listing 14-6 shows you how easy it is.

```
LISTING 14-6: MainWindow.xaml.cs

using System.Windows;

namespace WpfSimpleChart
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }
    }
}
```