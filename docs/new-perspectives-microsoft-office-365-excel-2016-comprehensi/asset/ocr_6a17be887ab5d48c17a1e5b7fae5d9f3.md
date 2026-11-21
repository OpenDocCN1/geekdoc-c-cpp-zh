# To record the TransferData macro:

+   1. Click the Record Macro button on the status bar to open the Record Macro dialog box, type TransferData in the Macro name box, type t in the Shortcut key box, store the macro in this workbook, type Created 12/1/2017. Copy values in the Transfer Area in the Receipt worksheet to the Registration Data worksheet. in the Description box, and then click the OK button. The macro recorder is on.
+   2. Go to the Registration Data worksheet.
+   3. Click the Review tab on the ribbon, and then click the Unprotect Sheet button in the Changes group to turn off protection.
+   4. Go to the Receipt worksheet, and then select the range A40:F40 in the Transfer Area.
+   5. Click the Home tab on the ribbon, and then click the Copy button in the Clipboard group.
+   6. Click the Registration Data sheet tab, click cell A1, and then press the Ctrl+↓ keys to go to the last row with values.
+   7. Click the Developer tab on the ribbon.
+   8. In the Code group, click the Use Relative References button. Relative references ensure that the receipt data being transferred is inserted in the next blank row (in this case, row 3) and not always in row 3 in the Registration Data worksheet.
+   9. Press the ↓ key to move to the first blank cell in the worksheet.
+   10. On the Developer tab, in the Code group, click the Use Relative References button. The Use Relative References button is toggled off.
+   11. On the ribbon, click the Home tab.
+   12. In the Clipboard group, click the Paste button arrow, and then click the Values button in the Paste Values section. This option pastes the values rather than the formulas from the Transfer Area. Trouble? If #REF! appears in row 3 of the Registration Data worksheet, you clicked the Paste button instead of the Paste Values button. Stop the macro recorder. Delete the macro, and begin recording the macro again.
+   13. Click cell A1, and then click the Review tab on the ribbon.
+   14. In the Changes group, click the Protect Sheet button. The Protect Sheet dialog box opens.
+   15. In the Protect Sheet dialog box, click the OK button.
+   16. Click the Receipt sheet tab, and then click cell B3.
+   17. Click the Stop Recording button on the status bar. The macro recorder turns off, and the button changes to the Record Macro button.

> **TIP**
> You can also turn off the macro recorder by clicking the Stop Recording button in the Code group on the Developer tab.

You have completed recording the TransferData macro. Next, you’ll test whether it works. Stephen has a new registration to add to the worksheet. You’ll enter this data as you test the TransferData macro.