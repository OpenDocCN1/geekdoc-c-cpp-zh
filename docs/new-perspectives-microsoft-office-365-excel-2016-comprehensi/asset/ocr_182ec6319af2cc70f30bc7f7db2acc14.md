The OR function only determines which raise an employee is eligible for. It does not calculate the amount of the salary increase. To determine the amount of the salary increase, the OR function must be nested within an IF function. In the formula

```
=IF(OR(B2="Bonham",H2="Graham"),J2*0.035,J2*0.025)
```

the logical test of the IF function uses the OR function (shown in red) to determine whether an employee is either working in the Bonham store or working in the Graham store. If the OR function returns a TRUE value, the IF function multiplies the Current Salary by 3.5 percent. If the OR function returns a FALSE value, the IF function multiplies the Current Salary by 2.5 percent.

# Using Structured References to Create Formulas in Excel Tables

When you create a formula that references all or parts of an Excel table, you can replace the specific cell or range address with a structured reference, the actual table name, or a column header. This makes the formula easier to create and understand. The default Excel table name is Table1, Table2, and so forth until you enter a more descriptive table name, as Vanessa did for the EmployeeTbl table. Column headers provide a description of the data entered in each column. Structured references make it easier to create formulas that use portions or all of an Excel table because the names or headers are usually simpler to identify than cell addresses. For example, in the EmployeeTbl table, the table name EmployeeTbl refers to the range A2:L101, which is the range of data in the table excluding the header row and the Total row. When you want to reference an entire column of data in a table, you create a column qualifier, which has the syntax

```
Tablename[qualifier]
```

where Tablename is the name entered in the Table Name box in the Properties group on the Table Tools Design tab, and qualifier is the column header enclosed in square brackets. For example, the following structured reference the Current Salary data in the range J2:J101 of the EmployeeTbl table (excluding the column header and total row, if any):

```
EmployeeTbl[Current Salary]
```

You can use structured references in formulas. The following formula adds the Current Salary data in the range J2:J101 of the EmployeeTbl table; in this case, [Current Salary] is the column qualifier:

=SUM(EmployeeTbl[Current Salary])

When you create a calculated column you can use structured references in the formula. A formula that includes a structured reference can be fully qualified or unqualified. In a fully qualified structured reference, the table name precedes the column qualifier. In an unqualified structured reference, only the column qualifier (column header enclosed in square brackets) appears in the reference.

If you are creating a calculated column or formula within an Excel table, you can use either the fully qualified structured reference or the unqualified structured reference in the formula. If you use a structured reference outside the table or in another worksheet to reference an Excel table or portion of the table, you must use a fully qualified reference.

You'll use structured references to calculate the salary increases for MBHC Employees.