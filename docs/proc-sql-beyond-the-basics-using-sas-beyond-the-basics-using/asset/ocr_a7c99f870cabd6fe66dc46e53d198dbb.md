# SAS Log Results

```
PROC PRINT DATA=INVENTORY_VIEW N NOBS UNIFORM;
TITLE1 'Inventory Detail Listing';
TITLE2 'Demonstration of a View used in a Procedure';
format AverageAmount dollar10.2;
RUN;
NOTE: There were 7 observations read from the dataset WORK.INVENTORY.
NOTE: There were 7 observations read from the dataset WORK.INVENTORY_VIEW.
NOTE: PROCEDURE PRINT used:
      real time           0.04 seconds
```

# Results

# Inventory Detail Listing

# Demonstration of a View used in PROC PRINT

| prodnum | invenqty | invenvcst | AverageAmount |
|---|---|---|---|
| 1110 | 20 | $45,000.00 | $2,250.00 |
| 1700 | 10 | $28,000.00 | $2,800.00 |
| 5001 | 5 | $1,000.00 | $200.00 |
| 5002 | 3 | $900.00 | $300.00 |
| 5003 | 10 | $2,000.00 | $200.00 |
| 5004 | 20 | $1,400.00 | $70.00 |
| 5001 | 2 | $1,200.00 | $600.00 |
| | | N = 7 | |

# Views and DATA Steps

As you have already seen, views can be used as input to SAS procedures as if they were data sets. You will now see that views are a versatile component that can be used in a DATA step as well. This gives you a controlled way of using views to access tables of data in custom report programs. The next example uses the INVENTORY_VIEW view as input to the DATA step as if it were a SAS base table. Notice that the KEEP= data set option reads only two of the variables from the INVENTORY_VIEW view.