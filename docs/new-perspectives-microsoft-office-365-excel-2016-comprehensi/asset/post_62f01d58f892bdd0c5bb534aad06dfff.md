
## Figure 8-17 Additional example of nested IF functions

Purpose: To determine the fee for a driver's license

Logic Scenario: Driver's license fee varies by age Below 16 “Too Young” 16-45 $30 46-60 $25 61 and older $20

Formula: Nested IF functions =IF(B1<16, "Too Young", IF(B1<=45,30, IF(B1<=60,25,20)))

Data: cell B1 stores the driver's age

## Example:

| Data | Condition1 | Condition2 | Condition3 | Results |
| :--- | :--- | :--- | :--- | :--- |
| Cell B1 | B1<16 | B1<=45 | B1<=60 | (fee) |
| 15 | True | Not evaluated | Not evaluated | Too Young |
| 25 | False | True | Not evaluated | 30 |
| 55 | False | False | True | 25 |
| 65 | False | False | False | 20 |

You need to use nested IF functions to determine MBHC employee bonus amounts. MBHC pays employee bonuses based on each employee's years of service. MBHC has three bonus amounts. Employees who have been at the company for 10 or more years will receive a bonus of $500. Employees who have been at the company for 5 years to less than 10 years will receive $250. Employees who have been at the company less than 5 years will receive $100. In this case, you need to nest IF functions to calculate the different series of outcomes for the employee bonuses. Vanessa created the flowchart shown in Figure 8-18 to illustrate the logic for determining bonus awards. She used different colors to indicate each IF function. The flowchart shows that if an employee's years of service is >=10, the bonus amount equals $500 and the IF function (shown in green) is finished. If the employee's years of service is >=5, then the second IF function (shown in blue) is evaluated. If the employee's years of service is >=5, then the bonus amount equals $250 and the IF function is finished. All other employees (years of service is less than 5 years) will receive a bonus of $100.

## Figure 8-18 Flowchart of nested IF functions to determine the bonus amount

![](img/bfb362756a85d7209eea121a5a434438_520_0.png)

The following formula converts Vanessa's flowchart into a formula with nested IF functions:

```
=IF([Years of Service]>=10,500,IF([Years of Service]>=5,250,100))
```

The first IF function (shown in green) tests whether the value in the Years of Service is greater than or equal to 10. If this condition ([Years of Service]>=10) is true, the formula returns 500 in the Bonus cell. If this condition is false (the Years of Service is < 10), the second IF function (shown in blue) is evaluated. The second IF function tests whether the value in the Years of Service cell is greater than or equal to 5. If this condition ([Years of Service]>=5) is true, the formula returns 250 in the Bonus cell. If this condition is false (the value in the Years of Service cell is less than 5), the formula returns 100 in the Bonus cell.

## Problem Solving: Finding and Fixing Errors in Formulas

If formulas in a worksheet are returning errors or not working as expected, you need to find and fix the problems. Two common categories of formula errors in Excel are syntax errors and logic errors. A syntax error is an error in a statement that violates the rules of Excel. A syntax error might occur due to unmatched parentheses or a required argument that is omitted in a function. Logic errors occur in formulas that work but return an incorrect result. Logic errors are often detected by the user because the results seem out of line. A logic error could occur because the formula uses the wrong calculation, the formula references the wrong cell, or the formula uses faulty reasoning, leading to incorrect results. Some problem-solving approaches can help resolve these types of errors. First, examine the formulas in worksheet cells instead of the results by pressing the Ctrl+` keys to display the formulas in each cell. Or, you can use the Formula Auditing tools on the Formulas tab to visually identify and trace cells used in a formula. This can help you locate and fix inaccurate cell references and faulty logic. By carefully evaluating formulas and fixing any problems, you help to ensure that a worksheet is error-free and returns accurate results.

Vanessa wants the EmployeeTbl table to include a column that contains a formula to calculate the bonus amount. Vanessa stored the three bonus amounts (100, 250, and 500) in the Data Tables worksheet cells B17, B18, and B19. You will reference these cells in the formula to calculate the employee bonus. This approach enables you to quickly update the calculated bonus amounts in the Data Tables worksheet without having to edit the bonus formula.

## To enter nested IFs to calculate employee bonuses:

- 1. If you took a break at the end of the previous session, make sure the MBHC Data workbook is open and the Employee Data worksheet is active.
- 2. In cell N1, enter Bonus Amount as the column header. The Excel table expands to include the new column, and cell N2 is the active cell.
- 3. Make sure cell N2 is the active cell, and then click the Insert Function button fx next to the formula bar. The Insert Function dialog box opens.
- 4. Click IF in the Select a function box, and then click the OK button. The Function Arguments dialog box opens.
- 5. In the Logical_test box, type [Years of Service]>=10 and then press the Tab key to enter the logical test using a structured reference. This logical test evaluates whether the employee’s years of service is greater than or equal to 10. The FALSE values to the right of the Logical_test box indicate that the years of service for the first few employees is not greater than or equal to 10.

  Trouble? If the value to the right of the Logical_test box is Invalid, you probably mistyped the logical test. Select the text in the Logical_test box, and then repeat Step 5, typing the logical test exactly as shown, being sure to use square brackets around the structured reference.
- 6. In the Value_if_true box, type 'Data Tables'!$B$19 and then press the Tab key. The value to the right of the Value_if_true argument box is 500, which is the value in cell B19 of the Data Tables worksheet. This argument specifies that if the logical test is true (the years of service is greater than or equal to 10), display the value stored in cell B19 of the Data Tables worksheet (500 bonus amount). The absolute reference ensures that the formula in each row will refer to cell B19 of the Data Tables worksheet, which contains the bonus amount. Note that values that change, such as the Bonus Amount, are stored in a separate worksheet.
- 7. In the Value_if_false box, type IF([Years of Service]>=5,'Data Tables'!$B$18,'Data Tables'!$B$17) and then press the Tab key. This argument is a nested IF function that specifies if the logical condition is true (years of service are greater than or equal to 5), display the value stored in cell B18 of the Data Tables worksheet (250 bonus amount); otherwise, display the value stored in cell B17 of the Data Tables worksheet (100 bonus amount). Again, you used absolute references to ensure that the formula will always refer to cell B18 and cell B17 of the Data Tables worksheet. The values to the right of the Value_if_false box indicate the bonus amounts for the employees in the first few rows. See Figure 8-19.

> TIP
> If you type a formula directly in a cell, the available structured references appear after you type the opening bracket. Double-click the structured reference to add it to the formula, and then type the closing bracket.

## Figure 8-19 Function Arguments dialog box with a nested IF

![](img/bfb362756a85d7209eea121a5a434438_522_0.png)

- 8. Click the **OK** button. The formula =IF([Years of Service]>=10,Data Tables!$B$19,IF([Years of Service]>=5,'Data Tables'!$B$18,'Data Tables'!$B$17)) appears in the formula bar, and the value 100 appears in cell N2 because this employee has 3.5 years of service. The bonus formula is automatically copied to all other rows in the Bonus Amount column. The references to cells B19, B18, and B17 in the Data Tables worksheet are absolute references and do not change from cell to cell in the Bonus Amount column.
- 9. Select the Bonus values, and then format the selected range using the Accounting format with no decimal places.
- 10. Select cell **N2** to deselect the column. See Figure 8-20.

## Figure 8-20 Nested IF function calculating the employee bonus amounts

![](img/bfb362756a85d7209eea121a5a434438_522_1.png)

The Bonus Amount column shows the bonuses for each employee.
