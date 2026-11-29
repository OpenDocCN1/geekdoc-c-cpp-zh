Let's say that we attempt to use the following SELECT to find products missing a weight:

```
```sql
SELECT
Description,
Weight
FROM Products
WHERE Weight = 0
```
```

This would return:

| Description | Weight |
|---|---|
| Printer B | 0 |

This is not quite what we want. A weight of zero is not the same as a weight with a NULL value. To correct this, we need to issue:

```
```sql
SELECT
Description,
Weight
FROM Products
WHERE Weight = 0
OR Weight IS NULL
```
```

This returns:

| Description | Weight |
|---|---|
| Printer A | NULL |
| Printer B | 0 |

The IS NULL keyword can also be negated as IS NOT NULL, which allows for the retrieval of rows that do not have NULL for the specified column.

Note that the ISNULL function, discussed in Chapter 4, can provide an alternative to the IS NULL keyword. The equivalent of the previous SELECT statement, using the ISNULL function, is:

```
```sql
SELECT
Description,
Weight
FROM Products
WHERE ISNULL(Weight, 0) = 0
```
```

This SELECT retrieves the same two rows. The ISNULL function converts all values for the Weight column with a value of NULL to 0. This produces the same result as the previous statement, which tested for a value of 0 or NULL.