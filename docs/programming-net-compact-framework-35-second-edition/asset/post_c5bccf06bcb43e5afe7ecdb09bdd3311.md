
![](img/2f1aa64dd495785f02701c4a6de4cd61_194_0.png)

FIGURE 4.13: Response to the Drill-Down Request

sensitive selections. For our current purposes, this context menu is simply the mechanism that allows the user to request a drill-down operation.

Because the routine that drills down into the selected project requires the project's primary key as an input parameter, we once again use both simple and complex data binding.

The complete drill-down application is presented in Listings 4.13 through 4.15. We begin our application with five reference variables to hold information we will need during the course of the application plus two to hold context menu entries, as shown in Listing 4.13.

### Listing 4.13: The Start of the Drill-Down Program

```csharp
using System;
using System.Drawing;
using System.Collections;
using System.Windows.Forms;
using System.Data;
using YaoDurant.Data;
using YaoDurant.GUI;

namespace DrillDownSameForm
{
    public class FormMain : System.Windows.Forms.Form
    {
        internal System.Windows.Forms.Label lblProjectName;
        private System.Windows.Forms.DataGrid dgrdDisplay;
        private System.Windows.Forms.ContextMenu cmenuDrill;
```

private System.Windows.Forms.MainMenu mainMenu;

public FormMain()
{
    InitializeComponent();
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

// A reference to the DataSet
private DataSet dsetTimeTracker;
// A reference to the Projects DataTable
private DataTable dtabProjects;
// A reference to the Tasks DataTable
private DataTable dtabTasks;

// Two context menu items
private MenuItem mitemDrillDown = new MenuItem();
private MenuItem mitemDrillUp = new MenuItem();
```

The reference variables are followed by our FormLoad event handler, which performs the data binding and styling, as shown in Listing 4.14.

### Listing 4.14: The Form's Load Event Handler

```csharp
private void FormMain_Load(object sender, EventArgs e)
{
    // Create utility objects.
    YaoDurant.Data.UtilData utilData = new UtilData();
    YaoDurant.GUI.UtilGUI utilGUI = new UtilGUI();

    // Set references to data objects.
    dsetTimeTracker = utilData.GetProjectsDataSet();
    dtabProjects = dsetTimeTracker.Tables["Projects"];
    dtabTasks = dsetTimeTracker.Tables["Tasks"];

    // Make the Projects table the DataSource.
    // Make the strident field of the currently
    // selected row the Text property of the DataGrid
    // control.
    dgrdDisplay.DataSource = dtabProjects;
```

dgrdDisplay.DataBindings.Clear();
dgrdDisplay.DataBindings.Add(
    "Text",
    dgrdDisplay.DataSource,
    "strident");
    // Use a utility routine to style the
    // layout of Projects in the DataGrid.
    UtilGUI.AddCustomDataTableStyle(dgrdDisplay,
    "Projects");
    // Initialize the context menu.
    InitContextMenu();
```

When the user taps within the DataGrid control, we need to determine whether the tap is within a row header, and if so, we need to present the context menu that allows the user to request a drill-down operation, as shown in the following code:

```csharp
private void dgrdDisplay_MouseUp(object sender,
    MouseEventArgs e)
{
    // If the user has clicked in a row header,
    // display the context menu.
    if (dgrdDisplay.HitTest(e.X, e.Y).Type ==
        DataGrid.HitTestType.RowHeader)
    {
        dgrdDisplay.ContextMenu.Show(
            dgrdDisplay,
            new Point(e.X, e.Y));
    }
}
```

When the user requests a drill-down operation, we call the DrillDown routine, passing it the identity value of the selected row:

```csharp
private void mitemDrillDown_Click(object sender,
    EventArgs e)
{
    // The Text property of the DataGrid has been bound
    // to the strident column of the DataSource row.
    // So, the identity of the selected project will
    // be in the Text property.
    DrillDown(dgrdDisplay.Text);
}
```

Note how much simpler this code is because of the simple data binding that we established during the Load event, a binding that causes the row's primary key value to be bound to the Text property of the DataGrid control.

The DrillDown routine, which replaces the information in the DataGrid control with the list of required tasks for the chosen project, is shown next. It uses a DataView of the Tasks DataTable, which it limits to just the tasks of the selected project by setting the DataView's Filter property, and then binds the DataView to the DataGrid. We cover the DataView class in greater detail in Chapter 6.

```csharp
private void DrillDown(string strProjident)
{
    // Note which project is being displayed.
    lblProjectName.Text =
        dtabProjects.Rows[
            dgrdDisplay.CurrentCell.RowNumber]["strName"].
        ToString();

    // Create a view of the Tasks table.
    DataView dviewProjectTasks = new DataView(dtabTasks);

    // Set it to display only strProjident tasks.
    dviewProjectTasks.RowFilter =
        "strProjident = '" + strProjident + "'";

    // Bind it to the DataGrid control.
    dgrdDisplay.DataSource = dviewProjectTasks;
}
```

If the user requests a drill-up operation, the code is even simpler, for all that is needed is to clear the Label control and to rebind the project table to the DataGrid, as shown in the following code:

```csharp
private void DrillUp() {
    // Bind the Projects DataTable to the DataGrid control.
    dgrdDisplay.DataSource = dtabProjects;

    // Clear the project name display.
    lblProjectName.Text = string.Empty;
}
```

Two other routines, in support of the context menu, are needed to complete our program. The first one initializes the context menu by adding the two possible choices to it:

```csharp
private void InitContextMenu()
{
    // Add "Drill Down" and "Drill Up" entries
    // to the context menu.
    cmenuDrill.MenuItems.Clear();

    mitemDrillDown.Text = "Drill Down";
    mitemDrillDown.Click +=
        new EventHandler(mitemDrillDown_Click);
    cmenuDrill.MenuItems.Add(mitemDrillDown);

    mitemDrillUp.Text = "Drill Up";
    mitemDrillUp.Click +=
        new EventHandler(mitemDrillUp_Click);
    cmenuDrill.MenuItems.Add(mitemDrillUp);
}
```

The second routine enables and disables the context menu items so that the user cannot select Drill Down when already down or Drill Up when already up. Listing 4.15 shows the end of the program.

### Listing 4.15: The End of the Drill-Down Program

```csharp
private void cmenuDrill_Popup(object sender, EventArgs e)
{
    // If already "Up", the user can only go "Down",
    // and vice versa.
    if (dgrdDisplay.DataSource == dtabProjects)
    {
        if (mitemDrillDown.Enabled == true)
        {
            mitemDrillDown.Enabled = false;
        }
        else
        {
            mitemDrillDown.Enabled = false;
            mitemDrillDown.Checked = true;
        }
        mitemDrillDown.Enabled = !mitemDrillDown.Enabled;
        mitemDrillUp.Checked = !mitemDrillDown.Checked;
    }
}
```

So, by understanding how to perform a hit test to determine the mouse location within a DataGrid control, by knowing how to obtain information about the current cell, and by making full use of both simple and complex data binding, we can provide drill-down capability to the application with a minimum amount of code.

Let's move on to address the other user input challenge associated with the DataGrid control: in-place editing.

## 4.4.9 Providing In-Place Editing Capability

A .NET Compact Framework DataGrid control is used for display only. Unlike its desktop counterpart, it does not provide any data modification capability to the user. To overcome the display-only limitation of the DataGrid control, you must provide the data modification capability yourself.

Your application must take two steps to provide in-place editing for a DataGrid control.

1. Present a control capable of accepting input, such as a TextBox, preferably with the text already highlighted, whenever the user indicates that he wishes to modify the contents of the CurrentCell.
2. Provide a mechanism for the user to indicate that he has completed, or is canceling the update. If an update was requested, move the contents of the input control into the CurrentCell. If appropriate, hide the input control.

Here are some things to keep in mind as you design your in-place editing functionality.

- You could respond to an update request in a manner similar to Microsoft Excel by permanently displaying a TextBox control above the grid. Alternatively, you could choose to temporarily display the TextBox control directly over the current cell for the duration of the data entry.
- If you choose to display the input control only while the update is in progress, it will be difficult to automate the edit, update, and cancel steps. That is, it’s tricky to make the input control automatically appear with highlighted text as the user tabs, tabs, or arrows into a new current cell. It’s also hard to update the old current cell as the user moves into a new current cell while the old current cell is being edited.
- You will not need to update the underlying data object because data binding will do that for you as you update the DataGrid control.
