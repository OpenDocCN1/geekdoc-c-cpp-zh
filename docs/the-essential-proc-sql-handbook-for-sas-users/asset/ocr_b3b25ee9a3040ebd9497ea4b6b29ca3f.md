The newly created table, which is based on the stock table, resembles the output of the Base SAS SUMMARY procedure. A report generated from the prodchk table is included in the following table.

| title | prod Code | stock | qtymean | salecn |
|---|---|---|---|---|
| Geology: Volcanos | 100340 | 400 | 800 | 1 |
| Engineering Infrastructure Modeling | 200345 | 2400 | 1400 | 1 |
| The Ultimate Philosophy | 300456 | 100 | 300 | 1 |
| The Underground Economy | 300680 | 1000 | 2900 | 1 |
| Medical Education in School | 400100 | 300 | 350 | 1 |
| Tibetan Medicine | 400128 | 2000 | 1230 | 1 |
| National Library of Medicine | 400178 | 35 | 500 | 1 |
| The Art of Computer Programming | 500120 | 1600 | 1000 | 1 |
| The Maestro | 600125 | 100 | 475 | 2 |

This form of the CREATE TABLE statement can also be used to accomplish data type conversions. An INPUT or PUT function can be applied to a column in the SELECT clause. The data type conversion will be assigned to the column in the new table only.

In the next example a new table called prodsmry is created from columns in the orders and stock tables. The SELECT clause contains an INPUT function that converts the product code (prodecode) column to a numeric data type with a width of four. Notice that the alias of the newly created numeric product code (prodecode) column is included in the GROUP BY clause. The data type definition of the product code column in the new table is confirmed as numeric in the results from the DESCRIBE statement. However, the original orders and stock tables remain unchanged.

```
~~~sas
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

CREATE TABLE bluesky.prodsmry
   AS (SELECT s.title, input(prodecode,4.) as code, s.stock,
              mean(o.quantity) as qtymean, count(o.quantity) as
              qtycnt
       FROM    bluesky.orders o,
               bluesky.stock s
       WHERE   o.prodecode = s.prodecode
       GROUP BY s.title, code, s.stock);
~~~
```