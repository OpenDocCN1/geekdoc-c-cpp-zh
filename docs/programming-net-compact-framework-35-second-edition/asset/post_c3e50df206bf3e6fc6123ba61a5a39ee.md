
```
// The default is: Do the update.
this.boolCancelUpdate = false;
}
```

In the MouseDown event handler, shown in Listing 4.22, we decide whether the context menu should be displayed and also note that mouse activity is in progress.

### LISTING 4.22: The MouseDown Event Handler

```
private void dgrdProjects_MouseDown(object sender,
MouseEventArgs e)
{
// If editing is in progress
if (txtEdit.Visible && e.Button == MouseButtons.Right )
{
// If the user tapped in the row header of the row
// being edited, display the Update/Cancel
// context menu to the user.
if (dgrdProjects.HitTest(e.X, e.Y).Type ==
DataGrid.HitTestType.RowHeader
&& dgrdProjects.HitTest(e.X, e.Y).Row ==
dgrdProjects.CurrentRowIndex )
{
cmenuEdit.Show(txtEdit, new Point(0, 0));
}
}
// When the user taps on a data cell or a row
// header, the current cell will change.
// Our CurrentCellChanged event will need to
// know that this was caused by a mouse tap,
// rather than by a tab or programmatically.
boolMouseDriven =
( (dgrdProjects.HitTest(e.X, e.Y).Type ==
DataGrid.HitTestType.Cell)
||
(dgrdProjects.HitTest(e.X, e.Y).Type ==
DataGrid.HitTestType.RowHeader) );
}
```

In the CurrentCellChanged event handler, shown in Listing 4.23, we decide whether to begin the editing process or to defer it until the ButtonUp event arrives.

### LISTING 4.23: The CurrentCellChanged Event Handler

```
private void dgrdProjects_CurrentCellChanged(object sender,
EventArgs e)
{
 // If this is a mouse-caused event, we must wait
 // for the Click and MouseUp events to complete
 // before displaying the edit TextBox. If not
 // caused by a mouse, we can display the edit TextBox
 // after this message has completed processing.
 if ( !boolMouseDriven )
 {
 boolDoEdit = true;
 }
 else
 {
 this.InitEdit();
 }
 boolMouseDriven = false;
}
```

In the MouseUp event handler, we begin the editing process, if needed:

```
private void dgrdProjects_MouseUp(object sender,
 MouseEventArgs e)
{
 // If editing has been requested, we need
 // to display textEdit to the user.
 if ( boolDoEdit )
 {
 this.InitEdit();
 }
}
```

In the event handlers related to the two methods we gave the user for committing and canceling the edit, we note whether commit or cancel was requested and then hide the edit TextBox control, which will result in the TextBox's Validating event being fired. Listing 4.24 shows the code.

### LISTING 4.24: The Context Menu's MenuItem_Click Event Handler

```
private void MenuItem_Click(object sender,
 EventArgs e)
{
 // Note which was requested.
 // Hide the edit TextBox.
 this.boolCancelUpdate = (sender == mitemCancel);
 textEdit.Visible = false;
}

private void textEdit_KeyUp(object sender,
 KeyEventArgs e)
{
// Check to see if the keystroke was enter or escape.
switch (e.KeyCode)
{
    case Keys.Enter:
        this.boolCancelUpdate = true;
        textEdit.Visible = false;
        break;
    case Keys.Escape:
        this.boolCancelUpdate = false;
        textEdit.Visible = false;
        break;
    default:
        break;
}
}
```

When the Validating event arrives, we check to see whether we should update or cancel and proceed accordingly:

```
private void textEdit_Validating(object sender,
    CancelEventArgs e)
{
    // To cancel or not to cancel,
    // that is the question.
    e.Cancel = boolCancelUpdate;
    boolCancelUpdate = false;
}
```

Because of what we did when handling the Validating event, the Validated event will fire only if the update should be done. Performing the update consists of saving the identity of the new CurrentCell object, updating the old CurrentCell, and restoring the new CurrentCell, as shown in Listing 4.25.

### LISTING 4.25: The TextBox Control's Validated Event Handler

```
private void textEdit_Validated(object sender,
    EventArgs e)
{
    // Do the update.
    // Two issues must be addressed here.  The cell
    // we need to update might no longer be
    // the CurrentCell; and modifying the contents of
    // a cell makes it the CurrentCell.  Therefore,
    // we need to save the identity of the CurrentCell
    // at the start, update the cell whose Identity
    // was saved during InitEdit, then restore the
    // identity of the currentCell.

    // Save the identity of the CurrentCell.
    DataGridCell CurrentCell = dgrdProjects.CurrentCell;

    // Move the contents of textEdit into the
    // "correct" CurrentCell.
    dgrdProjects[this.CurrentCell.RowNumber,
        this.CurrentCell.ColumnNumber] =
        textEdit.Text;

    // Restore the identity of the CurrentCell.
    dgrdProjects.CurrentCell = CurrentCell;
}
```

Our routine to initiate the editing process locates the edit TextBox control over the CurrentCell object, places the CurrentCell contents into the TextBox, highlights the text, gives it the focus, and notes the identity of the cell being edited. Listing 4.26 shows the code.

### LISTING 4.26: The Method for Initializing the Editing Process

```
internal void InitEdit()
{
    // Add the event handlers.
    textEdit.KeyUp += new KeyEventHandler(textEdit_KeyUp);
    textEdit.Validating +=
        new System.ComponentModel.CancelEventHandler
            (textEdit_Validating);
    textEdit.Validated +=
        new EventHandler(textEdit_Validated);

    // Position TextEdit for in-place editing.
    DataGridCell currCell = dgrdProjects.CurrentCell;
    textEdit.Bounds = dgrdProjects.GetCellBounds(
        currCell.RowNumber,
        currCell.ColumnNumber);
    textEdit.Text = dgrdProjects[currCell.RowNumber,
        currCell.ColumnNumber].
        ToString();

    textEdit.SelectAll();
    textEdit.Visible = true;
    textEdit.Focus();

    // Save the CurrentCell. We must save it because,
    // if the user terminates the edit by tapping on
    // a different cell, a new CurrentCell will be
    // assigned before we are finished with the old
    // one.
    this.CurrentCell = dgrdProjects.CurrentCell;
}

// Set the form's GUI state to "Editing."
boolDoEdit = false;
}
```

Finally, Listing 4.27 shows the routine to build the context menu.

### LISTING 4.27: The End of the Automatic In-Place Editing Program

```
private void InitContextMenu()
{
    // Add "Update" and "Cancel" entries
    // to the context menu.
    mitemUpdate.Text = "Update";
    mitemUpdate.Click += new EventHandler(MenuItem_Click);
    mitemCancel.Text = "Cancel";
    mitemCancel.Click += new EventHandler(MenuItem_Click);

    cmenuEdit.MenuItems.Clear();
    cmenuEdit.MenuItems.Add(mitemUpdate);
    cmenuEdit.MenuItems.Add(mitemCancel);
}
```

Figure 4.16 shows our application after the user tapped on the Name column of the third row, entered “A New Project,” and then tapped on the Name column of the first row.

![](img/2f1aa64dd495785f02701c4a6de4cd61_214_0.png)

### FIGURE 4.16: Moving to a New Cell

So, having made some good decisions about which events to handle and with an understanding of the cause and sequence of those events, we were able to overcome several challenges and provide an automated in-place editing application using a DataGrid control. We can only dream about how many fewer event handlers and how much less code we would have needed if the CurrentCellChanged event had been triggered by the mouse button's release, which, in turn, would have caused the CurrentCellChanged event to arrive after the Validated event.

The challenge of automated in-place editing is definitely the last challenge we are going to attempt in this chapter, for it completes our coverage of data binding, from complex data binding with ListBox and TextBox controls to simple data binding with any control to both methods of binding with the DataGrid control.

## 4.5 Conclusion

Data binding provides a consistent PME-oriented mechanism for staging information that has been retrieved from a database into standard data objects and then associating those objects with the controls used to present that data to the user. It is a bidirectional process, allowing the changes made within the controls to propagate back to the data objects. In Chapter 6 we will see how to complete the journey, moving the data between the data object and the database of choice.

Controls vary in their data-binding capability. All are capable of simple data binding through the Bindings collection derived from the Control base class. Additionally, the list-oriented controls, ListBox and ComboBox, can take advantage of complex binding through the DataSource property. The control developed specifically for binding to a data object, the DataGrid, is the most capable and the most complex; it provides for tabular displaying, styling, scrolling, and tracking of the current cell. It is the only .NET Compact Framework control written in managed code.
