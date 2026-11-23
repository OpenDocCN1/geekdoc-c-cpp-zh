# SAS Log Results

```
PROC SQL NOPRINT;
SELECT PRODNAME,
       PRODCOST
INTO :PRODUCT1 - :PRODUCT3,
     :COST1 - :COST3
FROM PRODUCTS
ORDER BY PRODCOST;
QUIT;
NOTE: Procedure SQL used:
      real time           0.26 seconds

%PUT &PRODUCT1 &COST1;
Analog Cell Phone $35.00
%PUT &PRODUCT2 &COST2;
Office Phone $130.00
%PUT &PRODUCT3 &COST3;
Digital Cell Phone $175.00
```

# Controlling the Selection and Population of Macro Variables with a WHERE Clause

Unlike the previous example where little control is allowed over the rows that are selected for processing, a WHERE clause in a SELECT clause provides SQL programmers with the control they need to select rows for populating macro variables. This effective technique creates and populates a range of two or more macro variables using an INTO clause, the keyword THROUGH or hyphen (-), and a WHERE clause to control what rows and values are selected and populated as macro variables. Suppose that you want to control and populate macro variables for the first four 'Software' products in the PRODUCTS table. The INTO clause creates four macro variables and assigns values from the first four rows that match the WHERE clause expression. Any rows that do not match the WHERE clause expression are omitted from the results. The ORDER BY clause is specified to perform an ascending sort on the product name (PRODNAME), and macro resolution results are displayed in the SAS log.

# SQL Code

```
PROC SQL NOPRINT;
SELECT PRODNAME,
       PRODCOST
INTO :PRODUCT1 - :PRODUCT4,
     :COST1 - :COST4
FROM PRODUCTS
WHERE PRODTYPE = 'Software'
ORDER BY PRODNAME;
QUIT;
%PUT &PRODUCT1 &COST1;
%PUT &PRODUCT2 &COST2;
%PUT &PRODUCT3 &COST3;
%PUT &PRODUCT4 &COST4;
```