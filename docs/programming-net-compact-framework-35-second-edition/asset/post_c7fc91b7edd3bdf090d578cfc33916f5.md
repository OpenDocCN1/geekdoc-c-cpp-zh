
![](img/2f1aa64dd495785f02701c4a6de4cd61_188_0.png)

FIGURE 4.12: Displaying Cell Information

We begin our application with some namespace declarations, followed by Designer-generated code, some of which we have removed for the sake of compactness in Listing 4.8.

### LISTING 4.8: The Start of the Hit Testing Program

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using System.Data;
using YaoDurant.Data;
using YaoDurant.GUI;

namespace DisplayBindingInfo
{
    public class FormMain : System.Windows.Forms.Form
    {
        internal System.Windows.Forms.Panel panelChoice;
        internal System.Windows.Forms.RadioButton optMouseOver;
        ..
        ..
        internal System.Windows.Forms.Label lblDatumEvent;
        private System.Windows.Forms.DataGrid dgridProjects;
        private System.Windows.Forms.MainMenu mainMenu1;

        public FormMain()
        {
            InitializeComponent();
        }
    }
}

protected override void Dispose( bool disposing )
{
    base.Dispose( disposing );
}
#Region Windows Form Designer generated code
static void Main()
{
    Application.Run(new FormMain());
}
```

Next comes the form's Load event handler (shown in Listing 4.9), which loads, binds, and styles the data using the utility routines we mentioned earlier.

### LISTING 4.9: The Load Event Handler

```csharp
private void FormMain_Load(object sender, EventArgs e)
{
    YaoDurant.Data.UtilGrid utilData = new UtilGrid();
    YaoDurant.GUI.UtilGUI utilGUI = new UtilGUI();

    // Make the Project table the DataSource.
    // Make the strident field of the currently
    // selected row the Text property of the DataGrid
    // control.
    dgridProjects.DataSource = utilData.GetProjectsDT();
    dgridProjects.DataBindings.Clear();
    dgridProjects.DataBindings.Add(
        "Text",
        dgridProjects.DataSource,
        "strident");

    // Use a utility routine to style the
    // layout of Projects in the dataGrid.
    UtilGUI.AddCustomDataTableStyle(dgridProjects,
        "Projects");
}
```

The application handles MouseMove events by using the sender, DataSource, HitTest, and TableStyle objects to obtain information about the cell under the mouse and its bound data element, as shown in Listing 4.10.

### LISTING 4.10: Performing Hit Testing as the Mouse Is Moving

```csharp
private void dgridProjects_MouseMove(object sender,
    MouseEventArgs e)
{
    // If the user is not interested in
    // this event, do not handle it.
    if ( ! optMouseOver.Checked )
    {
        return;
    }

    // Tell the user what information is being shown.
    lblDatumEvent.Text = "Cell Under Mouse";

    // Store the DataGrid object for early binding.
    DataGrid dgrdSender = (DataGrid)sender;

    // Store the DataGrid's DataSource object.
    DataTable dtabDataSource =
        (DataTable)dgrdSender.DataSource;

    // Use the DataSource name to retrieve
    // and store the current TableStyle.
    DataGridTableStyle dgtsCurrent =
        dgrdSender.TableStyles[dtabDataSource.TableName];

    // Use the DataGrid's HitTest method to get the
    // HitTest object for this mouse location.
    DataGrid.HitTestInfo htsTestInfo;
    htsTestInfo = dgrdSender.HitTest(e.X, e.Y);

    // Clear the labels that are meaningful only
    // if the mouse is over a data cell.
    lblDatumEvent.Text = string.Empty;
    lblDatumValue.Text = string.Empty;
    lblDatumDataType.Text = string.Empty;

    // Display HitTest properties in the labels.
    lblDatumType.Text = htsTestInfo.Type.ToString();
    lblDatumRow.Text = htsTestInfo.Row.ToString();
    lblDatumColumn.Text = htsTestInfo.Column.ToString();

    // If the mouse is positioned over a data column...
    if ( htsTestInfo.Column != -1 )
    {
        // Obtain the DataSource's column name from
        // the current TableStyles collection of the
        // current TableStyle.
        string strColumnName =
            dgtsCurrent.GridColumnStyles[htsTestInfo.Column].
                MappingName;
        lblDatumColumn.Text = strColumnName;

        // Obtain the DataSource column's data type.
        lblDatumType.Text =
            dtabDataSource.Rows[0][strColumnName].
                GetType().ToString();
    }

    // If the mouse is positioned over a data cell...
    if (htsTestInfo.Row != -1)
    {
    // EITHER

    // Obtain and display the cell value from
    // the underlying DataSource object.
    lblDatumValue.Text =
    dtabDataSource.Rows[htsTestInfo.Row]
    [strColumnName].ToString();

    // OR

    // Obtain and display the cell value from
    // the DataGrid itself.
    lblDatumValue.Text =
    dgrdSender[htsTestInfo.Row,
    htsTestInfo.Column].ToString();
    }
}
}
```

The CurrentCellChanged event handler is similar, except that it uses the CurrentCell object rather than a HitTest object to determine the appropriate cell. Listing 4.11 shows the code.

### LISTING 4.11: Obtaining Information about the New Current Cell

```csharp
private void dgridProjects_CurrentCellChanged(
    object sender,
    EventArgs e)
{
    // If the user is not interested in
    // this event, do not handle it.
    if (!optCellSelection.Checked )
    {
        return;
    }

    // Tell the user what information is being shown.
    lblDatumEvent.Text = "Current Cell";

    // Store the DataGrid object for early binding.
    DataGrid dgrdSender = (DataGrid)sender;

    // Store the DataGrid's DataSource object.
    DataTable dtabDataSource =
        (DataTable)dgrdSender.DataSource;

    // Use the DataSource name to retrieve
    // and store the current TableStyle.
    DataGridTableStyle dgtsCurrent =
        dgrdSender.TableStyles[dtabDataSource.TableName];

    DataGridCell cellCurr = dgrdSender.CurrentCell;

    // Display CurrentCell properties in the labels.
    lblDatumType.Text = "1";
    lblDatumRow.Text = cellCurr.RowNumber.ToString();
    lblDatumColumn.Text = cellCurr.ColumnNumber.ToString();
    // Obtain the DataSource's column name from
    // the ColumnStyles collection of the
    // current TableStyle.
    string strColumnName =
        dgtsCurrent.GridColumnStyles[cellCurr.ColumnNumber].
            MappingName;
    lblDatumName.Text = strColumnName;

    // Obtain the DataSource column's data type.
    lblDatumDataType.Text =
        dtabDataSource.Rows[0][strColumnName].
            GetType().ToString();

    // EITHER
    // Obtain and display the cell value from
    // the underlying DataSource object.
    lblDatumValue.Text =
        dtabDataSource.Rows[cellCurr.RowNumber]
        [strColumnName].ToString();

    // OR
    // Obtain and display the cell value from
    // the DataGrid itself.
    lblDatumValue.Text =
        dgrdSender[cellCurr.RowNumber,
        cellCurr.ColumnNumber].ToString();

    // Display the primary key of the row, based on
    // the DataBindings entry that was added
    // during the Load event.
    lblDatumKey.Text = dgrdSender.Text;
}
}
```

The final routine in the application, as shown in Listing 4.12, responds to the user's request to switch from CurrentCell mode to MouseMove mode.

### LISTING 4.12: Changing Modes

```csharp
private void optAny_CheckedChanged(object sender,
    EventArgs e)
{
    // Clear the Labels.
    this.lblDatumEvent.Text = string.Empty;
    this.lblDatumType.Text = string.Empty;
    this.lblDatumRow.Text = string.Empty;
    this.lblDatumColumn.Text = string.Empty;
    this.lblDatumName.Text = string.Empty;
    this.lblDatumValue.Text = string.Empty;
    this.lblDatumKey.Text = string.Empty;
    this.lblDatumDataType.Text = string.Empty;
    this.lblHdrKey.Visible = optCellSelection.Checked;
}
}
```

Now that we know how to obtain the necessary information to react to user input, we'll write two applications that use this information. Each application will address a common challenge associated with the DataGrid control. The first application will provide drill-down capability, while the second application will perform in-place editing.

## 4.4.8 Providing Drill-Down Capability

Our drill-down application (located in the DrillDownSameForm project) presents project information within the DataGrid control, similar to the previous application. When the user taps within a row header, thus selecting a particular project, the application's menu allows the user to request that the application drill down into the selected project.

The application drills down into the project by replacing the information in the DataGrid control with a list of the tasks required for the selected project, as shown in Figure 4.13. The application also displays the name of the selected project in a table located above the DataGrid control.

The initial display of project information within the DataGrid control uses the same database simulation routine and DataGrid styling routine we used in the previous application. Like any Windows application, desktop or mobile, ours uses a context menu to allow the user to make context
