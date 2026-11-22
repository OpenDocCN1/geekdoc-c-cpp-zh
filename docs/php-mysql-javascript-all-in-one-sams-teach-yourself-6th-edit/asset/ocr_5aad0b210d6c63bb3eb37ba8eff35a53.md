This query produces results such as these:

```
+ DAYNAME(date_ordered) +
+-------------------------+
| Thursday                |
| Monday                  |
| Thursday                |
| Thursday                |
| Wednesday               |
| Thursday                |
| Sunday                  |
| Sunday                  |
+-------------------------+
8 rows in set (0.00 sec)
```

Functions aren't limited to being used in WHERE clauses—you can use them in ORDER BY clauses as well, such as the following:

```
SELECT DAYNAME(date_ordered) FROM orders
ORDER BY DAYOFWEEK(date_ordered);
```

# Working with Months and Years

Days of the week are not the only parts of the calendar, and MySQL has functions specifically for months and years as well. Just like the DAYOFWEEK() and DAYNAME() functions, MONTH() and MONTHNAME() return the number of the month in a year and the name of the month for a given date.

```
SELECT MONTH('2016-07-04'), MONTHNAME('2016-07-04');
```

This query produces the following:

```
+ MONTH('2016-07-04') | MONTHNAME('2016-07-04') |
+---------------------+-------------------------+
|                   7 | July                    |
+---------------------+-------------------------+
1 row in set (0.00 sec)
```

Using MONTHNAME() on the orders table shows the proper results but can show a lot of repeated data:

```
+ MONTHNAME(date_ordered) +
+-------------------------+
| November                |
| November                |
| November                |
| November                |
+-------------------------+
```