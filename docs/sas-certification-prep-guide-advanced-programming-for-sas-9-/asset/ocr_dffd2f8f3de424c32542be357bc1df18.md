```
proc sql;
select *
from one, two;
```

| X | A |
|---|---|
| 1 | a |
| 2 | b |
| 4 | d |

| X | B |
|---|---|
| 2 | x |
| 3 | y |
| 5 | v |

| X | A | X | B |
|---|---|---|---|
| 1 | a | 2 | x |
| 1 | a | 3 | y |
| 1 | a | 5 | v |
| 2 | b | 2 | x |
| 2 | b | 3 | y |
| 2 | b | 5 | v |
| 4 | d | 2 | x |
| 4 | d | 3 | y |
| 4 | d | 5 | v |

The output shown above displays all possible combinations of each row in table One with all rows in table Two. Note that each table has a column named x, and both of these columns appear in the output. A Cartesian product includes all columns from the source tables; columns that have common names are not overridden.

In most cases, generating all possible combinations of rows from multiple tables does not yield useful results, so a Cartesian product is rarely the query outcome that you want. For example, in the Cartesian product of two tables that contain employee information, each row of output might contain information about two different employees. Usually, you want your join to return only a subset of rows from the tables.

The size of a Cartesian product can also be problematic. The number of rows in a Cartesian product is equal to the product of the number of rows in the contributing tables.

The tables One and Two, used in the preceding example, contain three rows each, as shown below.

| X | A |
|---|---|
| 1 | a |
| 2 | b |
| 4 | d |

| X | B |
|---|---|
| 2 | x |
| 3 | y |
| 5 | v |

The number of rows in the Cartesian product of tables One and Two is calculated as follows: