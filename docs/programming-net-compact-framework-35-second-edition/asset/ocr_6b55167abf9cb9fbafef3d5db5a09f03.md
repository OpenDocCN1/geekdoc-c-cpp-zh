+   • If the user taps on a new cell while editing the current cell, the old cell being edited will be updated and the edit process will begin at the new cell.

> > **NOTE**
> > You cannot display a context menu as the result of a tap on the TextBox control because TextBox controls do not receive mouse messages.

To automate your in-place editing capability, you need to know which events to react to and the sequence in which those events occur. You also need to know that one of those events will occur in the wrong sequence. When the user taps on a data cell that is not the CurrentCell object, the following sequence occurs:

+   1. The MouseDown event is raised.
+   2. The DataGrid control's CurrentCell property is set to the new current cell.
+   3. The CurrentCellChanged event is raised.
+   4. The Click event is raised.
+   5. The MouseUp event is raised.

When you automate the presentation of the input control to the user, the correct event to react to is the CurrentCellChanged event. This tells you that the user has selected a new cell, which in turn tells you that you should display the input control for modifying the contents of the cell. This event sequence doesn't look like a problem, but it is. It is a problem because the CurrentCellChanged event is caused by the mouse coming down, not by the mouse coming up. This is different from most other generic mouse-driven events. For example, the Button.Click, ComboBox.SelectedIndexChanged, and TextBox.Validating events are triggered by the mouse coming up, thus assuring you that there will be no subsequent mouse-related activity after you handle the event. This is not the case with the DataGrid control's CurrentCellChanged event.

If the user taps on a cell and you respond to the resulting CurrentCellChanged event by displaying a TextBox control containing highlighted text, that text is not going to remain highlighted for long—the user is about to