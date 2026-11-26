
then 1.25
else 1
end;

PROC SQL updates each specified subset of rows differently, according to the corresponding WHEN-THEN (or ELSE) clause.

## How PROC SQL Updates Rows Based on a CASE Expression

When you specify a CASE expression, PROC SQL updates each row as follows:

- 1. In the CASE expression, PROC SQL finds the WHEN-THEN clause that contains a condition that the row matches.
- 2. The CASE expression returns the result from the matching WHEN-THEN clause to the SET clause. The returned value completes the expression in the SET clause.
- 3. The SET clause uses the completed expression to update the value of the specified column in the current row.

The use of the CASE expression is efficient because of the way PROC SQL processes the WHEN-THEN clauses. The WHEN-THEN clauses in the CASE expression are evaluated sequentially. When a matching case is found, the THEN expression is evaluated and set, and the remaining WHEN cases are not considered.

## How the Case Operand Works

In the next few sections, you will learn about the use of the CASE expression in the UPDATE statement, without and with the optional case operand:

```
CASE <case-operand>
```

## Updating Rows by Using the CASE Expression without a Case Operand

Here is an example of an UPDATE statement that uses the CASE expression for conditional processing. This example shows the form of the CASE expression that does not include the optional case operand.

### Example

Suppose a company is considering giving raises to all of its employees, with a different percentage for each employee level:

- level-1 employees get a 5% raise
- level-2 employees get a 10% raise
- level-3 employees get a 15% raise.

First, you create the temporary table Work.Payrollmaster3, which is a copy of Sasuser.Payrollmaster, the table containing the employee salary data. The first 10 rows of Work.Payrollmaster3 are shown below.

| DateOfBirth | DateOfHire | EmpID | Gender | JobCode | Salary |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 16SEP1958 | 07JUN1985 | 1919 | M | TA2 | $48,126 |
| 19OCT1962 | 12AUG1988 | 1653 | F | ME2 | $49,151 |
| 08NOV1965 | 19OCT1988 | 1400 | M | ME1 | $41,677 |
| 04SEP1963 | 01AUG1988 | 1350 | F | FA3 | $46,040 |
| 16DEC1948 | 21NOV1983 | 1401 | M | TA3 | $54,351 |
| 29APR1952 | 11JUN1978 | 1499 | M | ME3 | $60,235 |
| 09JUN1960 | 04OCT1988 | 1101 | M | SCP | $26,212 |
| 03APR1959 | 14FEB1979 | 1333 | M | PT2 | $124,048 |
| 20JAN1961 | 05DEC1988 | 1402 | M | TA2 | $45,661 |
| 26DEC1966 | 09OCT1987 | 1479 | F | TA3 | $54,299 |

Next, you create a PROC SQL step that updates rows by using an UPDATE statement that contains a SET clause and a CASE expression:

```
proc sql;
update work.payrollmaster3
set salary=salary*
case
when substr(jobcode,3,1)='1'
then 1.05
when substr(jobcode,3,1)='2'
then 1.10
when substr(jobcode,3,1)='3'
then 1.15
else 1.08
end;
```

In this example, the CASE expression contains three WHEN clauses, one for each subset of rows (level-1, level-2, and level-3 employees), followed by an ELSE clause to handle any rows that do not meet the expected conditions.

The first 10 rows of Work.Payrollmaster3, after the rows have been updated, are shown below.

| DateOfBirth | DateOfHire | EmpID | Gender | JobCode | Salary |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 16SEP1958 | 07JUN1985 | 1919 | M | TA2 | $52,939 |
| 19OCT1962 | 12AUG1988 | 1653 | F | ME2 | $54,066 |
| 08NOV1965 | 19OCT1988 | 1400 | M | ME1 | $43,761 |
| 04SEP1963 | 01AUG1988 | 1350 | F | FA3 | $52,946 |
| 16DEC1948 | 21NOV1983 | 1401 | M | TA3 | $62,504 |
| 29APR1952 | 11JUN1978 | 1499 | M | ME3 | $69,270 |
| 09JUN1960 | 04OCT1988 | 1101 | M | SCP | $28,309 |
| 03APR1959 | 14FEB1979 | 1333 | M | PT2 | $136,453 |
| 20JAN1961 | 05DEC1988 | 1402 | M | TA2 | $50,227 |
| 26DEC1966 | 09OCT1987 | 1479 | F | TA3 | $62,444 |

