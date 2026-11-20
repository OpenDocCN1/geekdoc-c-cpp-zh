```
| title | year |
|-------|------|
| The Princess Bride | 1987 |
1 row in set (0.01 sec)
```

# # Using column functions

What if you want a count of the total number of movies in the movie table or a count of the number of movies that were made before 1970? To do that, you use a column function. SQL's column functions let you make calculations on columns. You can calculate the sum, average, or largest or smallest value, or count the number of values for an entire column.

Table 3-2 summarizes these functions. **Note:** The functions operate on the values returned in a result set, which isn't necessarily the entire table.

| Function | Description |
|---|---|
| sum(column-name) | Adds the values in the column. |
| avg(column-name) | Calculates the average value for the column. Null values aren't included in the calculation. |
| min(column-name) | Determines the lowest value in the column. |
| max(column-name) | Determines the highest value in the column. |
| count(column-name) | Counts the number of rows that have data values for the column. |
| countDistinct(column-name) | Counts the number of distinct values for the column. |
| count(*) | Counts the number of rows in the result set. |

To use one of these functions, specify the function rather than a column name in a select statement. The following select statement calculates the number of rows in the table and the year of the oldest movie:

```
mysql> select count(*), min(year) from movie;
+----------+-----------+
| count(*) | min(year) |
+----------+-----------+
| 10 | 1946 |
+----------+-----------+
1 row in set (0.00 sec)
```

As you can see, ten movies are in the table, and the oldest was made in 1946.