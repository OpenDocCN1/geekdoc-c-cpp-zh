General form, IDXNAME= option:
IDXNAME=index-name;
where index-name specifies the name of the index that should be used for processing.

SAS uses the specified index if the following conditions are true:

+   - The specified index must exist.
+   - The specified index must be suitable by having at least its first or only column match a condition in the WHERE expression.

Note: Use the IDXNAME= option when you know the better index so SAS does not have to do the evaluation.

# Example

In an earlier example, a composite index named daily was defined on the columns FlightNumber and Date in the temporary table Marchflights. Suppose you create a second index, a simple index, on the column Date (the secondary key in the composite index) by using the following PROC SQL step:

```
proc sql;
   create index Date
   on work.marchflights(Date);
```

Next, you submit the following query:

```
proc sql;
   select *
   from marchflights
   where date='01MAR2000'd;
```

The WHERE clause in this query references the key column Date. By default, SAS decides whether to use an index and, if an index is used, which index to use. The SAS log indicates that, with both a simple and a composite index defined on Date, PROC SQL used the simple index Date to process the query.

# Table 6.9 SAS Log

```
INFO: Index Date selected for WHERE clause optimization.
```

Note: This example assumes that the option MSGLEVEL=I, which was specified in the previous example, is still in effect.

You decide that you want to force PROC SQL to use the index daily instead of Date, so you add IDXNAME= to your query:

```
proc sql;
   select *
   from marchflights (idxname=daily)
   where flightnumber='182';
```

After this query is submitted, a message in the SAS log indicates that PROC SQL used the index daily: