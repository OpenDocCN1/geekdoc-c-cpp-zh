```
Private Sub workbook_sheetActivate(ByVal sh As object)
End Sub
```

```
Private Sub workbook_sheetActivate(ByVal sh As object)
MsgBox TypeName(sh) & vbCrLf & sh.Name
End Sub
```

![](bbox=[0.13, 0.3, 0.75, 0.51])

FIGURE 12.17 Example workbook event handler: SheetActivate.

Another event handler example has a two-way argument instead of the ByVal type. This is shown in Figure 12.18. In this case, the workbook_BeforePrint handler will execute automatically whenever, in the spreadsheet environment, we attempt a print action. The Cancel argument is True/False type, and its value can be transmitted by the Sub. This is called a by-reference, or ByRef, argument and is the default when ByVal is not specified. If the user clicks the No button on the message box, this print action is canceled; otherwise, it proceeds.

To complete this section, we will now review several event handlers that are most frequently encountered in application development. The first is the workbook_open handler that we showed above. This is commonly used to start up a user interface for spreadsheet applications that are developed for others to use. Other purposes include

+   - displaying a message using the MsgBox command
+   - opening other supplementary workbooks
+   - activating a particular worksheet
+   - checking that initial conditions are satisfied