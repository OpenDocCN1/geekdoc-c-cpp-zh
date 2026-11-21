+   6. Click the **arrow** button to the right of cell B6, and then click **G5**. The Grade is entered correctly as fifth grade.
+   7. In cell B7, type M and then press the **Enter** key. An error alert does not appear because M for medium is a valid entry.
+   8. In cell B7, type SM for small and then press the **Enter** key. The Invalid Shirt Size message appears.
+   9. Click the **Cancel** button, click the **arrow** button to the right of cell B7, and then click **S** in the validation list. The Shirt Size cell is entered as S for small.
+   10. Select cell **B8**, click the **arrow** button to the right of cell B8, and then click **Yes** for Rockport Resident.

> **TIP**
> If you click the Retry button in the error alert dialog box, you must press the Esc key to return to the original cell value.

The validation rules that you entered for cells B3 through B8 work as intended.

# Using the Circle Invalid Data Command

Validation rules come into play only during data entry. If you add validation rules to a workbook that already contains data with erroneous values, Excel does not determine if any existing data is invalid.

To ensure the entire workbook contains valid data, you need to also verify any data previously entered in the workbook. You can use the Circle Invalid Data command to find and mark cells that contain invalid data. Red circles appear around any data that does not meet the validation criteria, making it simple to scan a worksheet for errors. After you display the data in a cell, the circle disappears.

To display circles around invalid data, perform the following steps:

+   1. Apply validation rules to an existing cell range, a worksheet, or a workbook.
+   2. On the Data tab, in the Data Tools group, click the Data Validation button arrow, and then click Circle Invalid Data. Red circles appear around cells that contain invalid data.
+   3. To remove the circle from a single cell, enter valid data in the cell.
+   4. To hide all circles, on the Data tab, in the Data Tools group, click the Data Validation button arrow, and then click Clear Validation Circles.

To ensure an error-free workbook, you should use the Circle Invalid Data command to verify data entered before you set up the validation criteria or to verify data in a workbook you inherited from someone else, such as a coworker.

# Protecting a Worksheet and a Workbook

Another way to minimize data-entry errors is to limit access to certain parts of the workbook. Worksheet protection prevents users from changing cell contents, such as editing formulas in a worksheet. Workbook protection also prevents users from changing the workbook’s association, such as inserting or deleting worksheets in the workbook. You can even keep users from viewing the formulas used in the workbook.

Stephen wants to protect the contents of the Receipt and Registration Data workbooks. He wants volunteers to have access to only the range B3:B12 in the Receipt worksheet, where new receipt data is entered. He also wants to prevent volunteers from editing the contents of any cells in the Registration Data worksheet.