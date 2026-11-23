# Table 7.3: SQL Procedure Options

| Option | Description |
|---|---|
| MAGIC=101 | Influence the SQL optimizer to select the Nested Loop join algorithm. |
| MAGIC=102 | Influence the SQL optimizer to select the Sort-Merge join algorithm. |
| MAGIC=103 | Influence the SQL optimizer to select the Hash join algorithm. |

In the next example, the PROC SQL option MAGIC=101 is specified to influence the optimizer to select a nested loop join algorithm for query execution.

# SQL Code

```
proc sql magic=101;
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

The log results that follow show that the SQL optimizer (or Planner) chose the nested loop (sequential loop) join algorithm when the MAGIC=101 option was specified.

# SAS Log Results

```
proc sql magic=101;
select c.custname,
       p1.prodname, p1.prodname, p2.units, p2.unitcost,
       p2.units * p2.unitcost as Total_Cost format=dollar12.2
from   products p1,
       purchases p2,
       customers c
where  p1.prodnum = p2.prodnum AND
       p2.custnum = c.custnum
order by c.custname, p1.prodname;

NOTE: PROC SQL chooses sequential loop join.
NOTE: PROC SQL planner chooses sequential loop join.
quit;

NOTE: Procedure SQL used (Total process time):
      real time           0.08 seconds
      cpu time            0.07 seconds
```

In the next example, the PROC SQL option MAGIC=102 is specified to influence the optimizer to select a sort-merge join algorithm for query execution.