You will use Excel's auditing tools to trace the #NAME? error values in the Balance Sheet worksheet back to their source or sources, and then correct the errors.

# To trace the error in the Balance Sheet worksheet:

+   1. Go to the Balance Sheet worksheet, and then click cell F9. You'll start tracing the error from this cell.
+   2. On the ribbon, click the Formulas tab.
+   3. In the Formula Auditing group, click the Error Checking button arrow, and then click Trace Error. A tracer arrow is attached to cell F9. See Figure 9-32.

# Figure 9-32 Error value being traced

![](bbox=[0.1, 0.3, 0.92, 0.55])

The tracer arrow provides a visual clue to the source of the error. A blue tracer arrow indicates that no error has been received or passed. A red tracer arrow indicates that an error has been received from the precedent cell or passed to the dependent cell. In this case, a red tracer arrow points from cell F6 to cell F9, indicating that cell F6 is the source of the error in cell F9. However, cell F6 also has a precedent cell. A black dashed tracer arrow points from a worksheet icon indicating that the precedent cell for the value in cell F6 is in another worksheet in the workbook. You'll follow the tracer arrow to that sheet.

# To continue tracing the error to its source:

+   1. Double-click the tracer arrow that connects the worksheet icon to cell F6. The Go To dialog box opens, listing a reference to cell F23 in the Cash Flow worksheet.
+   2. In the Go To box, click the reference to cell F23, and then click the OK button. Cell F23 in the Cash Flow worksheet is now the active cell. Notice that the #NAME? error appears throughout this group, too.
+   3. On the Formulas tab, in the Formula Auditing group, click the Error Checking button arrow, and then click Trace Error to trace the source of the error in cell F23.