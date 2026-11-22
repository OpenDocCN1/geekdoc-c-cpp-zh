
When you count values in groups this way, the GROUP BY clause is necessary; it tells MySQL how to cluster values before counting them. You'll just get an error if you omit it.

The use of COUNT(*) with GROUP BY to count values has a number of advantages over counting occurrences of each distinct column value individually:

- You don't have to know in advance what values are present in the column you're summarizing.
- You need only a single query, not several.
- You get all the results with a single query, so you can sort the output.

The first two advantages are important for expressing queries more easily. The third advantage is important because it affords more flexibility in displaying results. By default, MySQL uses the columns named in the GROUP BY clause to sort the results, but you can specify an ORDER BY clause to sort in a different order. For example, if you want number of presidents grouped by state of birth, but sorted with the most well-represented states first, you can use an ORDER BY clause as follows:

```
mysql> SELECT state, COUNT(*) AS count FROM president
    -> GROUP BY state ORDER BY count DESC;
```

| state | count |
|-------|-------|
| VA | 8 |
| OH | 7 |
| MA | 4 |
| NY | 4 |
| NC | 2 |
| VT | 2 |
| TX | 2 |
| SC | 1 |
| NH | 1 |
| PA | 1 |
| KY | 1 |
| NJ | 1 |
| IA | 1 |
| MO | 1 |
| CA | 1 |
| NE | 1 |
| GA | 1 |
| IL | 1 |
| AR | 1 |
| CT | 1 |

When the column you want to use for sorting is produced by a summary function, you cannot refer to the function directly in the ORDER BY clause. Instead, give the column an alias and refer to it as that way. The preceding query demonstrates this, where the COUNT(*) column is aliased as count. Another way to refer to such a column in an ORDER BY clause is by its position in the output. The previous query could have been written as follows instead.

```
SELECT state, COUNT(*) FROM president
GROUP BY state ORDER BY 2 DESC;
```

Referring to columns by position is allowable in MySQL, but problematic:

- Use of column positions leads to less understandable queries because numbers are less meaningful than names.
- If you add, remove, or reorder output columns, you must remember to check the ORDER BY clause and fix the column number if it has changed.
- The syntax of referring to column positions in ORDER BY clauses is no longer part of standard SQL and should be considered deprecated.

Aliases have none of those problems.

If you want to group results using GROUP BY with a calculated column, you can refer to it using an alias or group position, just as with ORDER BY. The following query determines how many presidents were born in each month of the year:

```
mysql> SELECT MONTH(birth) AS Month, MONTHNAME(birth) AS Name,
-> COUNT(*) AS count
-> FROM president GROUP BY Name ORDER BY Month;
```

| Month | Name | count |
|---|---|---|
| 1 | January | 4 |
| 2 | February | 4 |
| 3 | March | 4 |
| 4 | April | 4 |
| 5 | May | 2 |
| 6 | June | 1 |
| 7 | July | 4 |
| 8 | August | 4 |
| 9 | September | 1 |
| 10 | October | 6 |
| 11 | November | 5 |
| 12 | December | 3 |

COUNT() can be combined with ORDER BY and LIMIT. For example, to find the four most well-represented states in the president table, use this statement:

```
mysql> SELECT state, COUNT(*) AS count FROM president
    -> GROUP BY state ORDER BY count DESC LIMIT 4;
```

| state | count |
|-------|-------|
| VA | 8 |
| OH | 7 |
| MA | 4 |
| NY | 4 |

If you don't want to limit query output with a `LIMIT` clause, but rather by looking for particular values of `COUNT()`, use a `HAVING` clause. `HAVING` is similar to `WHERE` in that it specifies conditions that must be satisfied by output rows. It differs from `WHERE` in that it can refer to the results of summary functions like `COUNT()`. The following query will tell you which states are represented by two or more presidents:

```
mysql> SELECT state, COUNT(*) AS count FROM president
    -> GROUP BY state HAVING count > 1 ORDER BY count DESC;
```

| state | count |
|-------|-------|
| VA | 8 |
| OH | 7 |
| MA | 4 |
| NY | 4 |
| WY | 2 |
| NC | 2 |
| VT | 2 |
| TX | 2 |

