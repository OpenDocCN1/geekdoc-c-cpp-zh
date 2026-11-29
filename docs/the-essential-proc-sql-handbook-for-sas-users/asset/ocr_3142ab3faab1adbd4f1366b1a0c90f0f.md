**Tip:** The SELECT expression that occurs immediately before the UNION operator controls the columns to be output from the UNION operation. Priority is given to aliases and labels in the first SELECT clause. Aliases and labels in the second SELECT clause are used only if none are associated with expressions appearing in the first SELECT clause.

For comparison, the same query is written as a single SELECT statement joining the *address*, *client*, and *orders* tables in the next example. The WHERE clause criteria are much more complex than that shown in the previous example; as a result, they are more prone to errors. Notice that the DISTINCT keyword was added to the SELECT statement to eliminate duplicate records.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1   'Client orders in US dollars'
           'or Clients located in the USA';
TITLE2   'Between January 1, 2004 and August 30, 2004';
SELECT   DISTINCT orders.clientno, country,
        CASE(SUBSTR(put(orders.clientno,4.),4,1))
        when '0' then 'Discount = 7%'
        when '1' then 'No discount'
        else 'Discount = 5%'
        end LABEL='Client Category'
FROM     bluesky.address, bluesky.client, bluesky.orders
WHERE    address.clientno = client.clientno
        and orders.clientno = client.clientno
        AND (currency = 'USD'
        AND orders.ord_date
        between '01JAN2004'd and '30AUG2004'd)
        OR country = 'USA');
```

Client orders in US dollars or Clients located in the USA
Between January 1, 2004 and August 30, 2004

| clientNo | country | Client |
|:---------:|:-------:|:------:|
|          |         | Category |
| 1001     | USA     | No discount |
| 2010     | USA     | Discount = 7% |
| 8003     | Canada  | Discount = 5% |