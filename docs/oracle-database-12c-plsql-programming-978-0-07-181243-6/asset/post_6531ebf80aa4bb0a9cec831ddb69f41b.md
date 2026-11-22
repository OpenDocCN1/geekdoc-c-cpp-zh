
Here's the result set:

| SUM_ALL | SUM_DISTINCT | AVG_ALL | AVG_DISTINCT |
|---|---|---|---|
| 90 | 45 | 4.5 | 4.5 |

The sum of two sets of the ordinal numbers is 90, and the sum of one set is 45. The average of all or the distinct set is naturally the same.

The next example runs the MAX and MIN functions:

```
SQL> SELECT MIN (list_value) AS min_all
  2 , MIN (DISTINCT list_value) AS min_distinct
  3 , MAX (ALL list_value) AS max_all
  4 FROM ordinal;
```

It produces these results:

| MIN_ALL | MIN_DISTINCT | MAX_ALL | MAX_DISTINCT |
|---|---|---|---|
| 0 | 0 | 9 | 9 |

The minimum or maximum of two sets of the same group of numbers is always the same. The minimum is 0 and the maximum is 9 for ordinal numbers.

## Aggregate and Nonaggregate Columns

The principle of returning aggregate and nonaggregate columns starts with understanding that you get only one row when you add a column of numbers. By extension, you get one row for every type of thing you count. A real-world example of that would be counting a bag of fruit. You separate the fruit into groups, such as apples, oranges, pears, and apricots. Then you count the number of each type of fruit.

The following counts the number of rows and values for each unique value in the list_set column:

```
SQL> SELECT list_set AS grouping_by_column
  2 , COUNT(*)
  3 , COUNT(list_value)
  4 FROM ordinal
  5 GROUP BY list_set;
```

And here are the results of this query:

| GROUPING_BY_COLUMN | COUNT(*) | COUNT(LIST_VALUE) |
|---|---|---|
| Value Set A | 11 | 10 |
| Value Set B | 11 | 10 |

The results tell you that you have 11 rows in each group and only 10 values, which means each group has one row that contains a null value. You change the SELECT list and the GROUP BY clause when you want to identify the rows with the null values.

The following query returns a 0 when the value is null and returns a 1 otherwise:

```
SQL> SELECT list_set AS grouping_by_not_null
   2  , list_name AS group_by_null_too
   3  , COUNT(*)
   4  , COUNT(list_value)
   5  FROM ordinal
   6  WHERE list_set = 'Value Set A'
   7  GROUP BY list_set
   8  , list_name;
```

And here are the results from the query:

| GROUPING_BY_NOT_NULL | GROUP_BY_NULL_TOO | COUNT(*) | COUNT(LIST_VALUE) |
| :--- | :--- | :--- | :--- |
| Value Set A | Zero | 1 | 1 |
| Value Set A | Five | 1 | 1 |
| Value Set A | Three | 1 | 1 |
| Value Set A | Four | 1 | 1 |
| Value Set A | One | 1 | 1 |
| Value Set A | Two | 1 | 1 |
| Value Set A | Zero | 1 | 1 |
| Value Set A | Eight | 1 | 1 |
| Value Set A | Nine | 1 | 1 |
| Value Set A | Seven | 1 | 1 |
| Value Set A | Six | 1 | 0 |

The only problem with the return set is that the cardinal numbers aren't in numeric order. That requires a special ORDER BY clause with a CASE statement. You could add the following to the last query to get them sorted into numeric order:

```
   9 ORDER BY CASE
  10    WHEN list_name = 'Zero' THEN 0
  11    WHEN list_name = 'One' THEN 1
  12    WHEN list_name = 'Two' THEN 2
  13    WHEN list_name = 'Three' THEN 3
  14    WHEN list_name = 'Four' THEN 4
  15    WHEN list_name = 'Five' THEN 5
  16    WHEN list_name = 'Six' THEN 6
  17    WHEN list_name = 'Seven' THEN 7
  18    WHEN list_name = 'Eight' THEN 8
  19    WHEN list_name = 'Nine' THEN 9
  20    END;
```

This type of ORDER BY clause lets you achieve numeric ordering without changing any of the data. Note that null values are always sorted last in an ascending sort and first in a descending sort.

> **NOTE** Ascending sorts put nulls last while descending sorts put nulls first.

The following query demonstrates the GROUP BY for the SUM, AVG, MAX, and MIN functions:

```
SQL> SELECT list_set AS grouping_by_not_null
  2  , SUM(list_value) AS ordinal_sum
  3  , AVG(list_value) AS ordinal_avg
  4  , MIN(list_value) AS ordinal_min
  5  , MAX(list_value) AS ordinal_max
  6  FROM ordinal
  7  GROUP BY list_set;
```

It displays the following:

| GROUPING_BY_NOT_NULL | ORDINAL_SUM | ORDINAL_AVG | ORDINAL_MIN | ORDINAL_MAX |
|---|---|---|---|---|
| Value Set A | 45 | 4.5 | 0 | 9 |
| Value Set B | 45 | 4.5 | 0 | 9 |

This returns the result set expected from the functions. They naturally match for each set of ordinal numbers. If you were to alter the data set, you could get different results.

## Queries that Return Columns or Results Selectively

Queries that return columns or results selectively depend on conditional logic. Originally, SQL wasn't designed to contain any conditional logic. Oracle introduced conditional logic as an extension to the definition in the 1980s by implementing the DECODE function. The ANSI SQL definition added the CASE operator, which you saw illustrated in an ORDER BY clause in the preceding section.

