The only code needed for this printing demonstration is placed within the handler for this button. The code hides the button, determines whether or not the Landscape check box is checked, and uses the Power Packs PrintForm control to Print Preview the document. Once this is completed, the Print Me button is made visible again:

```
Private Sub ButtonPrintForm_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles ButtonPrintForm.Click
    ' Hide the print button since you don't want to see it in the output.
    ButtonPrintForm.Visible = False
    ' Set the printing to landscape mode by default
    PrintForm1.PrinterSettings.DefaultPageSettings.Landscape = CheckBox2.Checked
    ' Update the print action to Print Preview as instead of wasting paper
    ' we see what the output would look like if sent to a printer.
    PrintForm1.PrintAction = Printing.PrintAction.PrintToPreview
    ' Execute the print logic.
    PrintForm1.Print(Me, _
    PrintForm.PrintOption.ClientAreaOnly)
    ' Print the print button
    ' Restore the print button
    ButtonPrintForm.Visible = True
End Sub
```

Code snippet from Form1

The code shows how you can reference the PrinterSettings property, which contains the page settings to change details regarding how the page is printed. The PrintAction defines what the control should do. There are three options: print to the default/selected printer, print to a file, or use the Print Preview window. In this case, displaying the results (print preview) is the most useful option.

The next line is all you need by default to print the current window. Note that this control doesn't call the form to determine what is visible on the form. Instead, it essentially captures the current screenshot of the form for printing.

The current code uses the ClientAreaOnly option, which you are encouraged to test. If you open and resize this project so that it is fairly wide, and print in profile mode, you'll see the control truncates the printed image (see Figure B-6).

![](bbox=[0.14, 0.58, 0.73, 0.93])

FIGURE B-6