```
LISTING 14-11 (continued)

{
    public partial class MainForm : Form
    {
        public MainForm()
        {
            InitializeComponent();
        }
        private void MainForm_Load(object sender, EventArgs e)
        {
            chart1.DataSource = null;
            var processes = new List<ProcessInfo>(ProcessList.GetTopWorkingSet(10));
            chart1.Series.Clear();
            chart1.DataBindTable(processes, "Name");
            chart1.Series[1].ChartArea = "ChartArea2";
            chart1.Series[1].Legend = "Legend2";
        }
    }
}
```

Code file [MainForm.cs] available for download at Wrox.com

Because DataBindTable creates a new series, the code first clears the Series collection, and then up to Series[1] to use the second chart area and the related legend.

You can directly bind data through the Series.Points property. (It has a type of DataPoint Collection.) Table 14-14 describes the data-binding methods available for a DataPointCollection instance.

| METHOD | DESCRIPTION |
|---|---|
| DataBind | Data binds the X-value, Y-value(s), and property values of the data points (such as ToolTip or LabelStyle) to the data source. |
| DataBindXY | Data binds the X-value and Y-value(s) of the data points in the collection to the specified columns of the specified data sources. |
| DataBindY | Data binds the Y-value(s) of the data points to the specified columns of the specified data source. |

You can modify the ProcessInfoChart sample to use the DataBindXY method of the series. Change the code in MainForm.cs to that shown in Listing 14-12.