More generally, this is the type of query to run when you want to find duplicated values in a column. Or, to find nonduplicated values, use `HAVING count = 1`.

There are several summary functions other than `COUNT()`. The `MIN()`, `MAX()`, `SUM()`, and `AVG()` functions are useful for determining the minimum, maximum, total, and average values in a column. You can even use them all at the same time. The following query shows various numeric characteristics for each quiz and test you've given. It also shows how many scores go into computing each of the values. (Some students may have been absent and are not counted.)

```
mysql> SELECT
    -> event_id,
    -> MIN(score) AS minimum,
    -> MAX(score) AS maximum,
    -> MAX(score)-MIN(score)+1 AS span,
    -> SUM(score) AS total,
    -> AVG(score) AS average,
    -> COUNT(score) AS count
    -> FROM score
-> GROUP BY event_id;
```

This information might be more meaningful if it was clear whether the event_id values represented quizzes or tests, of course. However, to produce that information, we need to consult the grade_event table as well; we'll revisit this query in Section 1.4.9.10, “Retrieving Information from Multiple Tables.”

If you want to produce extra output lines that give you a “summary of summaries,” add a WITH ROLLUP clause. This tells MySQL to calculate “super-aggregate” values for the grouped rows. Here’s a simple example based on an earlier statement that counts the number of students of each sex. The WITH ROLLUP clause produces another line that summarizes the counts for both sexes:

```
mysql> SELECT sex, COUNT(*) FROM student GROUP BY sex WITH ROLLUP;
```

| sex | COUNT(*) |
|---|---|
| F | 15 |
| M | 16 |
| NULL | 31 |

The NULL in the grouped column indicates that corresponding count is the summary value for the preceding groups.

WITH ROLLUP can be used with the other aggregate functions as well. The following statement calculates grade summaries as just shown a few paragraphs earlier, but also produces an extra super-aggregate line:

```
mysql> SELECT
-> event_id,
-> MIN(score) AS minimum,
-> MAX(score) AS maximum,
-> MAX(score)-MIN(score)+1 AS span,
-> SUM(score) AS total,
-> AVG(score) AS average,
-> COUNT(score) AS count
-> FROM score
-> GROUP BY event_id
-> WITH ROLLUP;
```

| event_id | minimum | maximum | span | total | average | count |
|---|---|---|---|---|---|---|
| 1 | 9 | 20 | 12 | 439 | 15.1379 | 29 |
| 2 | 8 | 19 | 12 | 425 | 14.1667 | 30 |
| 3 | 60 | 97 | 38 | 2425 | 78.2258 | 31 |
| 4 | 7 | 20 | 14 | 379 | 14.0370 | 27 |
| 5 | 8 | 20 | 13 | 383 | 14.1852 | 27 |
| 6 | 62 | 100 | 39 | 2325 | 80.1724 | 29 |
| NULL | 7 | 100 | 94 | 6376 | 36.8555 | 173 |

In this output, the final line displays aggregate values calculated based on all the preceding group summary values.

WITH ROLLUP is useful because it provides extra information that you otherwise would have to obtain by running another query. Using a single query is more efficient because the server need not examine the data twice. If the GROUP BY clause names more than one column, WITH ROLLUP produces additional super-aggregate lines that contain higher-level summary values.

Summary functions are fun to play with because they're so powerful, but it's easy to get carried away with them. Consider this query:

```
mysql> SELECT
    -> state AS State,
    -> AVG(TIMESTAMPDIFF(YEAR, birth, death)) AS Age
    -> FROM president WHERE death IS NOT NULL
    -> GROUP BY state ORDER BY Age;
```

| State | Age |
|---|---|
| KY | 56.0000 |
| VT | 58.5000 |
| NC | 59.5000 |
| OH | 62.2857 |
| NH | 64.0000 |
| NY | 69.0000 |
| NJ | 71.0000 |
| TX | 71.0000 |
| MA | 72.0000 |
| VA | 72.3750 |
| PA | 77.0000 |
| SC | 78.0000 |
| CA | 81.0000 |
| MO | 88.0000 |
| IA | 90.0000 |
| NE | 93.0000 |
| IL | 93.0000 |
