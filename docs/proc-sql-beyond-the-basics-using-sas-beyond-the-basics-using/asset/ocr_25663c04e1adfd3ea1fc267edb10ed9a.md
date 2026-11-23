# SQL Code

```
PROC SQL NOPRINT;
SELECT PRODNAME,
       PRODCOST
INTO :PRODNAME,
     :PRODCOST
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) IN ('SOFTWARE');
QUIT;
%PUT &PRODNAME &PRODCOST;
```

# SAS Log Results

```
PROC SQL NOPRINT;
SELECT PRODNAME,
       PRODCOST
INTO :PRODNAME,
     :PRODCOST
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) IN ('SOFTWARE');
QUIT;
NOTE: PROCEDURE SQL used:
      real time           0.04 seconds
%PUT &PRODNAME &PRODCOST;
Spreadsheet Software   $299.00
```

# Creating a Macro Variable with Aggregate Functions

Turning data into information and then saving the results as macro variables is easy with summary (aggregate) functions. The SQL procedure provides a number of useful summary functions to help perform calculations, descriptive statistics, and other aggregating computations in a SELECT statement or HAVING clause. These functions are designed to summarize information and are not designed to display detail about data. In the next example, the MIN summary function is used to determine the least expensive product from the PRODUCTS table with the value stored in the macro variable MIN_PRODCOST using the INTO clause. The results are displayed in the SAS log.

# SQL Code

```
PROC SQL NOPRINT;
SELECT MIN(PRODCOST) FORMAT=DOLLAR10.2
INTO :MIN_PRODCOST
FROM PRODUCTS;
QUIT;
%PUT &MIN_PRODCOST;
```