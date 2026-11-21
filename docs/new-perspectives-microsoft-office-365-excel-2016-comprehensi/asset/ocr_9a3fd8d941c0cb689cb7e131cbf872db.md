# To add defined names to existing formulas in the receipt:

+   1. On the Formulas tab, in the Defined Names group, click the Define Name button arrow, and then click Apply Names. The Apply Names dialog box opens. See Figure 7-13.

# Figure 7-13 Apply Names dialog box

![](bbox=[0.305, 0.225, 0.735, 0.405])

You want to select only the names you need for the existing formulas with cell references.

+   2. If any name is selected in the Apply names list, click that name to deselect it.
+   3. In the Apply names list, click Address, City_State_Zip, and Guardian. The three names you use to apply to the formulas are selected.
+   4. Make sure that the Use row and column names check box is unchecked. If you leave this checked, the formula will contain too many characters and return an error.
+   5. Click the OK button. The three selected names are applied to the formulas.
+   6. Click cell B27 and verify that the formula changed to =Guardian.
+   7. Click cell B28 and verify that the formula changed to =Address.
+   8. Click cell B29 and verify that the formula changed to =City_State_Zip. The formulas now use the defined names in the files.

TIP
You can also select a cell that contains a formula, click the Use in Formula button in the Defined Names group, click the name to replace the cell reference, and then press the Enter key.

Stephen wants to store the following items in the Registration Data worksheet—guardian, telephone, youth name, activity, grade, and shirt size. Displaying this data in the Transfer Area enables you to copy and paste all of these items to the Registration Data worksheet at once. You’ll enter formulas to display the appropriate items in this section of the worksheet.