# SAS Log Results

```
PROC IMPORT FILE='PURCHASES.CSV'
    OUT=PURCHASES
    DBMS=CSV
    REPLACE;
RUN;

NOTE: 57 rows were imported into WORK.PURCHASES.
```

SAS can also access and read Excel spreadsheet files with a LIBNAME statement. This allows worksheet files in an Excel file to be processed in much the same way as SAS data sets are processed in a SAS library. The general syntax for the LIBNAME statement using the EXCEL engine follows:

```
LIBNAME libref EXCEL 'spreadsheet-file-name.XLS';
```

The libref is the library reference just as if you would use with a SAS data library. EXCEL is the name of the engine to use. The spreadsheet-file-name refers to the Excel file to use. The next example illustrates assigning the Excel LIBNAME engine to perform a bulk-load insert of the PURCHASES spreadsheet file into the PURCHASES table with the SQL procedure. Note: A separate SAS/ACCESS software for PC files license is required to use the Excel libname engine.

# SQL Code

```
LIBNAME MYEXCEL EXCEL 'PURCHASES.XLS';

PROC SQL;
    INSERT INTO PURCHASES
        SELECT *
        FROM MYEXCEL.PURCHASES;

QUIT;
```

The SAS log shows that 57 rows of data were inserted into the WORK.PURCHASES table from the PURCHASES spreadsheet using the Excel LIBNAME engine.

# SAS Log Results

```
LIBNAME MYEXCEL EXCEL 'PURCHASES.XLS';

PROC SQL;
    INSERT INTO PURCHASES
        SELECT *
        FROM MYEXCEL.PURCHASES;

NOTE: 57 rows were inserted into WORK.PURCHASES.

QUIT;
```