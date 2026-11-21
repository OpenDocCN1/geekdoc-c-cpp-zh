
## To sum employee salaries in the Bonham, Bowie, Garland, and Graham stores using the SUMIF function:

- 1. Select cell C3, and then click the Insert Function button next to the formula bar. The Insert Function dialog box opens.
- 2. Click the Or select a category arrow, and then click Math & Trig.
- 3. In the Select a function box, double-click SUMIF. The Function Arguments dialog box opens.
- 4. In the Range box, type EmployeeTbl[Store] to specify the range of data to filter, and then press the Tab key. The range EmployeeTbl[Store] is a structured reference that refers to all data values in the Store column in the EmployeeTbl table (the range H2:H101).
- 5. In the Criteria box, type A3 and then press the Tab key. Cell A3 in this worksheet contains “Bonham” (shown to the right of the Criteria box), which is the criterion Excel will use to determine which employee records to sum.
- 6. In the Sum_range box, type EmployeeTbl[Current Salary] to indicate that the Current Salary column in the EmployeeTbl table contains the data to sum in the filtered rows. The values to the right of the Sum_range box are the amounts in the filtered Current Salary column. See Figure 8-42.

## Figure 8-42 Function Arguments dialog box for the SUMIF function

![](img/bfb362756a85d7209eea121a5a434438_551_0.png)

- 7. Click the OK button. Cell C3 is active. The formula =SUMIF(EmployeeTbl[Store],A3,EmployeeTbl[Current Salary]) appears in the formula bar and $1,490,304 appears in cell C3, indicating the total annual salaries paid to Bonham employees.

Trouble? If invalid appears in the cell or an error message appears, you probably mistyped some part of the formula. Review the SUMIF formula you entered, and make sure it matches the formula =SUMIF(EmployeeTbl[Store],A3,EmployeeTbl[Current Salary]).

- 8. Copy the SUMIF formula in cell C3 to the range C4:C6. The total Current Salary for employees working in Bowie is $1,076,702, Garland is $1,106,314, and Graham is $3,580,464.

## Using the AVERAGEIF Function

The AVERAGEIF function is similar to the SUMIF function. You use the AVERAGEIF function to calculate the average of values in a range that meet criteria you specify. The syntax of the AVERAGEIF function is

```
AVERAGEIF(range,criteria,average_range)
```

where range is the range of cells you want to filter before calculating the average, criteria is the condition used to filter the range, and average_range is the range of cells to average. The average_range argument is optional; if you omit it, Excel will average the values specified in the range argument.

Vanessa also wants to compare the average salaries paid to employees in Bonham, Bowie, Garland, and Graham. Store is recorded in column H of the Employee Data worksheet, and the current salary data is stored in column J. The formulas to calculate this value are:

### Range references

```
=AVERAGEIF('Employee Data'!H2:H101,"Bonham",'Employee Data'!J2:J101)
```

### Fully qualified structured references

```
=AVERAGEIF(EmployeeTbl[Store],"Bonham",EmployeeTbl[Current Salary])
```

Both of these formulas state that the current salary of any employee whose store is Bonham will be included in the average. You will enter the formula into the Employee Analysis worksheet using the AVERAGEIF function with structured references.

## To average employee salaries in Bonham, Bowie, Garland and Graham using the AVERAGEIF function:

- 1. Select cell D3, and then click the Insert Function button [fx] next to the formula bar. The Insert Function dialog box opens.
- 2. Click the Or select a category arrow, and then click Statistical.
- 3. In the Select a function box, double-click AVERAGEIF. The Function Arguments dialog box opens.
- 4. In the Range box, type the structured reference EmployeeTbl[Store] to specify the range of data to filter, and then press the Tab key. The range EmployeeTbl[Store] is a structured reference that refers to all data values in the Store column in the EmployeeTbl table (the range H2:H101).
- 5. In the Criteria box, type A3 and then press the Tab key. Cell A3 in this worksheet contains “Bonham” (shown to the right of the Criteria box), which is the criterion Excel will use to determine which employee records to average.
- 6. In the Average_range box, type EmployeeTbl[Current Salary] to indicate that the Current Salary column in the EmployeeTbl table contains the data to average in the filtered rows. See Figure 8-43.

## Figure 8-43 Function Arguments dialog box for the AVERAGEIF function

reference to values in the Store column using a structured reference

criterion to determine how to filter the employee records

total average salary for the Bonham employees

data to average in the filtered records

- 7. Click the OK button. Cell D3 remains active. The formula =AVERAGEIF(EmployeeTbl[Store],A3,EmployeeTbl[Current Salary]) appears in the formula bar and $87,665 appears in cell D3, indicating the average current salary paid to Bonham employees.

- 8. Copy the formula in cell D3 to cell D4:D6. MBHC pays an average of $87,665 to employees working in Bonham, $82,823 in Bowie, $50,287 in Garland, and $74,593 in Graham. See Figure 8-44.

## Figure 8-44 Completed Location Analysis report

completed AVERAGEIF function

| Location | Total Employees | Total Salary | Average Salary |
|---|---|---|---|
| Bonham | 17 | $1,490,304 | $87,665 |
| Bowie | 13 | $1,076,702 | $82,823 |
| Garland | 22 | $1,106,314 | $50,287 |
| Graham | 48 | $3,580,464 | $74,593 |

average salary of employees at the Bonham store

As Vanessa enters new employees or edits the location or current salary values of current employees, the values in the Employee Analysis worksheet will be automatically updated because the formulas reference the EmployeeTbl table.

## Using the TRANSPOSE Function

The TRANSPOSE function is used to change the orientation of a range—that is, return a vertical range of cells as a horizontal range, or vice versa. The TRANSPOSE function has the syntax

```
TRANSPOSE(array)
```

where array is the range you want to convert from row data to column data (or vice versa). To use the TRANSPOSE function, complete the following steps:

- 1. Select the range where you want to place the transposed data. Be sure to select the opposite number of rows and columns as the original data. For example, if the range has five rows and three columns, you would select a range that has three rows and five columns.
- 2. In the first cell of the selected range, type =TRANSPOSE( to begin the function.
- 3. Type the range reference of the original range of data.
- 4. Type ) to complete the function.
- 5. Press the Ctrl+Shift+Enter keys to enter the function. (Note that pressing only the Enter key would create incorrect formula results.) Excel places curly brackets { } around the array formula and enters the formula in every cell of the selected range.

Keep in mind that the TRANSPOSE function only copies the data from the cells in the initial range. Any formatting applied to the original range must be reapplied to the new range. However, any changes made to the data in the original range are automatically made to the data in the transposed range. To delete the transposed range, select the entire range, and then press the Delete key.

Vanessa recently hired a new employee, and she asks you to add the new record to the Excel table.

## To add a record to the EmployeeTbl table:

- 1. Go to the Employee Data worksheet, and then select cell A102. You will enter the new employee record in this row.
- 2. In the appropriate cells in the range A102:K102, enter 3400 for Emp ID, Joplin for Last Name, Jodi for the First Name, 4/1/2016 for Hire Date, 11/15/1970 for Birth Date, Garland for Store, PT for Job Status, and 23000 for Current Salary.
- 3. Select cell A103. The new employee record is added to the EmployeeTbl table, and all values in the calculated columns are automatically updated.
- 4. Go to the Employee Analysis worksheet, and then select cell B5, if necessary. The Employee Analysis report has been updated to reflect the new employee. The number of employees in Garland is 23, the total salary is $1,129,314, and the average salary is $49,101. See Figure 8-45.
