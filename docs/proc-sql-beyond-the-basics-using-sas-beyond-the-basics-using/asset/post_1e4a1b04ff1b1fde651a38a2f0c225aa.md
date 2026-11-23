
## SAS Log Results

```
PROC SQL;
INSERT INTO SOFTWARE_PRODUCTS
(PRODNUM, PRODNAME, PRODTYPE, PRODCOST)
SELECT PRODNUM, PRODNAME, PRODTYPE, PRODCOST
FROM PRODUCTS
WHERE PRODTYPE IN ('Software') AND
PRODCOST > 300;
NOTE: 1 row was inserted into WORK.SOFTWARE_PRODUCTS.
NOTE: QUIT;
PROCEDURE SQL used:
real time 0.07 seconds
cpu time 0.01 seconds
```

The inserted row of data from the previous INSERT INTO statement is added to the end of the SOFTWARE_PRODUCTS table.

|   | Product Number | Product Name | Product Type | Product Cost |
|---|---|---|---|---|
| 1 | 5001 | Spreadsheet Software | Software | $299.00 |
| 2 | 5002 | Database Software | Software | $399.00 |
| 3 | 5003 | Wordprocessor Software | Software | $299.00 |
| 4 | 5004 | Graphics Software | Software | $299.00 |
| 5 | 5002 | Database Software | Software | $399.00 |

## Bulk Loading Data from Microsoft Excel

Although no specific SQL procedure statement or clause is available for bulk loading large amounts of data into a table, techniques for processing bulk load operations include using the IMPORT procedure, comma separated values (CSV) files, or LIBNAME statement with the Excel engine to populate tables. During the process of populating the target table, any columns omitted from the bulk load are automatically assigned to missing values.

In the next example, the IMPORT procedure is used to access and read data from the Excel file, PURCHASES.xls, and to create the SAS table, PURCHASES. The REPLACE option is specified to replace the PURCHASES table if it already exists. The Excel spreadsheet file appears below.

## Table 5.1: PURCHASES Excel File

| | custnum | prodnum | units | unitcost |
|---|---|---|---|---|
| 1 | 1701 | 1110 | 1 | $3200.00 |
| 2 | 101 | 5001 | 7 | $299.00 |
| 3 | 701 | 5001 | 11 | $299.00 |
| 4 | 701 | 5003 | 8 | $299.00 |
| 5 | 701 | 5002 | 4 | $399.00 |
| 6 | 701 | 5004 | 9 | $299.00 |
| 7 | 701 | 1700 | 2 | $340.00 |
| 8 | 701 | 1200 | 3 | $3,300.00 |
| 9 | 701 | 1110 | 2 | $3,200.00 |
| 10 | 1301 | 5001 | 3 | $299.00 |
| 11 | 1301 | 5003 | 5 | $299.00 |
| 12 | 1301 | 5002 | 2 | $399.00 |
| 13 | 901 | 1700 | 2 | $3,400.00 |
| 14 | 901 | 1400 | 3 | $2,400.00 |
| 15 | 901 | 1110 | 5 | $3,200.00 |
| 16 | 901 | 5001 | 9 | $299.00 |
| 17 | 901 | 5002 | 5 | $399.00 |
| 18 | 901 | 5003 | 8 | $299.00 |
| 19 | 901 | 5004 | 2 | $299.00 |
| 20 | 401 | 5001 | 11 | $299.00 |
| 21 | 401 | 5002 | 15 | $399.00 |
| 22 | 401 | 5003 | 5 | $299.00 |
| 23 | 401 | 5004 | 7 | $299.00 |
| 24 | 401 | 1700 | 3 | $3,400.00 |
| 25 | 401 | 1200 | 6 | $3,300.00 |
| 26 | 201 | 5001 | 6 | $299.00 |
| 27 | 201 | 5001 | 6 | $299.00 |
| 28 | 201 | 5003 | 9 | $299.00 |
| 29 | 201 | 5002 | 4 | $399.00 |
| 30 | 201 | 1700 | 3 | $3,400.00 |
| 31 | 901 | 5001 | 2 | $299.00 |
| 32 | 201 | 5001 | 2 | $299.00 |
| 33 | 201 | 2102 | 5 | $175.00 |
| 34 | 1101 | 2102 | 9 | $175.00 |
| 35 | 1301 | 2102 | 11 | $175.00 |
| 36 | 1401 | 2102 | 7 | $175.00 |
| 38 | 801 | 2102 | 5 | $175.00 |
| 39 | 501 | 2102 | 12 | $175.00 |
| 40 | 301 | 2102 | 8 | $175.00 |
| 41 | 1101 | 2200 | 3 | $130.00 |
| 42 | 101 | 2102 | 9 | $175.00 |
| 43 | 101 | 5003 | 3 | $299.00 |
| 44 | 101 | 5004 | 2 | $299.00 |
| 45 | 101 | 1200 | 3 | $3,300.00 |
| 46 | 101 | 1700 | 5 | $3,400.00 |
| 47 | 1301 | 1700 | 3 | $3,400.00 |
| 48 | 1801 | 1700 | 7 | $3,400.00 |
| 49 | 1801 | 1700 | 4 | $3,400.00 |
| 50 | 1001 | 1700 | 5 | $3,400.00 |
| 51 | 1101 | 1700 | 2 | $3,400.00 |
| 52 | 1201 | 1200 | 8 | $3,300.00 |
| 53 | 501 | 5001 | 3 | $299.00 |
| 54 | 501 | 5003 | 5 | $299.00 |
| 55 | 801 | 5004 | 1 | $299.00 |
| 56 | 501 | 1700 | 4 | $3,300.00 |
| 57 | 301 | 5001 | 6 | $299.00 |
| 58 | 501 | 2102 | 9 | $175.00 |

