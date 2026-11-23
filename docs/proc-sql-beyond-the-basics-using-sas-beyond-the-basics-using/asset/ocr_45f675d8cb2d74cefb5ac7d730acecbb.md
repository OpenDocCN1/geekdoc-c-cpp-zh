# SAS Log Results

```
PROC SQL STIMER;
NOTE: SQL Statement used (Total process time):
      real time           0.00 seconds
      cpu time            0.01 seconds

SELECT *
  FROM PRODUCTS
  WHERE UPCASE(PRODTYPE) IN ('LAPTOP', 'SOFTWARE');
NOTE: SQL Statement used (Total process time):
      real time           0.08 seconds
      cpu time            0.04 seconds
```

A more efficient way to process the same data while generating the same results would be to specify the condition, “SOFTWARE”, first as follows:

# SQL Code (More Efficient)

```
PROC SQL STIMER;
SELECT *
  FROM PRODUCTS
  WHERE UPCASE(PRODTYPE) IN ('SOFTWARE', 'LAPTOP');
QUIT;
```

# SAS Log Results

```
PROC SQL STIMER;
SELECT *
  FROM PRODUCTS
  WHERE UPCASE(PRODTYPE) IN ('SOFTWARE', 'LAPTOP');
NOTE: SQL Statement used (Total process time):
      real time           0.02 seconds
      cpu time            0.03 seconds
QUIT;
```

# Avoiding UNIONS

UNIONs are executed by creating two internal sets, then merge-sorting the results together. Duplicate rows are automatically eliminated from the final results. The Venn diagram for a UNION of two sets represents all distinct elements in the collection, as illustrated in Figure 10.1.