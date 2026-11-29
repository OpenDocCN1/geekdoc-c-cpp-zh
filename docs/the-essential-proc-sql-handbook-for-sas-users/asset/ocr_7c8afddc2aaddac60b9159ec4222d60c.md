The next example shows a SELECT statement that uses the NOT EXISTS operator to determine if there are any customers who have not placed an order between the dates shown. The inner and outer subqueries are related or correlated by the client number criteria in the WHERE clause of the subquery. The subquery still checks for the existence of orders in the orders table between the two dates. However, now the test for nonexistence is checked for each client number. As a result, each client who does not place an order between the indicated dates is assigned a FALSE result and passes the nonexistence test.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
TITLE1 'Clients who did not order books';
TITLE2 'Between January 1, 2004 and April 30, 2004';
SELECT    client.clientno, address.email
FROM      bluesky.address, bluesky.client
WHERE     not exists (SELECT *
                      FROM   bluesky.orders
                      WHERE  ord_date between '01JAN2004'D and
                             '30APR2004'D
                      AND  orders.clientno = client.clientno)
          AND address.clientno = client.clientno;
```

Clients who did not order books
Between January 1, 2004 and April 30, 2004

| clientno | email              |
|----------|--------------------|
| 1001     | eagleton@usa.com   |

**Tip:** Criteria built on either the EXISTS and NOT EXISTS operator can be part of a WHERE clause that includes other criteria.

The next figure gives a graphical representation of the processing of an EXISTS or NOT EXISTS test when a correlated subquery is used. The correlated subquery is processed first and retrieves a set of values. Next the outer query checks for the existence/nonexistence of a row in the subquery result set for each client number.