By comparing the values of Salary in the original and updated versions of Work.Payrollmaster3 (as shown above), you can see how the values have changed according to the job level indicated in the JobCode.

## Updating Rows by Using the CASE Expression with a Case Operand

If the expression in the SET clause uses an equals (=) comparison operator, you might use the optional case operand in the CASE expression. Consider PROC SQL step that was shown in the preceding example, and see how the CASE expression in the UPDATE statement can be rewritten by using the alternate syntax.

### Example

In the following PROC SQL step, which was shown earlier, the CASE expression contains three WHEN-THEN clauses. These clauses contain similar expressions, each of which specifies the same SUBSTR function:

```
proc sql;
update work.payrollmaster_new2
set salary=salary*
case
when substr(jobcode,3,1)='1'
then 1.05
when substr(jobcode,3,1)='2'
then 1.10
when substr(jobcode,3,1)='3'
then 1.15
else 1.08
end;
```

Because the expression in this SET clause uses an equals (=) operator, you can restructure the CASE expression for more efficient processing. In the alternate syntax, the repeated SUBSTR function is removed from each WHEN-THEN clause and is placed after the keyword CASE, as an operand:

```
proc sql;
update work.payrollmaster_new2
set salary=salary*
case substr(jobcode,3,1)
when '1'
then 1.05
when '2'
then 1.10
when '3'
then 1.15
else 1.08
end;
```

Using the alternate syntax, the SUBSTR function is evaluated only once, so this PROC SQL step is more efficient than the original version.

> Note: You might use the case operand syntax only if the SET clause expression uses the equals (=) comparison operator.

## Using the CASE Expression in the SELECT Statement

You can use the CASE expression in three different PROC SQL statements: UPDATE, INSERT, and SELECT. In the SELECT statement, you can use the CASE expression within a new column definition to specify different values for different subsets of rows.

### Example

Suppose you want to generate an output report that displays employee names, job codes, and job levels. Your PROC SQL query selects LastName and FirstName from Sasuser.Staffmaster, and JobCode from Sasuser.Payrollmaster. The SELECT statement must define JobLevel as a new column, because it does not exist as a separate column in either table.

You want to assign the values of JobLevel, based on the number at the end of each jobcode. (The number at the end of each JobCode value is expected to be 1, 2, or 3.) To create JobLevel, you can use the case operand form of the CASE expression to specify the three possible conditions (plus an ELSE condition, just in case).

The PROC SQL query is shown below:

```
proc sql outobs=10;
select lastname, firstname, jobcode,
case substr(jobcode,1,1)
when '1'
then 'junior'
when '2'
then 'intermediate'
when '3'
then 'senior'
else 'none'
end as JobLevel
from sasuser.payrollmaster,
sasuser.staffmaster
where staffmaster.empid=
payrollmaster.empid;
```

| Lastname | Firstname | JobCode | JobLevel |
|---|---|---|---|
| ADAMS | GERALD | TA2 | intermediate |
| ALEXANDER | SUSAN | ME2 | intermediate |
| APPLE | TROY | ME1 | junior |
| ARTHUR | BARBARA | FA3 | senior |
| AVERY | JERRY | TA3 | senior |
| BAREFOOT | JOSEPH | ME3 | senior |
| BAUCOM | WALTER | SCP | none |
| BLAR | JUSTIN | PT2 | intermediate |
| BLALOCK | RALPH | TA2 | intermediate |
| BOSTIC | MARIE | TA3 | senior |

The SELECT clause uses the CASE expression to assign a value of junior, intermediate, senior, or none to each row in the new JobLevel column.

## Deleting Rows in a Table

### Overview

To delete some or all of the rows in a table, use the DELETE statement. When the statement is successfully executed, the SAS log shows a message that indicates the number of rows that have been deleted.

General form, DELETE statement for deleting rows in a table:

```
DELETE FROM table-name
<WHEREexpression>;
```

- table-name specifies the name of the table in which rows will be deleted.
- WHERE is optionally used to specify an expression that subsets the rows to be deleted.

> **CAUTION:** If you want to delete only a subset of rows in the table, you must specify a WHERE clause or all rows in the table will be deleted.

> **Note:** You can also use the DELETE statement to delete rows in a table that underlies a PROC SQL view. For more information about referencing a PROC SQL view in a DELETE statement, see “Creating and Managing Views Using PROC SQL” on page 260.