## SQL Code

```
PROC IMPORT FILE='PURCHASES.XLS'
OUT=PURCHASES
DBMS=EXCEL
REPLACE;
RUN;
```

The SAS log shows that 57 rows of data were imported from the PURCHASES spreadsheet.

## SAS Log Results

```
PROC IMPORT FILE='PURCHASES.XLSX'
OUT=PURCHASES
DBMS=EXCEL
REPLACE;
NOTE: 57 rows were imported into WORK.PURCHASES.
RUN;
```

The PURCHASES SAS table after being imported appears below.

## Table 5.2: PURCHASES SAS Table

| | Custnum | Prodnum | Units | Unitcost |
|---|---|---|---|---|
| 1 | 1701 | 1110 | 1 | $3,200.00 |
| 2 | 101 | 5001 | 7 | $299.00 |
| 3 | 701 | 5001 | 11 | $299.00 |
| 4 | 701 | 5003 | 8 | $299.00 |
| 5 | 701 | 5002 | 4 | $399.00 |
| 6 | 701 | 5004 | 3 | $299.00 |
| 7 | 701 | 1700 | 2 | $3,400.00 |
| 8 | 701 | 1200 | 3 | $3,300.00 |
| 9 | 701 | 1110 | 2 | $3,200.00 |
| 10 | 1301 | 5001 | 3 | $299.00 |
| 11 | 1301 | 5003 | 5 | $299.00 |
| 12 | 1301 | 5002 | 2 | $399.00 |
| 13 | 901 | 1700 | 2 | $3,400.00 |
| 14 | 901 | 1200 | 3 | $3,300.00 |
| 15 | 901 | 1110 | 5 | $3,200.00 |
| 16 | 901 | 5001 | 9 | $299.00 |
| 17 | 901 | 5002 | 5 | $399.00 |
| 18 | 901 | 5003 | 8 | $299.00 |
| 19 | 901 | 5004 | 2 | $299.00 |
| 20 | 401 | 5001 | 11 | $299.00 |
| 21 | 401 | 5002 | 5 | $399.00 |
| 22 | 401 | 5003 | 7 | $299.00 |
| 23 | 401 | 5004 | 3 | $299.00 |
| 24 | 401 | 1700 | 3 | $3,400.00 |
| 25 | 401 | 1200 | 6 | $3,300.00 |
| 26 | 201 | 5001 | 6 | $299.00 |
| 27 | 201 | 5001 | 6 | $299.00 |
| 28 | 201 | 5003 | 9 | $299.00 |
| 29 | 201 | 5002 | 4 | $399.00 |
| 30 | 201 | 1700 | 3 | $3,400.00 |
| 31 | 901 | 5001 | 2 | $299.00 |
| 32 | 201 | 5001 | 2 | $299.00 |
| 33 | 201 | 2102 | 5 | $175.00 |
| 34 | 1101 | 2102 | 9 | $175.00 |
| 35 | 1301 | 2102 | 11 | $175.00 |
| 36 | 1401 | 2102 | 7 | $175.00 |
| 37 | 801 | 2102 | 5 | $175.00 |
| 38 | 501 | 2102 | 12 | $175.00 |
| 39 | 301 | 2102 | 8 | $175.00 |
| 40 | 1101 | 2200 | 3 | $130.00 |
| 41 | 101 | 2102 | 9 | $175.00 |
| 42 | 101 | 5003 | 3 | $299.00 |
| 43 | 101 | 5004 | 2 | $299.00 |
| 44 | 101 | 1200 | 3 | $3,300.00 |
| 45 | 101 | 1700 | 5 | $3,400.00 |
| 46 | 1301 | 1700 | 3 | $3,400.00 |
| 47 | 1601 | 1700 | 7 | $3,400.00 |
| 48 | 1801 | 1700 | 4 | $3,400.00 |
| 49 | 1001 | 1700 | 5 | $3,400.00 |
| 50 | 1101 | 1700 | 2 | $3,400.00 |
| 51 | 1201 | 1200 | 8 | $3,300.00 |
| 52 | 501 | 5001 | 3 | $299.00 |
| 53 | 501 | 5003 | 5 | $299.00 |
| 54 | 501 | 5004 | 1 | $299.00 |
| 55 | 501 | 1700 | 4 | $3,400.00 |
| 56 | 301 | 5001 | 6 | $299.00 |
| 57 | 501 | 2102 | 9 | $175.00 |

The IMPORT procedure can also be used to access and read comma separated values (CSV) files to populate SAS tables. In the next example, the PURCHASES CSV file, PURCHASES.csv, is read to populate the SAS table, PURCHASES. The DBMS=CSV option is specified to indicate that a CSV file is to be read. The REPLACE option allows the PURCHASES table to be replaced if it already exists.

## SQL Code

```
PROC IMPORT FILE='PURCHASES.CSV'
    OUT=PURCHASES
    DBMS=CSV
    REPLACE;
RUN;
```

The SAS log shows that 57 rows of data were imported from the PURCHASES CSV file.

## SAS Log Results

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

## SQL Code

```
LIBNAME MYEXCEL EXCEL 'PURCHASES.XLS';

PROC SQL;
    INSERT INTO PURCHASES
        SELECT *
        FROM MYEXCEL.PURCHASES;

QUIT;
```

The SAS log shows that 57 rows of data were inserted into the WORK.PURCHASES table from the PURCHASES spreadsheet using the Excel LIBNAME engine.

## SAS Log Results

```
LIBNAME MYEXCEL EXCEL 'PURCHASES.XLS';

PROC SQL;
    INSERT INTO PURCHASES
        SELECT *
        FROM MYEXCEL.PURCHASES;

NOTE: 57 rows were inserted into WORK.PURCHASES.

QUIT;
```
