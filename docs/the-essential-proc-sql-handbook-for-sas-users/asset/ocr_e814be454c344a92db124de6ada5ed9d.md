| Date | Client | Currency | Total Sale | Avg Quantity |
|---|---|---|---|---|
| 01FEB04 | 4008 | SGD | 969.20 | 57.50 |
| 01FEB04 | 8003 | CAD | 969.20 | 57.50 |
| 07MAR04 | 3007 | EUR | 675.00 | 45.00 |
| 10MAR04 | 8003 | USD | 29,907.50 | 175.00 |
| 10MAR04 | 4008 | SGD | 29,907.50 | 175.00 |
| 10MAR04 | 8003 | CAD | 29,907.50 | 175.00 |
| 10MAR04 | 7008 | EUR | 29,907.50 | 175.00 |
| 08APR04 | 4008 | SGD | 1,490.00 | 20.00 |
| 10APR04 | 6090 | EUR | 797.50 | 55.00 |
| 12APR04 | 7008 | EUR | 85,782.50 | 538.75 |
| 12APR04 | 5005 | AUD | 85,782.50 | 538.75 |
| 12APR04 | 2010 | USD | 85,782.50 | 538.75 |
| 12APR04 | 2010 | USD | 85,782.50 | 538.75 |
| 05MAY04 | 2010 | USD | 8,580.00 | 600.00 |
| 11MAY04 | 4008 | SGD | 2,150.00 | 25.00 |
| 12MAY04 | 3007 | EUR | 17,940.00 | 260.00 |

The SELECT statement in the next example is exactly the same as the one shown in the preceding example except that several columns are now included in the GROUP BY clause. Notice that in this report a separate set of summary statistics are calculated for each client and currency on a given order date.

```
```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT ord_date "Date", clientno "Client",
       currency "Currency",
       sum(totsale) format= comma10.2 "Total Sale" as total,
       mean(quantity) format= comma10.2 "Avg Quantity" as
       avgqty
FROM   bluesky.orders
WHERE  ord_date between '01JAN2004'd and '31MAY2004'd
GROUP BY ord_date, clientno, currency;
```
```