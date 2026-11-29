```
```sql
CREATE VIEW recent_orders as
    SELECT prodcode "Product Code" , ord_date "Order Date" ,
           quantity "Quantity", totsale "Total Sale", currency
           "Currency",
           delcode "Delivery Code" ,clientno "Client Number"
    FROM   sqlsrvr.orders
           (DBCONDITION= "WHERE ord_date > '01JAN2004'"
            sasdatefmt=(ord_date='date9.'))
    USING LIBNAME sqlsrvr ODBC datasrc='bluesky' user=wayne
           password=john;

    SELECT *
    FROM   recent_orders;
```
```

| Product Code | Order Date | Quantity | Total Sale | Currency | Delivery Code | Client Number |
|---|---|---|---|---|---|---|
| 600125 | 10MAR2004 | 100 | 1250 | SGD | EXP | 4008 |
| 200507 | 08APR2004 | 20 | 1490 | SGD | EXP | 4008 |
| 300456 | 10APR2004 | 55 | 797.5 | EUR | EXP | 6090 |
| 200145 | 12APR2004 | 700 | 39375 | USD | EXE | 2010 |

Tip: If DBCONDITION is specified, both DBINDEX and DBKEY are ignored.