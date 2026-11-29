Set and join operations each have advantages and disadvantages. In the former example each SELECT statement includes a single join operation, and the criteria in the WHERE clause are therefore not as complex. But the repetition of the CASE expression makes it more cumbersome. In the latter example the query is more concise but the WHERE clause is complex. The combination of AND and OR operators can be tricky, and the need for the DISTINCT keyword is not immediately obvious.

**Tip:** Generally I use SET operations when the columns involved do not require manipulation. I also use them when I have complex criteria that differ for each table.

# ALL keyword

The ALL keyword alters the handling of duplicate rows. By default, a union operation eliminates duplicate rows in the result set. If the ALL keyword is added, all rows in the row sets used in the union operation are included in the result set. All other aspects of the union operation remain unchanged. The example below includes an earlier query, modified to include the ALL keyword and the result set produced by the query.

```
```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Client orders in US dollars or Clients located in the USA';
TITLE2 'Between January 1, 2004 and August 30, 2004';
SELECT  orders.clientno 'Client', country 'Country',
        CASE(SUBSTR(put(orders.clientno,4,),4,1))
            when '0' then 'Discount = 7%'
            when '1' then 'No discount'
            else 'Discount = 5%'
        end
FROM    bluesky.orders, bluesky.address
WHERE   orders.clientno = address.clientno
AND     currency = 'USD'
AND     ord_date between '01JAN2004'd and '30AUG2004'd
UNION ALL
SELECT  client.clientno 'Client Number', country 'Cntry',
        CASE(SUBSTR(put(client.clientno,4,),4,1))
            when '0' then 'Discount = 7%'
            when '1' then 'No discount'
            else 'Discount = 5%'
        end LABEL='Client Category'
FROM    bluesky.client, bluesky.address
WHERE   client.clientno = address.clientno
AND     country ='USA';
```
```