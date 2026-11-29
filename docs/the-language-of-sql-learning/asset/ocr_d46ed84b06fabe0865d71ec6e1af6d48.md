Additionally, even if there were a direct connection between the two tables, a join would not accomplish what is desired. With a proper join, related information can be placed together on the same row. In this case, however, we are interested in showing orders and returns on separate rows. The UNION operator must be used to display data in this manner.

In essence, the UNION allows us to retrieve unrelated or partially related data in a single statement.

# ## Distinct and Non-Distinct Unions

There are actually two variations of the UNION operator: UNION and UNION ALL. There is only a slight difference between the two. The UNION operator eliminates all duplicate rows. The UNION ALL operator specifies that all rows will be included, even if they are duplicates.

The UNION operator eliminates duplicates in a manner similar to the DISTINCT keyword seen previously. Whereas DISTINCT applies to a single SELECT, the UNION eliminates duplicates in all SELECT statements combined via the UNION.

In the previous example with the Orders and Returns tables, there was no possibility of duplication, so it didn't matter which variation of the UNION was used. Here's an example that illustrates the difference. Let's say that we were only interested in the dates on which any order or return was issued. We don't want to see multiple rows for the same date. The following statement accomplishes this task.

```
```sql
SELECT
OrderDate AS 'Date'
FROM Orders
UNION
SELECT
ReturnDate as 'Date'
FROM Returns
ORDER BY Date
```
```

The resulting data is:

| Date |
|------|
| 2016-09-01 |
| 2016-09-02 |
| 2016-09-03 |
| 2016-09-10 |
| 2016-09-15 |
| 2016-09-28 |

Notice that there is only one row with the date 2016-09-15. Even though there is one row with 2016-09-15 in the Orders table and one row with 2016-09-15 in the Returns table, the UNION operator ensures that the 2016-09-15 date is listed only once.