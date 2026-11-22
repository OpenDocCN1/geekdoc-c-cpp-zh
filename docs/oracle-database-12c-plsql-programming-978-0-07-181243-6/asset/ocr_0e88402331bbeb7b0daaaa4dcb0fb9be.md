between named segments are possible and don't throw an error. If you're new to regular expressions in the Oracle database, please check the regular expression primer in Appendix E. With the SQL*Plus formatting, it displays something like the following:

| Table Name | Column Name | Segment Name | Segment Type | Segment Bytes |
| :--- | :--- | :--- | :--- | :--- |
| PLSQ | ITEM_BLOB | SYS_IL0000074435C00007$ | LOBINDEX | 65,536 |
| PLSQ | ITEM_BLOB | SYS_IL0000074435C00007$ | LOBSEGMENT | 2,097,152 |
| PLSQ | ITEM_DESC | SYS_IL0000074435C00006$ | LOBINDEX | 65,536 |
| PLSQ | ITEM_DESC | SYS_IL0000074435C00006$ | LOBSEGMENT | 720,896 |

This isn't a preferred solution, but it's the only solution when someone forgot to label the LOB storage clause correctly. You can avoid it by always naming the LOB storage area with the STORE AS clause when you create the table.

The following demonstrates the syntax to create a virtual column that concatenates strings:

```
SQL> CREATE TABLE employee
 2   ( employee_id  NUMBER
 3   , first_name   VARCHAR2(20)
 4   , last_name    VARCHAR2(20)
 5   , full_name    VARCHAR2(40) AS (first_name || ' ' || last_name));
```

Line 5 is the virtual column. Instead of a column data type, two columns are joined together with white space in between.

The next example demonstrates a virtual column that uses math operations against values in other columns:

```
SQL> CREATE TABLE salary
 2   ( salary_id   NUMBER
 3   , salary      NUMBER(15,2) CONSTRAINT nn_salary_01 NOT NULL
 4   , bonus       NUMBER(15,2)
 5   , compensation NUMBER(15,2) AS (salary + bonus));
```

Line 5 in this example shows you how to use a math operation in a virtual column. Virtual columns are marked in the data catalog. You can display the virtual_column in the CDB_, DBA_ ALL_, or USER_TAB_COLS view or the USER_TAB_COLUMNS view to see if a column is virtual. Any column that has a 'YES' entry is a virtual column. The formula for the virtual column is in the data_default column of the same view.

# Invisible Columns

Oracle Database 12c provides the ability to create invisible columns. Columns are visible by default and are shown when you describe a table, but when you define an invisible column, the DESCRIBE command can't display it. A SELECT statement with an * (asterisk) for all