confusion of displaying two different columns with the same name, you can rename one of the duplicate columns by specifying a column alias in the SELECT statement. For example, you could modify the SELECT statement of the sample query as follows:

```
```sql
proc sql;
    select one.x as ID, two.x, a, b
    from one, two
    where one.x = two.x;
```
```

The output of the modified query is shown here.

| ID | X | A | B |
|---|---|---|---|
| 2 | 2 | b | x |

Now that the column One.x has been renamed to ID, the output clearly indicates that ID and X are two different columns.

# Joining Tables That Have Rows with Matching Values

Consider what happens when you join two tables in which multiple rows have duplicate values of the column on which the tables are being joined. Each of the tables Three and Four has multiple rows that contain the value 2 for column X. The following PROC SQL inner join matches rows from the two tables based on the common column X:

```
```sql
proc sql;
    select *
    from three, four
    where three.x=four.x;
```
```

| X | A |
|---|---|
| 1 | a1 |
| 1 | a2 |
| 2 | b1 |
| 2 | b2 |
| 4 | d |

| X | B |
|---|---|
| 2 | x1 |
| 2 | x2 |
| 3 | y |
| 5 | v |

The output shows how this inner join handles the duplicate values of x.

| X | A | X | B |
|---|---|---|---|
| 2 | b1 | 2 | x1 |
| 2 | b1 | 2 | x2 |
| 2 | b2 | 2 | x1 |
| 2 | b2 | 2 | x2 |