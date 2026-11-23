# SQL Code

```
RESET EXEC;
CREATE TABLE SOFTWARE_PRODUCTS AS
SELECT *
FROM PRODUCTS
WHERE PRODTYPE = 'Software';
QUIT;
```

As illustrated in the SAS log, no syntax errors were found. And because the RESET statement was specified to change the NOEXEC option to EXEC, the CREATE TABLE statement executed.

# SAS Log Results

```
RESET EXEC;
CREATE TABLE SOFTWARE_PRODUCTS AS
SELECT *
FROM PRODUCTS
WHERE PRODTYPE = 'Software';
NOTE: Table WORK.SOFTWARE_PRODUCTS created, with 4 rows and 5 columns.
```

# ERRORSTOP/NOERRORSTOP Option

The ERRORSTOP option instructs SQL to stop executing statements and to continue to check syntax in noninteractive or batch sessions when an error is encountered. Conversely, the NOERRORSTOP option tells SQL to execute statements when an error is encountered and to continue checking syntax. The ERRORSTOP / NOERRORSTOP option can be specified as a PROC SQL statement option or in a RESET statement. The next example illustrates a CREATE TABLE statement being used incorrectly, and shows the SAS log results that are generated when the ERRORSTOP option is specified.

# SQL Code

```
PROC SQL ERRORSTOP;
CREATE TABLE SOFTWARE_PRODUCTS
SELECT *
FROM PRODUCTS
WHERE PRODTYPE = 'Software';
QUIT;
```

As illustrated in the SAS log, the ERRORSTOP option automatically stops executing the SQL statements and displays a SAS log error message when a syntax error is encountered.