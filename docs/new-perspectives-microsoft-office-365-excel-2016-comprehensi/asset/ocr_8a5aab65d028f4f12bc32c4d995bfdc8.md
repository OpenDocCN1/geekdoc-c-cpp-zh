To calculate eligibility of each part-time employee, you need to use the AND function with the IF function. You use the AND function shown in the following formula as the logical test to evaluate whether each employee in the EmployeeTbl table fulfills the eligibility requirements:

```
=AND (I2="PT", E2>=2)
```

This formula tests whether the value in cell I2 (the job status for the first employee) is equal to PT (an abbreviation for part time), and whether the value in cell E2 (the years of service for the first employee) is greater than or equal to 2 (indicating two or more years of employment at MBHC). When an employee is a part-time employee (I2="PT") and has worked two or more years at MBHC (E2>=2), the AND function returns the value TRUE; otherwise, the AND function returns the value FALSE. Figure 8-7 shows the result returned by the AND function for four different sets of employee values for job status and years of service.

# Figure 8-7 AND function results for comp day eligibility

**Purpose:** To determine eligibility for comp days

**Logic Scenario:** A part-time employee is eligible for comp days if the employee has part-time (PT) job status and has two or more years of service.

**Formula:** AND formula with two conditions =AND(I2="PT",E2>=2)

**Data:** cell I2 stores Job Status cell E2 stores Years of Service

**Example:**

| Data | | Condition1 | Condition2 | Results |
|---|---|---|---|---|
| Cell I2 | Cell E2 | I2="PT" | E2>=2 | (Comp Day?) |
| FT | 2.5 | False | True | False |
| FT | 1.5 | False | False | False |
| PT | 2.5 | True | True | True |
| PT | 1.5 | True | False | False |

The AND function shows only whether an employee is eligible for comp days. To determine whether an employee is eligible to display “Yes” in column L, you nest this AND function within an IF function. Functions are nested when the results of one function are used as the argument of another function. In the following formula, the AND function (shown in red) is nested within the IF function and is used as the logical test that determines whether the employee is eligible for comp days:

```
=IF (AND (I2="PT", E2>=2), "Yes", " ")
```

If the employee is eligible, the AND function returns the logical value TRUE and the IF function places “Yes” in column L. If the AND function returns the logical value FALSE, the IF function displays nothing in the cell.

You’ll insert a new column in the EmployeeTbl table, and then enter the formula to determine whether the employee is qualified for comp days.