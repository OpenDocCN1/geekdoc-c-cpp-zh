Here's the output when I run the query:

```
+----------------------------+
| sample_time                |
+----------------------------+
| Tuesday the 13th of September, 2016 around 1 o'clock PM |
+----------------------------+
1 row in set (0.00 sec) 1 row in set (0.04 sec)
```

Take some time to play around with date formatting options on your own; there are plenty, and you'll find them easy to follow.

# Performing Date Arithmetic with MySQL

MySQL has several functions to help perform date arithmetic, and this is one of the areas where it is typically more efficient to allow MySQL to do the math than your PHP script. The DATE_ADD() and DATE_SUB() functions return a result given a starting date and an interval. The syntax for both functions is as follows:

```
DATE_ADD(date,INTERVAL value type)
DATE_SUB(date,INTERVAL value type)
```

Table 17.3 shows the possible types and their expected value format.

| Value | Type |
| :--- | :--- |
| Number of seconds | SECOND |
| Number of minutes | MINUTE |
| Number of hours | HOUR |
| Number of days | DAY |
| Number of months | MONTH |
| Number of years | YEAR |
| "minutes:seconds" | MINUTE_SECOND |
| "hours:minutes" | HOUR_MINUTE |
| "days hours" | DAY_HOUR |
| "years-months" | YEAR_MONTH |
| "hours:minutes:seconds" | HOUR_SECOND |
| "days hours:minutes:seconds" | DAY_MINUTE |
| "days hours:minutes:seconds" | DAY_SECOND |