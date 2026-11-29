Chapter 5 Working with Two or More Tables 223

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
TITLE1  'Client orders in US dollars';
TITLE2  'For clients located outside of the USA';
         SELECT    orders.clientno as client, country
         FROM      bluesky.orders, bluesky.address
         WHERE     orders.clientno=address.clientno
                   AND currency = 'USD'
                   AND ord_date between '01JAN2004'd and
                                 '30AUG2004'd
    EXCEPT
         SELECT  client.clientno as client, country
         FROM    bluesky.client, bluesky.address
         WHERE   client.clientno = address.clientno
                   AND country ='USA' ;
```

Client orders in US dollars 
For clients located outside of the USA 

| client | country |
| :----- | :----- |
| Canada | |

The logic applied to the processing of this SELECT statement appears straightforward, but many errors occur in the use of the EXCEPT operator. The query has been broken into two independent SELECT statements to show precisely which rows are compared by the EXCEPT operator. In the next example the first SELECT expression run as an independent SELECT statement returns all clients who placed an order in US currency between two dates. Two clients are retrieved; each is reported more than once because multiple product orders were placed by the clients during the specified period. The order date (ord_date) and product code (prodcode) have been included for clarity.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1  'Client orders in US dollars';

SELECT    orders.clientno as client, country, ord_date, prodcode
FROM      bluesky.orders, bluesky.address
WHERE     orders.clientno=address.clientno
          AND currency = 'USD'
          AND ord_date between '01JAN2004'd and '30AUG2004'd;
```