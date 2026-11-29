**Tip:** Labels of more than 32 characters can be associated with columns at the time the table is created. If you want to associate an ANSI reserved word with your column, it is better to use it as a label than the column name.

In the chapters presented thus far, labels and formats for the columns have been assigned in the SELECT clause used to generate reports. The next example includes a simple SELECT statement that reports the order details for client 1001. The column labels and formats included in the SELECT clause are applied to the report as can be seen in the example.

```
```sql
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

TITLE1 'Order information for client 1001';

SELECT PRODCODE 'Product Code',
       ord_date 'Order Date' format=DATE10.,
       quantity 'Quantity',
       totsale 'Total Sale' format=dollar10.2,
       currency 'Currency',
       delCode 'Delivery Code',
       clientNo 'Client Number',
       invoice 'Invoice'
   FROM bluesky.orders
   WHERE clientno = 1001;
```
```

Order information for client 1001

| Product Code | Order Date | Quantity | Total Sale | Currency | Delivery Code | Client Number | Invoice |
|---|---|---|---|---|---|---|---|
| 300456 | 07FEB2003 | 300 | $2,850.00 | USD | UPS | 1001 | 030207-01 |
| 300680 | 06MAY2003 | 150 | $2,175.00 | USD | EXE | 1001 | 030506-01 |
| 400178 | 06MAY2003 | 500 | $32,875.00 | USD | UPS | 1001 | 030506-01 |
| 500120 | 06MAY2003 | 600 | $20,700.00 | USD | UPS | 1001 | 030506-01 |
| 500120 | 06SEP2003 | 1000 | $34,500.00 | USD | UPS | 1001 | 030906-01 |

However, it is possible to assign a set of labels and formats to all of the columns in the table at the time the table is created. This eliminates the need to specify formats and labels in the SELECT clause of a query.