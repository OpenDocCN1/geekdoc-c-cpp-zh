```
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

# LISTING 4.9: The Load Event Handler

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

# LISTING 4.10: Performing Hit Testing as the Mouse Is Moving

```
private void dgrdProjects_MouseMove(object sender,
    MouseEventArgs e)
{
    // If the user is not interested in
```