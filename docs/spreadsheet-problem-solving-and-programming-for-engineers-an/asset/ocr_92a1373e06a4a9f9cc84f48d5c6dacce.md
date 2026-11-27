The first ensures that Sheet2 is activated and displayed, and the second causes a userform to appear.

The BeforeClose event handler causes its Sub to execute just before the workbook is closed. A more sophisticated, combined application of the Open and BeforeClose handlers is to activate a new menu tab on the Ribbon with groups and commands relevant to the application upon the Open event and then remove that when the BeforeClose event occurs.

It might be tempting to use the BeforeClose handler to remind the user to save the workbook before closing, but Excel already has this reminder built in, so that is not necessary. There is even a way to bypass the Excel reminder if absolutely necessary, but we do not advise this.

The NewSheet workbook event handler will execute whenever a sheet is added to the workbook. The handler code can make initial settings on the worksheet, such as placing a header, and adjusting column widths. Here is an example code:

```
Private Sub Workbook_NewSheet(ByVal Sh As Object)
If TypeName(Sh) = "Worksheet" Then
    Sh.Range("A1") = Now()
    Sh.Range("A1").NumberFormat = "dd-mm-yy"
End If
End Sub
```

This event handler places the current date in cell A1 and formats its display. The time is also included, but given the format, it is not displayed.

After the Workbook category, a next level of event relates to worksheets. By selecting a particular worksheet object in the Project Explorer, you can find the list of available events in the (Declarations) dropdown on the right of the code window. An example handler is worksheet_Change. The associated code is triggered whenever the contents or other aspects of the worksheet are changed by the user. A specific example is illustrated in Figure 12.19. The Target argument is provided in ByVal form, and the MsgBox command displays the Address property, indicating which cell was changed.

A more detailed worksheet event handler can be programmed to react only if certain cells or ranges of cells are changed. This is shown in Figure 12.20. In this case, the Target represents the cell on the spreadsheet where a change was made, and the CheckRange is the Range object that is set to a particular block of cells. The If statement is different from what we have seen so far. It uses the Intersect function to compare CheckRange with Target. This will evaluate to empty if there are no cells in common. When compared to Nothing that would then be True. If there are cells in common, it will evaluate to False. The logical Not operator reverses this, so the result will be True if the Target cell is part of the CheckRange cells. That causes the MsgBox command to execute.