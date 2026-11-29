Such formatting may be applied in PROC SQL through table joins. In the next example a new table called prodlabel stores the labels associated with each product code range. The count and percentages are calculated in the SELECT statement in the generating part of the PROC FREQ output above. Two non-equi-joins are constructed between the product code in the orders table and the columns representing the low and high value of each product code range, prodcode_low and prodcode_high respectively in the prodlabel table. The joins retrieve the appropriate label for each product code in the stock table.

An INPUT function has been included in the WHERE clause to convert the product code in the stock table, a character field into a numeric value. Automatic data conversion does not occur in PROC SQL and columns involved in a join must have the same data type. The join between the columns is processed after the results of the function are returned.

**Tip:** Columns involved in a join may include functions. If you recall from Chapter 4, “Functions,” data conversion does not occur automatically in PROC SQL. Joins require columns of the same data type, so an INPUT or PUT function must be added to columns if required.

```
PROC SQL;

LIBNAME bluesky "C:\\mydat\\bluesky bookstore\\";

CREATE table bluesky.prodlabel
(prodcode_low num,
prodcode_high num,
description char (25)
);

INSERT into bluesky.prodlabel
values (100000,200000,'General Science')
values (200000,300000,'Engineering')
values (300000,400000,'General Arts')
values (400000,500000,'Medicine')
values (500000,600000,'Information Technology')
values (600000,700000,'General Interest');

SELECT description, count(prodcode) as Frequency,
count(prodcode)/ (select count(prodcode) from
bluesky.stock) as Percent
format=percent8.2

FROM bluesky.stock, bluesky.prodlabel
WHERE input(prodcode, 6.) >> prodcode_low and
input(prodcode, 6.) << prodcode_high

GROUP BY description;

QUIT;
```