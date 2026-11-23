
## Table 7.3: SQL Procedure Options

| Option | Description |
|---|---|
| MAGIC=101 | Influence the SQL optimizer to select the Nested Loop join algorithm. |
| MAGIC=102 | Influence the SQL optimizer to select the Sort-Merge join algorithm. |
| MAGIC=103 | Influence the SQL optimizer to select the Hash join algorithm. |

In the next example, the PROC SQL option MAGIC=101 is specified to influence the optimizer to select a nested loop join algorithm for query execution.

### SQL Code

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

### SAS Log Results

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

NOTE: PROC SQL chooses sequential loop join.
NOTE: PROC SQL planner chooses sequential loop join.
quit;

NOTE: Procedure SQL used (Total process time):
      real time           0.08 seconds
      cpu time            0.07 seconds
```

In the next example, the PROC SQL option MAGIC=102 is specified to influence the optimizer to select a sort-merge join algorithm for query execution.

### SQL Code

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

### SAS Log Results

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

### SQL Code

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

The log results show that the SQL optimizer (or Planner) initially chose a merge join algorithm, but transformed the merge join to a hash join when the MAGIC=103 option was specified.

### SAS Log Results

```
proc sql magic=103;
select c.custname,
       p1.prodname, p2.units, p2.unitcost,
       p2.units * p2.unitcost as Total_Cost format=dollar12.2
from products p1,
     purchases p2,
     customers c
where p1.prodnum = p2.prodnum AND
      p2.custnum = c.custnum
order by c.custname, p1.prodname;
NOTE: PROC SQL planner chooses merge join.
NOTE: PROC SQL planner chooses merge join.
NOTE: A merge join has been transformed to a hash join.
NOTE: A merge join has been transformed to a hash join.
quit;

NOTE: PROCEDURE SQL used (Total process time):
      real time           0.08 seconds
      cpu time            0.07 seconds
```

## Cartesian Product Joins

As mentioned previously, the Cartesian product (or cross join) represents all possible combinations of rows and columns from the joined tables. To be exact, it represents the sum of the number of columns of the input tables plus the product of the number of rows of the input tables. Put another way, it represents each row from the first table matched with each possible row from the second table, and so on. For example, if you performed a join operation on one table that consists of 100,000 rows and a second table that consists of 10,000 rows, you would get a Cartesian product that consists of 10 million rows.

Although the Cartesian product serves a very useful purpose in the relational model, it is essentially meaningless to a user to intentionally produce it as a final table. Besides being large, Cartesian products contain too much information and make it difficult, if not impossible, for the practitioner to select what is salient. It is only when you subset the Cartesian product by using a WHERE clause that your data becomes quantifiable and manageable. For more information on Cartesian product joins and examples that illustrate the results of these joins, go to the Author Page for this book at support.sas.com/lafler.

## Inner Joins

As mentioned previously, inner joins can handle a maximum of 256 tables at a time, and are the most recognized and widely used type of join. They are principally used to restrict rows where the specific search condition is not met. As a result, only rows that satisfy the conditions specified in the WHERE clause are kept. This is in direct contrast with outer joins (which will be discussed in a later section).

## Equijoins

The most common form of inner join, which is often referred to as an equijoin, uses an equal sign “=” in the WHERE clause to indicate equality between the columns in two or more tables. Suppose that you want to match products with their corresponding manufacturers so that all products from each manufacturer would be listed. An equijoin is performed to equate the manufacturer number from tables PRODUCTS and MANUFACTURERS.

### SQL Code

```
PROC SQL;
   SELECT prodname, prodcost,
          manufacturers.manum, manuname
   FROM PRODUCTS, MANUFACTURERS
   WHERE products.manum =
          manufacturers.manum;

QUIT;
```

- The PRODUCTS table is the first table specified in the FROM clause.
- The MANUFACTURERS table is the second table specified in the FROM clause.
- The specification of an equal sign “=” in a WHERE clause between the columns in the tables indicates an equality type of join.

## Results

| Product Name | Product Cost | Manufacturer Number | Manufacturer Name |
| :--- | :--- | :--- | :--- |
| Dream Machine | $3,200.00 | 111 | Cupid Computer |
| Business Machine | $3,300.00 | 120 | Storage Devices Inc |
| Analog Cell Phone | $35.00 | 210 | Global Comm Corp |
| Digital Cell Phone | $175.00 | 210 | Global Comm Corp |
| Spreadsheet Software | $299.00 | 500 | KPL Enterprises |
| Database Software | $399.00 | 500 | KPL Enterprises |
| Wordprocessor Software | $299.00 | 500 | KPL Enterprises |
| Graphics Software | $299.00 | 500 | KPL Enterprises |

The previous example can be further qualified by adding another condition in the WHERE clause. For example, suppose that you want to display only those products from manufacturer KPL Enterprises. The following join identifies all of the products that are manufactured by KPL Enterprises as specified in the WHERE clause (all rows that do not meet the condition of the WHERE clause are automatically excluded from the results of the join).

Note: This join assumes that you know KPL Enterprises' unique manufacturer number.

### SQL Code

```
PROC SQL;
SELECT prodname, prodcost,
 manufacturers.manum, manuname
FROM PRODUCTS, MANUFACTURERS
WHERE products.manum = 1 AND
 products.manum = 500;
QUIT;
```

> The specification of the AND logical operator in the WHERE clause indicates that both conditions must be true in order to retrieve rows from both tables.
