rows returned by a SELECT statement or query (regardless of whether you lock rows with the FOR UPDATE clause).

The following example demonstrates the %ROWCOUNT cursor attribute by using a single-row implicit cursor based on the DUAL pseudo table:

```
SQL> DECLARE
2   lv_number NUMBER;
3  BEGIN
4   SELECT 1 INTO lv_number
5   FROM dual;
6   dbms_output.put_line('Selected ['||SQL%ROWCOUNT||']');
7  END;
8  /
```

The reserved word SQL before the %ROWCOUNT cursor attribute on line 6 stands for any implicit cursor. PL/SQL manages implicit cursors and limits your access to their attributes. Table 5-6 lists the available implicit cursor attributes.

There are five types of implicit cursors. One is an implicit bulk collection cursor, which is covered in the “Bulk Statements” section later in the chapter. The other four implicit cursors are the subject of this section. The first two that are covered are single-row and multiple-row implicit cursors that use a SELECT or DML statement, and the final two are static and dynamic implicit cursors in FOR loops.

# Single-Row Implicit Cursors

The SELECT-INTO statement is present in all implicit cursors that query data outside of a loop. It works only when a single row is returned by a SELECT statement. You can select a column or list of columns in the SELECT clause and assign the column(s) to individual variables or collectively to a record data type.

The prototype for a single-row implicit cursor minus standard SQL WHERE, HAVING, GROUP BY, and ORDER BY clauses is

```
SELECT column [, column [, ... ]] INTO variable [, variable [, ... ]] FROM
table_name;
```

| Attribute | Description |
| :--- | :--- |
| %FOUND | Returns TRUE only when a DML statement has changed a row. |
| %ISOPEN | Always returns FALSE for any implicit cursor. |
| %NOTFOUND | Returns TRUE when a DML statement fails to change a row. |
| %ROWCOUNT | Returns the number of rows changed by a DML statement or the number of rows returned by a SELECT INTO statement. |

TABLE 5-6. Implicit Cursor Attributes