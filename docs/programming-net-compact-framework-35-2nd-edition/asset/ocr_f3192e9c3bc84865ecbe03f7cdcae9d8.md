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
}
```

When the user taps within the DataGrid control, we need to determine whether the tap is within a row header, and if so, we need to present the context menu that allows the user to request a drill-down operation, as shown in the following code:

```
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

```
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