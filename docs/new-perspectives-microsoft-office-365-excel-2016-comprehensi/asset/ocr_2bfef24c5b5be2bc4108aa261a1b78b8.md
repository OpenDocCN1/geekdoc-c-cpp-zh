+   13. Create a macro named **CateringCounts** with the **Ctrl+n** shortcut key and an appropriate macro description that performs the following actions:
+   * Select the Catering worksheet.
+   * Filter the PivotTable to show only breakfast and lunch events.
+   * Export the PivotTable to a PDF named **Catering Counts** in the location specified by your instructor.
+   * Remove the filters from the PivotTable to show all events.
+   * In the Reservation Input worksheet, make cell B2 the active cell.

+   14. Test the CateringCounts macro using the shortcut key. If the macro doesn't work, close the workbook without saving your changes, reopen the workbook, and record the macro again.

+   15. Create a button below the Transfer Data button on the Reservation Input worksheet, and then assign the CateringCounts macro to the button. Change the default label to a more descriptive one. (Hint: Remove cell protection while creating the macro button, and then reapply cell protection.)

+   16. Run the CateringCounts and ClearInput macros to test the buttons. Revise the macros, if necessary.

+   17. Remove the Developer tab from the ribbon.

+   18. Save the workbook as **Final Frontier School with Macros**, a macro-enabled workbook, and then close the workbook.

# Case Problem 3

Data File needed for this Case Problem: Chairs.xlsx

The Chair Guy During the long winters at Castle Rock Lake, Wisconsin, Alexander Wilson handcrafts wooden Adirondack chairs. In the spring and summer, he sells this stock at local craft fairs and specialty stores. Alexander wants to create an order form to enter and print customer orders. He also wants to save the basic sales information (chair name, style, wood, and color) so he can analyze the chair sales. Alexander started a workbook to enter information about his customer orders. He asks you to finish it by incorporating input validation, cell protection, and macros to help ensure that the collected information is accurate. Complete the following:

+   1. Open the Chairs workbook located in the Excel 7 > Case3 folder included with your Data Files, and then save the workbook as **Chair Orders** in the location specified by your instructor.
+   2. In the Documentation worksheet, enter your name and the date, and then review all of the worksheets in the workbook.
+   3. In the Order Form worksheet, create appropriate defined names for each cell in the range A5:B13.
+   4. Create the following validation rules:
+      a. Style (cell B10): The list of styles is in the range E2:E8. Enter an appropriate input message and error alert.
+      b. Wood (cell B11): The list of woods is in the range E11:E12. Enter an appropriate input message and error alert.
+      c. Color (cell B12): The list of colors is in the range G2:G12 Enter an appropriate input message and error alert.
+   5. Test the validation rules for cells you created in the range B10:B12, making corrections as needed.
+   6. Create the following input messages:
+      a. Customer contact information (range B5:B8): Prompt the user to enter the customer contact information, such as name, address, city, state, Zip, and telephone number or email address.
+      b. Chair Name (cell B9): Prompt the user to name the chair.
+   7. In cell B13, create a comment that explains the pricing for chairs. All pine chairs are $100 and oak chairs are $150.
+   8. In cell B13, enter a formula to compute the pricing based on the wood selected in cell B11. (Hint: You will need to use the IF function for this formula.)