# PrintDialog Control

# In Toolbox:

![](bbox=[0.44, 0.08, 0.59, 0.11])

# Below Form (Default Properties):

![](bbox=[0.44, 0.16, 0.59, 0.19])

The PrintDialog control allows the user to select which printer to use, choose page orientation, printed page range and number of copies. This is the same dialog box that appears in many Windows applications.

# PrintDialog Properties:

+   - **Name**: Gets or sets the name of the print dialog (I usually name this control dlgPrint).
+   - **AllowPrintToFile**: Gets or sets a value indicating whether the Print to file check box is enabled.
+   - **AllowSelection**: Gets or sets a value indicating whether the From...To... Page option button is enabled.
+   - **AllowSomePages**: Gets or sets a value indicating whether the Pages option button is enabled.
+   - **Document**: Gets or sets a value indicating the PrintDocument used to obtain PrinterSettings.
+   - **PrinterSettings**: Gets or sets the PrinterSettings the dialog box is to modify.
+   - **PrintToFile**: Gets or sets a value indicating whether the Print to file check box is checked

# PrintDialog Methods:

+   - **ShowDialog**: Displays the dialog box. Returned value indicates which button was clicked by user (OK or Cancel).

To use the PrintDialog control, we add it to our application the same as any control. It will appear in the tray below the form. Once added, we set a few properties. Then, we write code to make the dialog box appear when desired. The user then makes selections and closes the dialog box. At this point, we use the provided information for our tasks.

The ShowDialog method is used to display the PrintDialog control. For a control named dlgPrint, the appropriate code is: dlgPrint.ShowDialog();

And the displayed dialog box is: