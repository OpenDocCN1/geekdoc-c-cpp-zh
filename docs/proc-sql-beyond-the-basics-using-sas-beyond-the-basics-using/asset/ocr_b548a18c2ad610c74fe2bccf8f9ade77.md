# Results

| Invoice Number | Manufacturer Number | Customer Number | Invoice Quantity - Units Sold | Invoice Unit Price | Product Number |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1001 | 500 | 201 | 5 | $1,495.00 | 5001 |
| 1002 | 600 | 1301 | 2 | $1,598.00 | 6001 |
| 1003 | 210 | 101 | 7 | $245.00 | 2101 |
| 1004 | 111 | 501 | 3 | $9,600.00 | 1110 |
| 1005 | 500 | 801 | 2 | $798.00 | 5002 |
| 1006 | 500 | 901 | 4 | $396.00 | 6000 |
| 1007 | 500 | 401 | 7 | $23,100.00 | 1200 |

To revert back to single-spaced output, the RESET statement can be specified as long as the QUIT statement has not been issued to turn off the SQL procedure. When PROC SQL is active, the RESET statement can be specified with or without options to reestablish each option's original settings. All SQL options are reset to their original settings when RESET is specified without any options. When the RESET statement is specified with one or more options, only those options are reset. This example illustrates using the NODOUBLE option to turn off double-spaced output and reset printing to the default single-spaced output.

# SQL Code

```
PROC SQL;
RESET NODOUBLE;
QUIT;
```

# Displaying Row Numbers

You can specify an SQL procedure option called NUMBER to display row numbers on output under the column heading Row. As with the Obs column produced by the PRINT procedure, the NUMBER option displays row numbers on output. The next example shows the NUMBER option being specified with the SQL procedure to display row numbers on output.

# SQL Code

```
PROC SQL NUMBER;
SELECT PRODNUM,
UNITS,
UNITCOST
FROM PURCHASES;
QUIT;
```