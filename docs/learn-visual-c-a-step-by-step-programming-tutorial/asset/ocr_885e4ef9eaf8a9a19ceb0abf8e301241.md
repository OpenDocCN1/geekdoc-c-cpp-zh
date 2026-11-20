the choices that appear in "Files of type" box.

**FilterIndex**
Gets or sets the index of the filter currently selected in the file dialog box.

**InitialDirectory**
Gets or sets the initial directory displayed by the file dialog box.

**Title**
Gets or sets the file dialog box title.

# OpenFileDialog Methods:

**ShowDialog**
Displays the dialog box. Returned value indicates which button was clicked by user (OK or Cancel).

To use the **OpenFileDialog** control, we add it to our application the same as any control. Since OpenFileDialog control has no immediate user interface (you control when it appears), the control does not appear on the form at design time. Such Visual C# controls (the **Timer** control seen briefly back in Chapter 1 was a similar control) appear in a ‘tray’ below the form in the IDE Design window. Once added, we set a few properties. Then, we write code to make the dialog box appear when desired. The user then makes selections and closes the dialog box. At this point, we use the provided information for our tasks.

The **ShowDialog** method is used to display the **OpenFileDialog** control. For a control named `dlgOpen`, the appropriate code is: `rtnValue = dlgOpen.ShowDialog();`

And the displayed dialog box is similar to:

![](bbox=[0.03, 0.51, 0.65, 0.78])

The user selects a file using the dialog control (or types a name in the **File name** box). The file type is selected form the **Files of type** box (values here set with the **Filter** property). Once selected, the **Open** button is clicked. **Cancel** can be clicked to cancel the open operation. The **ShowDialog** method returns (in `rtnValue` in the above example code) the clicked button. It returns **DialogResult.OK** if Open is clicked and returns **DialogResult.Cancel** if Cancel is clicked. The nice thing about this control is that it can validate the file name before it is returned to the application. The **FileName** property contains the complete path to the selected file.