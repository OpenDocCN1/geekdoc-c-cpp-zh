table; some lies in the ORDERS table. Suppose the quality-control officer wants to compare the order date of a test to the date on which the final test result came in. This comparison requires some data from the ORDERS table and some from the RESULTS table. To satisfy needs such as these, you can create views that give you exactly the data you want in each case.

# From tables

For the marketing manager, you can create the view shown in Figure 6-1.

![](bbox=[0.13, 0.34, 0.78, 0.66])

The following statement creates the marketing manager's view:

```
CREATE VIEW ORDERS_BY_STATE
    (ClientName, State, OrderNumber)
AS SELECT CLIENT.ClientName, State, OrderNumber
    FROM CLIENT, ORDERS
    WHERE CLIENT.ClientName = ORDERS.ClientName ;
```

The new view has three columns: ClientName, State, and OrderNumber. ClientName appears in both the CLIENT and ORDERS tables and serves as the link between the two tables. The new view draws State information from the CLIENT table and takes the OrderNumber from the ORDERS table. In the