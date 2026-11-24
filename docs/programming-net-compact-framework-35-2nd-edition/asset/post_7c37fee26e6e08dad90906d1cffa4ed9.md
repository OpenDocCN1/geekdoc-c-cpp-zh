
rows of the DataGrid control and the rows of the data object; row 4 in the DataGrid control will be row 4 in the data object, row 0 in the DataGrid control will be row 0 in the data object.

But the same is not true for columns. Columns of the data object can appear in any sequence within the DataGrid control, or they can be absent. Therefore, you must access the current DataGridTableStyle object to determine which data object column maps to which DataGrid column. The current DataGridTableStyle object will be the one whose MappingName property equals the TableName property of the DataGrid control's DataSource property. Then iterate through the GridColumnStyle collection of the TableStyles object. The GridColumnStyle objects will be in the same sequence as the DataGrid columns, and for each column style the MappingName property will contain the name of the data object column.

You can see why we recommend letting data binding do the work for you. Table 4.12 lists the paths to follow to obtain information about a DataGrid control and its bound object when responding to the CurrentCellChanged event or to mouse events.

## TABLE 4.12: Obtaining DataGrid and Bound DataTable Information

| Reference Number | Datum | Path (Where e is the MouseEventArgs Parameter) |
|---|---|---|
| 1 | Cell under mouse: cell type | DataGrid.HitTest(e.X, e.Y).Type |
| 2 | Cell under mouse: row number | DataGrid.HitTest(e.X, e.Y).Row |
| 3 | Cell under mouse: column number | DataGrid.HitTest(e.X, e.Y).Column |
| 4 | Current cell: cell type | Always 1 |
| 5 | Current cell: row number | DataGrid.CurrentCell.RowNumber |
| 6 | Current cell: column number | DataGrid.CurrentCell.ColumnNumber |
| 7 | Data value of cell located at row X, column Y | DataGrid[X, Y] |
| 8 | Bounds of cell located at row X, column Y | DataGrid.GetCellBounds(X, Y) |
| 9 | TableName of bound data object | DataGrid.DataSource.TableName |
| 10 | TableStyle used with bound data object | TableStyle object whose MappingName property equals #9 |
| 11 | Data object row number of DataGrid row number X | X |
| 12 | Data object column name of DataGrid column number Y | MappingName property value of GridColumnStyles[Y] of #10 |
| 13 | Data object column number of DataGrid column number Y | Column number of #12 |
| 14 | Data object data element that maps to DataGrid row X, column Y | Value of DataTable.Rows[X] of #11 |
| 15 | Data type of data object data element that maps to DataGrid row X, column Y | GetType method of #14 |

To illustrate Table 4.12, we will write a sample application. This application is located in the DisplayBindingInfo project.

The application will react to CurrentCellChanged events and MouseMove events by displaying information about the current cell and the cell located beneath the mouse. This information includes the cell type, row number, and column number of the cell; the contents of the cell; the column name, value, and data type of the bound field in the underlying DataTable; and the primary key value of the current row. This information is necessary not only to determine the cell in question but also to access the corresponding data element within the bound DataTable.

Normally, we do not respond to MouseMove events in our sample applications because most applications must run in a nonmouse environment. In this application, however, we use the MouseMove event rather than the MouseDown or MouseUp event because the information displayed is applicable to any mouse event, and responding to MouseMove events produces a more animated display.

We use both simple and complex data binding with the DataGrid control in this application. The reason for using complex data binding is obvious—as in past applications, it is the mechanism through which the project information is displayed within the DataGrid. The reason for using simple data binding with the DataGrid control is less obvious but potentially just as beneficial.

## 4.4.6 Using Simple Data Binding with the DataGrid Control

As with the previous sample application, we have chosen not to display the Project Identity field, strIdent, in the DataGrid control. But if the user requests a drill-down operation, desiring additional information about the current row, we need to know the identity value of that row; that is, we need to know the project's primary key value even though it is not displayed in the DataGrid control. It would be ideal if this value were stored in a property of the DataGrid control, but it isn't.

However, we can use simple data binding to achieve this by taking advantage of the fact that a DataGrid control's Text property is normally unused. We can use it to hold the primary key value by binding the DataGrid control's Text property to the primary key column of the data object, in this example, strIdent, as shown in the following code:

```
dgridProjects.DataBindings.Add(
    "Text",
    dgridProjects.DataSource,
    "strIdent");
```

Having the primary key value of the current row available in the Text property is very useful when working with databases because data retrieval routines often require a primary key value as an input parameter.

## 4.4.7 Accessing DataGrid Information

When we run the application (whose code is presented in this subsection, beginning with Listing 4.8 and ending with Listing 4.12) and request to see information based on the CurrentCellChanged event, we obtain the output shown in Figure 4.12. Note that the Name and Data Type fields refer to the data object, not the DataGrid control, and that the Key field displays the selected cell's primary key value, also from the data object.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_189_0.png)

FIGURE 4.12: Displaying Cell Information

We begin our application with some namespace declarations, followed by Designer-generated code, some of which we have removed for the sake of compactness in Listing 4.8.

## LISTING 4.8: The Start of the Hit Testing Program

```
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
        :
        :
        internal System.Windows.Forms.Label lblDatumEvent;
        private System.Windows.Forms.DataGrid dgrdProjects;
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
#region Windows Form Designer generated code
static void Main()
{
    Application.Run(new FormMain());
}
```

Next comes the form's Load event handler (shown in Listing 4.9), which loads, binds, and styles the data using the utility routines we mentioned earlier.

## LISTING 4.9: The Load Event Handler

```
private void FormMain_Load(object sender, EventArgs e)
{
    YaoDurant.Data.UtilData utilData = new UtilData();
    YaoDurant.GUI.UtilIGUI utilIGUI = new UtilIGUI();

    // Make the Project table the DataSource.
    // Make the strIdent field of the currently
    // selected row the Text property of the DataGrid
    // control.
    dgrdProjects.DataSource = utilData.GetProjectsDT();
    dgrdProjects.DataBindings.Clear();
    dgrdProjects.DataBindings.Add(
        "Text",
        dgrdProjects.DataSource,
        "strIdent");

    // Use a utility routine to style the
    // layout of Projects in the DataGrid.
    UtilIGUI.AddCustomDataTableStyle(dgrdProjects,
        "Projects");
}
```

The application handles MouseMove events by using the sender, DataSource, HitTest, and TableStyle objects to obtain information about the cell under the mouse and its bound data element, as shown in Listing 4.10.

## LISTING 4.10: Performing Hit Testing as the Mouse Is Moving

```
private void dgrdProjects_MouseMove(object sender,
    MouseEventArgs e)
{
    // If the user is not interested in
```
