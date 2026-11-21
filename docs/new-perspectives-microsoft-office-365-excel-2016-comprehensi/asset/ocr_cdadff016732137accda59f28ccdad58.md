# Figure 8-30 Specialty_Store lookup table for an exact match lookup

![](bbox=[0.16, 0.12, 0.88, 0.39])

The following formula uses the product category and the Specialty_Store table to determine the specialty store for the product:

```
=HLOOKUP(B2,Specialty_Store,2,FALSE)
```

In this formula, B2 is the cell that stores the product category in the Product Data worksheet. Specialty_Store is the defined name that references the lookup table, 2 specifies the row to find the specialty store, and FALSE indicates that this is an exact match lookup. You will enter this formula to identify the Specialty Store for each product in the ProductTbl table.

+   **To find an exact match in the Specialty_Store table using the HLOOKUP function:**
+   1. Go to the Product Data worksheet.
+   2. In cell E1, enter Specialty Store. The table expands to include the new column.
+   3. Make sure cell E2 is the active cell, and then click the Insert Function button next to the formula bar. The Insert Function dialog box opens.
+   4. Click the Or select a category arrow and click Lookup & Reference, if necessary, and then double-click HLOOKUP in the Select a function box. The Function Arguments dialog box opens.
+   5. If necessary, drag the Function Arguments dialog box below row 2 so you can see the column headers.
+   6. In the Lookup_value box, enter B2 and then press the Tab key. The lookup value is the product category, which is located in column B.
+   7. In the Table_array box, type the defined name Specialty_Store and then press the Tab key. Specialty_Store references the range B3:H4 in the Data Tables worksheet. If the defined name Specialty_Store was not defined, the table_array argument would be entered as 'Data Tables'!B3:H4, and you would need to change the range to absolute references (Data Tables'!$B$3:$H$4) so the formula would copy correctly to other cells.