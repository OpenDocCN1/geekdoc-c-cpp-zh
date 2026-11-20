![](bbox=[0.01, 0.01, 0.65, 0.3])

Click OK to close this box.

The top of my form now looks like this:

![](bbox=[0.3, 0.42, 0.68, 0.5])

Notice the separator ‘button.’

+   3. Lastly, add this code to the tlbNoteEditor Click event (handles the Click event for each toolbar button). Each toolbar button replicates an existing menu item, so the code is simply a ‘click’ on the corresponding menu option (using the PerformClick method): private void tlbNoteEditor_Click(object sender, EventArgs e) {

```
ToolStripButton toolButton = (ToolStripButton) sender; if
(toolButton.Name.Equals("tlbNew"))
{
    mnuFileNew.PerformClick();
}
else if (toolButton.Name.Equals("tlbOpen"))
{
    mnuFileOpen.PerformClick();
}
else if (toolButton.Name.Equals("tlbSave "))
{
    mnuFileSave.PerformClick();
}
```