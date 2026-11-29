The result is:

| User Name |
| --- |
| Rakesh Gupta |

What makes this subquery correlated, as opposed to uncorrelated? The answer can be seen by looking at the subquery itself.

```
```
SELECT
SUM(TransactionAmount)
FROM Transactions
WHERE Users.UserID = Transactions.UserID
```
```

This subquery is correlated because it cannot be executed on its own. If run by itself, this subquery would produce an error because the Users.UserID column in the WHERE clause doesn't exist within the context of the subquery. To understand what's going on, it's helpful to look at the entire SELECT statement in a more general way:

```
```
SELECT
UserName AS 'User Name'
FROM Users
WHERE
SubqueryResult < 20
```
```

The subquery returns a *columnlist* with a single value, which we’re calling *SubqueryResult*. As a correlated subquery, the subquery must be evaluated for each user. Also, note that this type of subquery demands that it only returns a single row and a single value. The *SubqueryResult* couldn’t be evaluated if there were more than one row or value involved.

As before, you might ask whether a subquery is necessary, and once again the answer is no. Here's an equivalent statement that produces the same result:

```
```
SELECT
UserName AS 'User Name'
FROM Users
LEFT JOIN Transactions
ON Users.UserID = Transactions.UserID
GROUP BY Users.UserID, Users.UserName
HAVING SUM(TransactionAmount) < 20
```
```

Notice, however, that without a subquery, the equivalent statement now requires GROUP BY and HAVING clauses. The GROUP BY clause creates groups of users, and the HAVING clause enforces the requirement that each group must have transacted less than 20 dollars.