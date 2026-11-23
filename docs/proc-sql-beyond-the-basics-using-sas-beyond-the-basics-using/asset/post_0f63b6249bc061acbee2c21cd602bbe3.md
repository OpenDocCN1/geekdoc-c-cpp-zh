
### SQL Code

```
PROC SQL DOUBLE NUMBER OUTOBS=1;
SELECT *
FROM PRODUCTS
WHERE PRODTYPE='Software';
RESET NODUPLE NONUMBER OUTOBS=MAX;
SELECT *
FROM PRODUCTS
WHERE PRODTYPE='Software';
QUIT;
```

### SAS Log Results

```
PROC SQL DOUBLE NUMBER OUTOBS=1;
SELECT *
FROM PRODUCTS
WHERE PRODTYPE='Software';
WARNING: Statement terminated early due to OUTOBS=1 option.
RESET NODUPLE NONUMBER OUTOBS=MAX;
SELECT *
FROM PRODUCTS
WHERE PRODTYPE='Software';
QUIT;
```

### Output Results

| Row | Product Number | Product Name | Manufacturer Number | Product Type | Product Cost |
| --- | --- | --- | --- | --- | --- |
| 1 | 5001 | Spreadsheet Software | 500 | Software | $299.00 |

| Product Number | Product Name | Manufacturer Number | Product Type | Product Cost |
| --- | --- | --- | --- | --- |
| 5001 | Spreadsheet Software | 500 | Software | $299.00 |
| 5002 | Database Software | 500 | Software | $399.00 |
| 5003 | Wordprocessor Software | 500 | Software | $299.00 |
| 5004 | Graphics Software | 500 | Software | $299.00 |

The next example shows an UPDATE query that reverses any updates that have been performed up to the point of an error using the UNDO_POLICY=REQUIRED (default value) option. (Note: Because this is the default value for this option, it could have been omitted.) A RESET statement of UNDO_POLICY=NONE is issued before the second update query to change the way updates are handled. The NONE option keeps any updates that have been made regardless of whether an error is detected. A warning message is displayed alerting you to the change in the way updates are handled.

### SQL Code

```
PROC SQL UNDO_POLICY=REQUIRED;
UPDATE PRODUCTS
SET PRODCOST = PRODCOST - (PRODCOST * 0.2)
WHERE UPCASE(PRODTYPE) = 'LAPTOP';
RESET UNDO_POLICY=NONE;
UPDATE PRODUCTS
SET PRODCOST = PRODCOST - (PRODCOST * 0.2)
WHERE UPCASE(PRODTYPE) = 'LAPTOP';
QUIT;
```

### SAS Log Results

```
PROC SQL UNDO_POLICY=REQUIRED;
UPDATE PRODUCTS
SET PRODCOST = PRODCOST - (PRODCOST * 0.2)
WHERE UPCASE(PRODTYPE) = 'LAPTOP';
NOTE: 1 row was updated in WORK.PRODUCTS.
RESET UNDO_POLICY=NONE;
UPDATE PRODUCTS
SET PRODCOST = PRODCOST - (PRODCOST * 0.2)
WHERE UPCASE(PRODTYPE) = 'LAPTOP';
WARNING: The SQL option UNDO_POLICY=REQUIRED is not in effect. If an error is detected when processing this UPDATE statement, that error will not cause the entire statement to fail.
NOTE: 1 row was updated in WORK.PRODUCTS.
QUIT;
```

## EXEC/NOEXEC Option

The EXEC/NOEXEC option checks all non-query statements such as CREATE TABLE or ALTER TABLE within the SQL procedure for syntax-related errors and displays any identified errors in the SAS log. The EXEC/NOEXEC option is similar to the VALIDATE statement in that it checks for syntax correctness without the execution of any input data. The only difference between the NOEXEC option and the VALIDATE statement is in the way they are specified. As was presented earlier, the VALIDATE statement is specified before each SELECT statement; the NOEXEC / EXEC option can be specified as a PROC SQL statement option or in a RESET statement.

To illustrate the troubleshooting and debugging process, the following non-query SQL code will be shown using the NOEXEC and EXEC options. The next example illustrates that the non-query CREATE TABLE statement is not to be executed after its syntax is checked for correctness. As a result of the NOEXEC option being specified, any syntax-related errors are automatically displayed in the SAS log.

### SQL Code

```
PROC SQL NOEXEC;
CREATE TABLE SOFTWARE_PRODUCTS
SELECT *
FROM PRODUCTS
WHERE PRODTYPE = 'Software';
```

As illustrated on the SAS log, a syntax error is found and the resulting error is displayed.

### SAS Log Results

```
PROC SQL NOEXEC;
CREATE TABLE SOFTWARE_PRODUCTS
SELECT *
----
73
ERROR 73-322: Expecting an AS.
From Products
WHERE PRODTYPE = 'Software';
```

In the next example, with the NOEXEC option still in effect, the AS keyword is specified with the CREATE TABLE statement, which corrects the syntax error that is displayed in the previous example.

### SQL Code

```
CREATE TABLE SOFTWARE_PRODUCTS AS
SELECT *
FROM PRODUCTS
WHERE PRODTYPE = 'Software';
```

As illustrated in the SAS log, no syntax errors were found, but because the NOEXEC option is still active the CREATE TABLE statement was not executed.

### SAS Log Results

```
PROC SQL NOEXEC;
CREATE TABLE SOFTWARE_PRODUCTS AS
SELECT *
FROM PRODUCTS
WHERE PRODTYPE = 'Software';
NOTE: Statement not executed due to NOEXEC option.
```

The next example illustrates changing the NOEXEC option to EXEC with a RESET statement, which results in error-free non-query code to execute.

### SQL Code

```
RESET EXEC;
CREATE TABLE SOFTWARE_PRODUCTS AS
SELECT *
FROM PRODUCTS
WHERE PRODTYPE = 'Software';
QUIT;
```

As illustrated in the SAS log, no syntax errors were found. And because the RESET statement was specified to change the NOEXEC option to EXEC, the CREATE TABLE statement executed.

### SAS Log Results

```
RESET EXEC;
CREATE TABLE SOFTWARE_PRODUCTS AS
SELECT *
FROM PRODUCTS
WHERE PRODTYPE = 'Software';
NOTE: Table WORK.SOFTWARE_PRODUCTS created, with 4 rows and 5 columns.
```

## ERRORSTOP/NOERRORSTOP Option

The ERRORSTOP option instructs SQL to stop executing statements and to continue to check syntax in noninteractive or batch sessions when an error is encountered. Conversely, the NOERRORSTOP option tells SQL to execute statements when an error is encountered and to continue checking syntax. The ERRORSTOP / NOERRORSTOP option can be specified as a PROC SQL statement option or in a RESET statement. The next example illustrates a CREATE TABLE statement being used incorrectly, and shows the SAS log results that are generated when the ERRORSTOP option is specified.

### SQL Code

```
PROC SQL ERRORSTOP;
CREATE TABLE SOFTWARE_PRODUCTS
SELECT *
FROM PRODUCTS
WHERE PRODTYPE = 'Software';
QUIT;
```

As illustrated in the SAS log, the ERRORSTOP option automatically stops executing the SQL statements and displays a SAS log error message when a syntax error is encountered.

### SAS Log Results

```
PROC SQL ERRORSTOP;
CREATE TABLE SOFTWARE_PRODUCTS
SELECT *
--------
72
ERROR 73-322: Expecting an AS.
FROM PRODUCTS
WHERE PRODTYPE = 'Software';
```

## OUTOBS= Option

The OUTOBS= option reduces the amount of query execution time by restricting the number of rows that PROC SQL sends as output to a designated output source. As with the INOBS= option, the OUTOBS= option is most often used for troubleshooting or debugging purposes where a small number of rows are needed in an output table. Controlling the number of rows that are sent as output with the OUTOBS= option is similar to setting the SAS System option OBS= (or the data set option OBS=). The following example creates an output table with five rows as designated by the OUTOBS= option. A SAS log warning message shows that the new table contains five rows.

### SQL Code

```
PROC SQL OUTOBS=5;
CREATE TABLE PRODUCTS_SAMPLE AS
SELECT *
FROM PRODUCTS;
QUIT;
```

### SAS Log Results

```
PROC SQL OUTOBS=5;
CREATE TABLE PRODUCTS_SAMPLE AS
SELECT *
FROM PRODUCTS;
WARNING: Statement terminated early due to OUTOBS=5 option.
NOTE: Table WORK.PRODUCTS_SAMPLE created, with 5 rows and 5 columns.
QUIT;
```

## PROMPT Option

The PROMPT option is issued during interactive sessions to prompt users to continue or stop processing when the limits of an INOBS=, LOOPS=, and/or OUTOBS= option are reached. If the PROMPT option is specified along with one or more of these options, a dialog box appears that indicates that the limits of the specified option have been reached, and asks whether to stop or continue processing. This prompting feature is a useful process for stepping through a running application.

The following example shows the PROMPT option being issued to initiate a dialogue between the SQL procedure session and the user. The PROMPT option specifies that the INOBS= option limit input processing to the first five rows in the PRODUCTS table. A dialog box automatically appears after five rows are read asking whether processing is to stop or continue. If processing is continued, another five rows are processed and, if additional rows are available for processing, another prompt dialog box appears. This dialogue process continues until all rows are processed or until the user halts processing.

### SQL Code

```
PROC SQL PROMPT INOBS=5;
SELECT *
FROM PRODUCTS;
QUIT;
```

### SAS Log Results

```
PROC SQL PROMPT INOBS=5;
SELECT *
FROM PRODUCTS;
WARNING: Only 5 records were read from WORK.PRODUCTS due to INOBS=5 option.
QUIT;
```

## Undocumented PROC SQL Options

This section lists several undocumented PROC SQL options. Although undocumented options can be freely explored and used, you should carefully consider the ramifications before using them. Because of unannounced changes, possible removal, or nonsupport in future releases, you should exercise care when using them through SQL procedure applications. However, undocumented options provide a wealth of opportunities for identifying and resolving coding problems. Table 9.5 presents several of these undocumented SQL procedure options for troubleshooting and debugging purposes.

### Table 9.5: Undocumented PROC SQL Options

| Option | Description |
| --- | --- |
| _AGGR | Displays a tree structure in the SAS log with a before-and-after summary. |
| _ASGN | Displays a tree structure in the SAS log that consists of resolved before-and-after names. |
| _DFR | Displays a before-and-after dataflow and subcall resolution in a tagged tree structure in the SAS log. |
| _PJD | Displays various table attributes including the number of observations (rows), the logical record length (lrecl), the number of restricted rows, and the size of the table in bytes. |
