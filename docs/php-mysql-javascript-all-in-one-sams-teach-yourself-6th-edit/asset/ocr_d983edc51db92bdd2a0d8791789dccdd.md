```
| November      |
| November      |
| November      |
| October       |
+-------------+
8 rows in set (0.00 sec)
```

You can use DISTINCT to get nonrepetitive results:

```
SELECT DISTINCT MONTHNAME(date_ordered) FROM orders;
```

This query produces results like these:

```
+--------------------+
| MONTHNAME(date_ordered) |
+--------------------+
| November           |
| October            |
+--------------------+
2 rows in set (0.00 sec)
```

For work with years, the YEAR() function returns the year of a given date:

```
SELECT DISTINCT YEAR(date_ordered) FROM orders;
```

This query produces results like the following:

```
+------------------+
| YEAR(date_ordered) |
+------------------+
|              2015 |
|              2016 |
+------------------+
1 row in set (0.00 sec)
```

# Working with Weeks

Weeks can be tricky things—there can be 53 weeks in a year if Sunday is the first day of the week and four or more of the days of the same week will be in January. For example, December 30 of 2001 was a Sunday:

```
SELECT DAYNAME('2001-12-30');
```

Here's proof:

```
+---------------------+
| DAYNAME('2001-12-30') |
+---------------------+
| Sunday              |
+---------------------+
1 row in set (0.00 sec)
```