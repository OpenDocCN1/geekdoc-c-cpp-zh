also the primary key in a composite index, PROC SQL will use the composite index in processing a query that references that column.

You can create multiple indexes on the same table, but you must use a separate CREATE INDEX statement for each index that you want to create.

# Example: Creating a Simple Index

The following PROC SQL step uses the CREATE INDEX statement to create a simple, unique index that is based on the column EmpID in the temporary table Work.Payrollmaster. (Work.Payrollmaster is a duplicate of the table Sasuser.Payrollmaster.)

```
proc sql;
   create unique index EmpID
     on work.payrollmaster(EmpID);
```

The specified index name (EmpID) must be the same as the name of the key column.

When this step is submitted, the SAS log displays the following message.

# Table 6.2 SAS Log

NOTE: Simple index EmpID has been defined.

# Example: Creating a Composite, Unique Index

The following PROC SQL step uses the CREATE INDEX statement to create the composite, unique index daily on the columns FlightNumber and Date:

```
proc sql;
   create unique index daily
     on work.marchflights(flightnumber,date);
```

When this step is submitted, the SAS log displays the following message.

# Table 6.3 SAS Log

NOTE: Composite index daily has been defined.

Note: The note in the SAS log displays the index name exactly as you specified it. In this example, the index name daily was specified in lowercase. In the previous example, the index name EmpID was specified in mixed case. However, the use of uppercase and lowercase for index names is not significant because SAS recognizes index names regardless of how they are formatted in code.

If the set of key columns FlightNumber and Date had duplicate values, the index would not be created. Instead, the SAS log would display a message like the following.

# Table 6.4 SAS Log

ERROR: Duplicate values not allowed on index daily for file MARCHFLIGHTS.