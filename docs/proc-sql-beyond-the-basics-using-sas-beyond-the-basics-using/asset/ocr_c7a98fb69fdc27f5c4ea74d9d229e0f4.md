# SQL Code

```
proc sql magic=102;
   select c.custname,
          p1.prodname, p2.units, p2.unitcost,
          p2.units * p2.unitcost as Total_Cost format=dollar12.2
   from   products p1,
          purchases p2,
          customers c
   where  p1.prodnum = p2.prodnum AND
          p2.custnum = c.custnum
   order by c.custname, p1.prodname;
quit;
```

The log results that follow show that the SQL optimizer (or Planner) chose the sort-merge (merge) join algorithm when the MAGIC=102 option was specified.

# SAS Log Results

```
proc sql magic=102;
   select c.custname,
          p1.prodname, p2.units, p2.unitcost,
          p2.units * p2.unitcost as Total_Cost format=dollar12.2
   from   products p1,
          purchases p2,
          customers c
   where  p1.prodnum = p2.prodnum AND
          p2.custnum = c.custnum
   order by c.custname, p1.prodname;

NOTE: PROC SQL planner chooses merge join.
NOTE: PROC SQL planner chooses merge join.
quit;
NOTE: PROCEDURE SQL used (Total process time):
      real time           0.14 seconds
      cpu time            0.09 seconds
```

In the next example, the PROC SQL option MAGIC=103 is specified to influence the optimizer to select a hash join algorithm for query execution.

# SQL Code

```
proc sql magic=103;
   select c.custname,
          p1.prodname, p2.units, p2.unitcost,
          p2.units * p2.unitcost as Total_Cost format=dollar12.2
   from   products p1,
          purchases p2,
          customers c
   where  p1.prodnum = p2.prodnum AND
          p2.custnum = c.custnum
   order by c.custname, p1.prodname;
quit;
```