

{ // if this is a mouse-caused event, we must wait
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
this.boolCancelUpdate = (sender == mItemCancel);
this.Edit.Visible = false;
}
private void TextEdit_KeyUp(object sender,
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

### LISTING 4.25: The Text Box Control's Validated Event Handler

```
private void textEdit_Validated(object sender,
    EventArgs e)
{
    // Do the update.

    // Two issues must be addressed here. The cell
    // we need to update might no longer be
    // the CurrentCell, and modifying the contents of
    // a cell makes it the CurrentCell. Therefore,
    // we need to save the identity of the CurrentCell
    // at the start, update the cell whose identity
    // was saved during InitEdit, then restore the
    // identity of the CurrentCell.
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

    // Position textEdit for in-place editing.
    DataGridCell cellCurr = dgrdProjects.CurrentCell;
    textEdit.Bounds = dgrdProjects.GetCellBounds(
    cellCurr.RowNumber,
    cellCurr.ColumnNumber);
    textEdit.Text = dgrdProjects[cellCurr.RowNumber,
    cellCurr.ColumnNumber].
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

![](img/bf92d391bea708e23aaa0fb3cdafba5b_215_0.png)

FIGURE 4.16: Moving to a New Cell

So, having made some good decisions about which events to handle and with an understanding of the cause and sequence of those events, we were able to overcome several challenges and provide an automated in-place editing application using a DataGrid control. We can only dream about how many fewer event handlers and how much less code we would have needed if the CurrentCellChanged event had been triggered by the mouse button's release, which, in turn, would have caused the CurrentCellChanged event to arrive after the Validated event.

The challenge of automated in-place editing is definitely the last challenge we are going to attempt in this chapter, for it completes our coverage of data binding, from complex data binding with ListBox and TextBox controls to simple data binding with any control to both methods of binding with the DataGrid control.

## 4.5 Conclusion

Data binding provides a consistent PME-oriented mechanism for staging information that has been retrieved from a database into standard data objects and then associating those objects with the controls used to present that data to the user. It is a bidirectional process, allowing the changes made within the controls to propagate back to the data objects. In Chapter 6 we will see how to complete the journey, moving the data between the data object and the database of choice.

Controls vary in their data-binding capability. All are capable of simple data binding through the Bindings collection derived from the Control base class. Additionally, the list-oriented controls, ListBox and ComboBox, can take advantage of complex binding through the DataSource property. The control developed specifically for binding to a data object, the DataGrid, is the most capable and the most complex; it provides for tabular displaying, styling, scrolling, and tracking of the current cell. It is the only .NET Compact Framework control written in managed code.

## 5 Storage

In this chapter, we examine the .NET Compact Framework's capabilities for accessing local storage, concentrating on file I/O and registry access.

### 5.1 Smart-Device Data Storage

STORAGE IS AN AREA where Windows CE-powered devices and desktop systems differ significantly. The differences are unseen at the API level, and indeed a common set of APIs—both native and managed—work in both environments. To see the differences, you need to dig down below the level of the programming interfaces.

One difference involves the storage media. Desktop systems rely on rotating disk drives for storage, while Windows Mobile stores data in semiconductor-based storage devices. Among the benefits are performance and durability. Semiconductors allow faster data access times when compared to rotating media. Semiconductor memory is also more shock resistant compared to a rotating hard drive.

The form of semiconductors used for storage has changed over time. Prior to Windows Mobile 5.0, volatile RAM was used for the file system and system registry. Starting with Windows Mobile 5.0, nonvolatile forms of semiconductors, including NAND flash memory, have become the standard for Windows Mobile storage.

Another difference from desktop operating systems is the available file systems. On Windows Vista, NTFS is the standard file system with some support for various forms of the FAT file system for storage cards. With Windows Mobile, a transaction-safe version of the FAT file system, known as Transaction-Safe File System (TFAT), is the type used for the main file system.

