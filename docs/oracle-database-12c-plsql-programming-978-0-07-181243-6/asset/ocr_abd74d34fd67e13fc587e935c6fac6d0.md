It returns the following:

| NUMBER_OF_ROWS |
| -------------- |
| 22 |

The count by value example counts the values in the list_value column. The list_value column contains two null values. The column name is substituted for the asterisk, like this:

```
SQL> SELECT COUNT(list_value) AS number_of_values FROM ordinal;
```

It returns the following:

| NUMBER_OF_VALUES |
| ---------------- |
| 20 |

The return set is two less than the number of rows because the COUNT function doesn't count null values. You can also count all values (which is the default performed in the preceding example) or distinct values only. Both approaches exclude null values.

The following query demonstrates counting using the default, an explicit ALL, and DISTINCT number of values found in the list_name and list_value columns:

```
SQL> SELECT COUNT(list_name) AS default_number
  2  , COUNT(ALL list_name) AS explicit_number
  3  , COUNT(DISTINCT list_value) AS distinct_number
  4  FROM ordinal;
```

Here are the results:

| DEFAULT_NUMBER | EXPLICIT_NUMBER | DISTINCT_NUMBER |
| -------------- | --------------- | --------------- |
| 20             | 20              | 10              |

Notice that the COUNT function returns the same number with or without the ALL keyword. That's because the default is ALL, which is provided when you don't use it. It also counts the occurrences of strings or numbers. When ALL is specified, you count each individual element, not just the unique set of elements. The DISTINCT keyword forces a unique sort of the data set before counting the results.

The SUM, AVG, MAX, and MIN functions work only with numbers. The following demonstrates the sum and avg functions against the list_value column:

```
SQL> SELECT SUM(ALL list_value) AS sum_all
  2  , SUM(DISTINCT list_value) AS sum_distinct
  3  , AVG(ALL list_value) AS avg_all
  4  , AVG(DISTINCT list_value) AS avg_distinct
  5  FROM ordinal;
```