At this point, the chart's visual properties are set up. The only thing that remains is to bind the data coming from the ProcessList.GetTopWorkingSet() method to the chart. It's simple. In the MainForm_Load event, you can set up this binding as shown in Listing 14-3.

```
LISTING 14-3: MainForm.cs Modified for Data Binding

using System;
using System.Windows.Forms;
using System.Windows.Forms.DataVisualization.Charting;

namespace ProcessInfoChart
{
    public partial class MainForm : Form
    {
        public MainForm()
        {
            InitializeComponent();
        }

        private void MainForm_Load(object sender, EventArgs e)
        {
            processInfoBindingSource.DataSource = ProcessList.GetTopWorkingSet(10);
        }
    }
}

Code file [MainForm.cs] available for download at Wrox.com
```

Build and run the application to see the results. Figure 14-13 shows the chart with the two chart areas showing process information.

![](bbox=[0.09, 0.62, 0.6, 0.9])

# FIGURE 14-13: Chart showing process information