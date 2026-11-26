```
c. proc sql;
   select * (idxwhere=yes)
   from sasuser.internationalflights
   where date between '01mar2000'd
   and '07mar2000'd;
d. proc sql;
   select * (msglevel=i)
   from sasuser.internationalflights
   where date between '01mar2000'd
   and '07mar2000'd;
```

# 5. Which of the following will drop (delete) an index from a table?

+   a. proc sql;
+      drop composite index flights
+      from sasuser.marchflights;
+   b. proc sql;
+      delete index flights
+      on sasuser.staffmaster(flightnumber, date);
+   c. proc sql;
+      drop index flights
+      from sasuser.marchflights;
+   d. proc sql;
+      delete index
+      on sasuser.marchflights(flightnumber,
+      flightdate);

# 6. Which of the following statements will show you all the indexes that are defined for a table?

+   a. DESCRIBE INDEX
+   b. DESCRIBE TABLE
+   c. SELECT
+   d. IDXNAME

# 7. What is the purpose of specifying the data set option IDXWHERE=YES?

+   a. It forces SAS to use the best available index to process the WHERE expression.
+   b. It creates an index from the expression in the WHERE clause.
+   c. It writes messages about index usage to the SAS log.
+   d. It stops SAS from using any index.

# 8. Which of the following is false regarding the use of an index?

+   a. Equijoins can be performed without internal sorts.
+   b. Indexes provide fast access to a small subset of data.
+   c. Indexes can be created for numeric columns only.
+   d. Indexes can enforce uniqueness.

# 9. Using an index is not likely to optimize a PROC SQL query in which of the following situations?

+   a. The query contains an IN subquery that references the key column.