You need to understand the different proprietary solutions and the CASE operator before you see an exhibit of selective aggregation. The following sections discuss the Oracle proprietary DECODE function and the CASE statement before discussing selective aggregation.

## Oracle Proprietary DECODE Statement

The DECODE function allows you to perform if-then-else logic on equality matches. It doesn't support inequalities except as the else condition of an equality comparison. You can nest DECODE functions as call parameters to a DECODE function. The DECODE function is also not portable. As a best practice, avoid the DECODE function. As a reality check, millions of lines of code use the DECODE function, which makes its coverage essential and learning it unavoidable.

Here's the prototype for the DECODE function:

```
DECODE(expression, search, result
 [, search, result [, ... ]]
 [, default])
```

The function requires at least an expression or column return value, a search value, and a result before an optional default value. You can also add any number of pairs of search values and results before the optional default value.

Some SQL*Plus formatting is necessary to get a clean test in Oracle. You can check back to Appendix A for instructions on these formatting commands:

```
-- Set null to a visible string.
SET NULL "<Null>"
```

```
-- Set column formatting for an alphanumeric string.
COLUMN "Test 1" FORMAT A9
COLUMN "Test 2" FORMAT A9
COLUMN "Test 3" FORMAT A9
COLUMN "Test 4" FORMAT A9
COLUMN "Test 5" FORMAT A9
COLUMN "Test 6" FORMAT A9
COLUMN "Test 7" FORMAT A9
```

The following single test case covers the outcome possibilities of a DECODE function:

```
SQL> SELECT DECODE('One','One','Equal') AS "Test 1"
  2 , DECODE('One','Two','Equal') AS "Test 2"
  3 , DECODE('One','One','Equal','Not Equal') AS "Test 3"
  4 , DECODE('One','Two','Equal','Not Equal') AS "Test 4"
  5 , DECODE('One','Two','Equal') AS "Test 5"
  6 , DECODE('One','Two','Equal','Three','Equal','Not Equal') AS "Test 6"
  7 , DECODE('One','Two','Equal','One','Equal','Not Equal') AS "Test 7"
  8 FROM dual;
```

The query returns the following results:

| Test 1 | Test 2 | Test 3 | Test 4 | Test 5 | Test 6 | Test 7 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Equal | <Null> | Equal | Not Equal | <Null> | Not Equal | Equal |

### Tests 1 and 2

These tests use DECODE function as an if-then block of code. The first call parameter to the DECODE function is what you're trying to match with the second call parameter. When they match, the third call parameter is returned. When they fail to match, the null value is returned.

> **TIP** The mnemonic for an if-then block is “three call parameters to the DECODE function.”

This behavior is handy when you're counting success in a selective aggregation model, because the following would count only individuals who are single:

```
SQL> WITH inline AS
  2 (SELECT 'Single' AS marital_status FROM dual
  3 UNION ALL
  4 SELECT 'Single' AS marital_status FROM dual
  5 UNION ALL
  6 SELECT 'Married' AS marital_status FROM dual)
  7 SELECT COUNT(DECODE(inline.marital_status,'Single',1)) AS Single
  8 FROM inline;
```

It returns the number of rows in the single column:

| SINGLE |
|--------|
| 2      |

This demonstrates that the DECODE function selectively counts results based on matches and nonmatches in the fabricated table of three rows. What it can't do is provide the count of nonmatches.

### Tests 3 and 4

These tests use the DECODE function as an if-then-else block of code. The first, second, and third call parameters work like tests 1 and 2. The thing that’s different with an else condition is that something meaningful is returned when the compared values fail to match.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_902_0.png)

> **TIP** The mnemonic for an if-then-else block is “four call parameters to the DECODE function.”

This behavior is even better than the results from tests 1 and 2 for selective aggregation. It lets you count matches and nonmatches by using two columns instead of one in the SELECT list. You can count the number of rows in the single column and in the married column, like so:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_902_1.png)

```
SQL> WITH inline AS
  2 (SELECT 'Single' AS marital_status FROM dual
  3 UNION ALL
  4 SELECT 'Single' AS marital_status FROM dual
  5 UNION ALL
  6 SELECT 'Married' AS marital_status FROM dual)
  7 SELECT COUNT(DECODE(inline.marital_status,'Single',1)) AS Single
  8 , COUNT(DECODE(inline.marital_status,'Married',1)) AS Married
  9 FROM inline;
```

The two columns now give us this more meaningful result:

| SINGLE | MARRIED |
|--------|---------|
| 2      | 1       |

This demonstrates that you can ask two sides of the same question by putting the results in separate columns. This is a form of SQL transformation.

### Tests 5, 6, and 7

These tests use the DECODE function as if-then-elseif and if-then-elseif-else blocks of code. They act more or less like traditional switch statements, except Oracle doesn’t support fall-through behavior. Fall-through behavior would return a result for the first and every subsequent CASE statement where the conditions were met. The first, second, and third call parameters work like tests 1 through 4, but call parameters 4 and 5, 6 and 7, 8 and 9, and so forth would be cases. The lack of an even number of parameters means there’s no default case. That means an odd number of parameters 5 and above makes a DECODE function into a switch statement without a default condition. Likewise, an even number of parameters 6 and above makes a DECODE function into a switch statement with a default condition.
