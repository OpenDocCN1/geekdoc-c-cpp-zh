This query produces the following results:

```
+-------------+
| DAYOFMONTH('2016-07-04') |
+-------------+
| 4           |
+-------------+
1 row in set (0.00 sec)
```

Now try:

```
SELECT DAYOFYEAR('2016-07-04');
```

This query produces the following results:

```
+--------------------------+
| DAYOFYEAR('2016-07-04') |
+--------------------------+
| 186                    |
+--------------------------+
1 row in set (0.00 sec)
```

It might seem odd to have a function that returns the day of the month on a particular date because the day is right there in the string. But think about using these types of functions in WHERE clauses to perform comparisons on records. If you have a table that holds online orders with a field containing the date the order was placed, you can quickly get a count of the orders placed on any given day of the week, or see how many orders were placed during the first half of the month versus the second half.

The following two queries show how many orders were placed during the first three days of the week (throughout all months) and then the remaining days of the week:

```
SELECT COUNT(id) FROM orders WHERE DAYOFWEEK(date_ordered) < 4;
SELECT COUNT(id) FROM orders WHERE DAYOFWEEK(date_ordered) > 3;
```

Using DAYOFMONTH(), the following examples show the number of orders placed during the first half of any month versus the second half:

```
SELECT COUNT(id) FROM orders WHERE DAYOFMONTH(date_ordered) < 16;
SELECT COUNT(id) FROM orders WHERE DAYOFMONTH(date_ordered) > 15;
```

You can use the DAYNAME() function to add more life to your results because it returns the name of the weekday for any given date:

```
SELECT DAYNAME(date_ordered) FROM orders;
```