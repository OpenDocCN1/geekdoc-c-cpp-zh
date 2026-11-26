# The GROUPFORMAT option

+   - is available only in the DATA step
+   - is useful when you define formats for grouped data
+   - enables the DATA step to process the same groups of data as a summary procedure or PROC REPORT.

When the GROUPFORMAT option is used, the data set must be sorted by the GROUPFORMAT variable or grouped by the formatted values of the GROUPFORMAT variable.

# Example

Suppose you want to create a summary report that includes the number of orders for each quarter in 2002. The data for the report is stored in the SAS data set Company.Orders.

# Table 23.4 SAS Data Set Company.Orders, First Five Observations

| Obs | Order_ID | Order_Type | Employee_ID | Customer_ID | Order_Date | Delivery_Date |
|---|---|---|---|---|---|---|
| 1 | 1230000033 | Internet Sale | 99999999 | 8818 | 01JAN1998 | 07JAN1998 |
| 2 | 1230000204 | Internet Sale | 99999999 | 47793 | 01JAN1998 | 04JAN1998 |
| 3 | 1230000268 | Internet Sale | 99999999 | 71727 | 01JAN1998 | 03JAN1998 |
| 4 | 1230000487 | Internet Sale | 99999999 | 74503 | 01JAN1998 | 04JAN1998 |
| 5 | 1230000494 | Internet Sale | 99999999 | 8610 | 01JAN1998 | 07JAN1998 |

By creating a format for the data and using the GROUPFORMAT and NOTSORTED options, you cause SAS to create the variables FIRST.Order_Date and LAST.Order_Date based on the formatted values, not the internal values. This groups the data without requiring the creation of a new variable.