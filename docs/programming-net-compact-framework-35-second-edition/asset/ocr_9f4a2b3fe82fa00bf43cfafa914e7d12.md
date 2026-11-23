```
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

# LISTING 4.24: The Context Menu's MenuItem_Click Event Handler

```
private void MenuItem_Click(object sender,
 EventArgs e)
{
 // Note which was requested.
 // Hide the edit TextBox.
 this.boolCancelUpdate = (sender == mitemCancel);
 textEdit.Visible = false;
}
```

```
private void textEdit_KeyUp(object sender,
 KeyEventArgs e)
{
```