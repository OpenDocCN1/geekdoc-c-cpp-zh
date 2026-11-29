The Orders table has these values:

| OrderID | CustomerID | OrderDate | OrderAmount |
|---|---|---|---|
| 1 | 1 | 2016-09-01 | 10.00 |
| 2 | 1 | 2016-09-02 | 12.50 |
| 3 | 2 | 2016-09-03 | 18.00 |
| 4 | 3 | 2016-09-15 | 20.00 |

The Refunds table has these values:

| RefundID | OrderID | RefundDate | RefundAmount |
|---|---|---|---|
| 1 | 1 | 2016-09-02 | 5.00 |
| 2 | 3 | 2016-09-18 | 18.00 |

Notice that only three out of the four customers have placed orders. Likewise, only two refunds have been issued for the four orders placed.

# Left Joins

Let's now create a SELECT statement that joins all three tables together using a LEFT JOIN:

```
SELECT 
  Customers.FirstName AS 'First Name', 
  Customers.LastName AS 'Last Name', 
  Orders.OrderDate AS 'Order Date', 
  Orders.OrderAmount AS 'Order Amt', 
  Refunds.RefundDate AS 'Refund Date', 
  Refunds.RefundAmount AS 'Refund Amt' 
FROM Customers 
LEFT JOIN Orders 
  ON Customers.CustomerID = Orders.CustomerID 
LEFT JOIN Refunds 
  ON Orders.OrderID = Refunds.OrderID 
ORDER BY Customers.LastName, Customers.FirstName, Orders.OrderDate
```

The resulting data looks like:

| First Name | Last Name | Order Date | Order Amt | Refund Date | Refund Amt |
|---|---|---|---|---|---|
| Sara | Davis | 2016-09-01 | 10.00 | 2016-09-02 | 5.00 |
| Paul | Johnson | 2016-09-15 | 20.00 | NULL | NULL |
| Samuel | Martinez | NULL | NULL | NULL | NULL |
| Rumi | Shah | 2016-09-02 | 12.50 | NULL | NULL |
| Rumi | Shah | 2016-09-03 | 18.00 | 2016-09-18 | 18.00 |