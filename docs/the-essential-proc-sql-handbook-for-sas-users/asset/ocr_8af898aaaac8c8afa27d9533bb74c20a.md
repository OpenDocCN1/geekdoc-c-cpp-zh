The order in which the SELECT statements are presented must be carefully considered. The retrieved rows of all SELECT statements other than the first one are used only for comparison purposes. If the SELECT statements are reversed, a different result is achieved.

The next example presents the same query as shown on page 223. However, the SELECT expressions have been reversed. Clients 1001 and 2010 are both located in the United States, and, as such, they are retrieved by the first SELECT expression. These rows are then compared to the second rowset which contains clients 2010 and 8003. Only the clients retrieved from the first SELECT expression that are not also retrieved by the second SELECT expression meet the EXCEPT criteria. As a result, only client 1001 is reported.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Clients located in the United States';
TITLE2 'Who did not use USD or place order between
Jan 1 - Aug 30, 2004';
SELECT client.clientno as client, country
FROM bluesky.client, bluesky.address
WHERE client.clientno = address.clientno
and country = 'USA'
EXCEPT
SELECT orders.clientno as client, country
FROM bluesky.orders, bluesky.address
WHERE orders.clientno = address.clientno
and currency = 'USD'
and ord_date between '01JAN2004'd and '30AUG2004'd ;
```

| Clients located in the United States |
| Who did not use USD or place order between Jan 1 - Apr 30, 2004 |
| client | country |
| 1001 | USA |