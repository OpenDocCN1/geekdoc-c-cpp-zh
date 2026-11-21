8. Unlock the input cells in the Input worksheet so that a user can enter data only in the range B2:B9.

9. Protect the Documentation, Data, and Data Tables worksheets so that the user cannot enter data. Do not use a password. The Input worksheet will remain unprotected.

10. Add the Developer tab to the ribbon.

11. Save the workbook so that you can return to Step 12 and rerecord the macros if you have trouble.

12. Create a macro named TransferData with Ctrl+t as the shortcut key. Store the macro in the current workbook. Type Created 12/1/2017. Copy values in the transfer area of the Input worksheet to the Data worksheet. as the description. Record the following steps to create the TransferData macro:
a. Go to the Data worksheet, and turn off the worksheet protection.
b. Make the Input worksheet the active worksheet.
c. Select the transfer area, and then copy it to the Clipboard.
d. Go to the Data worksheet, select cell A1, and then go to the last row with values. (Hint: Press the Ctrl+down arrow keys.)
e. On the Developer tab, turn on Use Relative References.
f. Move down one row.
g. Turn off Use Relative References.
h. Paste the contents the Clipboard to the Data worksheet using the Values option.
i. Go to cell A1.
j. Turn on the worksheet protection.
k. Go to the Input worksheet, and then make cell B2 the active cell.

13. Create a macro named ClearInput with Ctrl+i as the shortcut key. Store the macro in the current workbook. Type Created 12/1/2017. Clear the values in the input area, range B2:B9, of the Input worksheet. in the macro description. Record the following steps to create the ClearInput macro:
a. In the Input worksheet, select the range B2:B9.
b. Delete the data from the selected cells.
c. Make cell B2 the active cell.

14. Test the macros using the shortcut keys you assigned to each of them. The Transfer Area will show zeros after the ClearInput macro has been run.

15. In the Input worksheet, create a macro button for each macro to the right of the Vintage Poster Input form. Enter labels that describe the corresponding macro. Protect the Input worksheet. Do not use a password.

16. Remove the Developer tab from the ribbon.

17. Re-enter the data from Step 6, and then test the macro buttons.

18. Save your workbook as Vintage Posters with Macros, a macro-enabled workbook, and then close the workbook.