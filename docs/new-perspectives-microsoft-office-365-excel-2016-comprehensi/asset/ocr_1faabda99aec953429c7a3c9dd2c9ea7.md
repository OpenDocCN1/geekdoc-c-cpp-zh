# Figure 8-3 Function Arguments dialog box for the IF function

![](bbox=[0.32, 0.14, 0.8, 0.32])

function arguments applied to the employee in the current row of the table

+   7. Click the OK button. The formula =IF(MONTH(F2)="Data Tables"!$E$16, "Yes","") appears in the formula bar, and Yes appears in cell K2 because the condition is true. The formula is automatically copied to all cells in column K of the table. See Figure 8-4.

# Figure 8-4 Birthday Month column added to the EmployeeTbl table

![](bbox=[0.05, 0.45, 0.88, 0.68])

# Using the AND Function

The IF function evaluates a single condition. However, you often need to test two or more conditions and determine whether _all_ conditions are true. You can do this with the AND function. The AND function is a logical function that returns the value TRUE if all of the logical conditions are true and returns the value FALSE if any or all of the logical conditions are false. The syntax of the AND function is

```
AND(logical1,[logical2],...)
```

where logical1 and logical2 are conditions that can be either true or false. If all of the logical conditions are true, the AND function returns the logical value TRUE; otherwise, the function returns the logical value FALSE. You can include up to 255 logical conditions in an AND function. However, keep in mind that _all_ of the logical conditions listed in the AND function must be true for the AND function to return a TRUE value.