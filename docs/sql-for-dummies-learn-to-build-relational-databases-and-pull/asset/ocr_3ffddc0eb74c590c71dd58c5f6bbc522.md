Under normal circumstances, you would need to do a great deal of testing to figure out what is wrong with that INSERT. But you can find out what you need to know by using GET DIAGNOSTICS as follows:

```
DECLARE ConstNameVarCHAR(18) ;
GET DIAGNOSTICS EXCEPTION 1
ConstNameVar = CONSTRAINT_NAME ;
```

Assuming that SQLSTATE is '23000', this GET DIAGNOSTICS sets
ConstNameVar to 'EmpPK', 'EmpSal', 'DeptEmp', or 'DeptBudget'.
Notice that, in practice, you also want to obtain the CONSTRAINT_SCHEMA
and CONSTRAINT_CATALOG to uniquely identify the constraint given by
CONSTRAINT_NAME.

# Adding constraints to an existing table

This use of GET DIAGNOSTICS — determining which of several constraints
has been violated — is particularly important in the case where ALTER TABLE
is used to add constraints that didn't exist when you wrote the program:

```
ALTER TABLE EMPLOYEE
ADD CONSTRAINT SalLimitCHECK(Salary < 200000) ;
```

Now if you insert data into EMPLOYEE or update the Salary column of
EMPLOYEE, you get an SQLSTATE of '23000' if Salary exceeds $200,000.
You can program your INSERT statement so that, if you get an SQLSTATE of
'23000' and you don't recognize the particular constraint name that GET
diagnostics returns, you can display a helpful message, such as Invalid
INSERT: Violated constraint SalLimit.

# Interpreting the information
returned by SQLSTATE

CONNECTION_NAME and ENVIRONMENT_NAME identify the connection and
environment to which you are connected at the time the SQL statement is
executed.

If the report deals with a table operation, CATALOG_NAME, SCHEMA_NAME,
and TABLE_NAME identify the table. COLUMN_NAME identifies the column
within the table that caused the report to be made. If the situation involves a
cursor, CURSOR_NAME gives its name.

Sometimes a DBMS produces a string of natural language text to explain a
condition. The MESSAGE_TEXT item is for this kind of information. The con-
tents of this item depend on the implementation; the SQL standard doesn't