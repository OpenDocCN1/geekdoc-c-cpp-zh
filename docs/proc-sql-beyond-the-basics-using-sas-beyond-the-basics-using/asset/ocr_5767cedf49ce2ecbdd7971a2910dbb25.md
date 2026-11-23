# SAS Log Results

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

# Bulk Loading Data from Microsoft Excel

Although no specific SQL procedure statement or clause is available for bulk loading large amounts of data into a table, techniques for processing bulk load operations include using the IMPORT procedure, comma separated values (CSV) files, or LIBNAME statement with the Excel engine to populate tables. During the process of populating the target table, any columns omitted from the bulk load are automatically assigned to missing values.

In the next example, the IMPORT procedure is used to access and read data from the Excel file, PURCHASES.xls, and to create the SAS table, PURCHASES. The REPLACE option is specified to replace the PURCHASES table if it already exists. The Excel spreadsheet file appears below.