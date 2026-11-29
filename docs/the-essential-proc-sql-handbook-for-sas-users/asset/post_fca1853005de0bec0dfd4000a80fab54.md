
In the next example, different aliases have been added to the client column in each SELECT expression; however, the labels for corresponding columns are the same. The orders and client tables have all been assigned aliases, but the address table has not. The table qualifier added to the country columns causes these columns to be reported separately although the column names and aliases are the same. The client columns are reported separately because each column has been assigned a different alias.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Client orders in US dollars or Clients located in the USA';

SELECT o.clientno as client1 "Client", address.country "Country"
FROM   bluesky.orders o, bluesky.address
WHERE  o.clientno=address.clientno
       AND currency = 'USD'
       AND ord_date between '01JAN2004'd and '30AUG2004'd

OUTER UNION CORR

SELECT c.clientno as client2 "Client", address.country "Country"
FROM   bluesky.client c, bluesky.address
WHERE  c.clientno = address.clientno
       AND address.country ='USA' ;
```

|  | client1 | Country | client2 | Country |
|---|---|---|---|---|
|  | 2010 | USA | . | . |
|  | 2010 | USA | . | . |
|  | 2010 | USA | . | . |
|  | 2010 | USA | . | . |
|  | 8003 | Canada | . | . |
|  | . | . | 1001 | USA |
|  | . | . | 2010 | USA |

**Tip:** If two columns in different tables have the same name, SAS will treat them as a common column as long as table qualifiers have not been added. If different aliases are assigned to each column, they will no longer be treated as a common column.

The first-level name or table-qualifier is required if a column exists in two or more tables listed in the FROM clause of a SELECT statement. In such a case, you cannot avoid adding a table qualifier to the columns in your SELECT clause.

My advice is to always add matching aliases to the columns you wish to overlay to avoid problems.

## EXCEPT operator

*General form:*

```
EXCEPT <ALL> <CORRESPONDING|CORR>
```

The UNION operator described above combines the results from two SELECT expressions. The EXCEPT operator, however, is used to compare the rows returned from two or more SELECT expressions and generate a result set containing only those rows that are not in common.

If the CORR keyword is added to the EXCEPT operator, the query is processed as described for the UNION CORR operator in the previous section. The CORR keyword directs SAS to use the name of each column rather than its position in the SELECT clause when determining which columns are to be compared.

The next example contains a slightly modified version of the SELECT expression shown in the “OUTER UNION operator” section above. In this case, however, the EXCEPT operator is used between the two SELECT expressions. The use of the EXCEPT operator limits the result set to those clients not located in the United States who placed an order in US currency between January 1, 2004, and August 30, 2004.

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
|---|---|
| Canada |  |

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

| client | country | ord_date | prod_code |
|---|---|---|---|
| 2010 | USA | 07JUN04 | 500127 |
| 2010 | USA | 05MAY04 | 600125 |
| 2010 | USA | 12APR04 | 200145 |
| 2010 | USA | 12APR04 | 400128 |
| 8003 | Canada | 10MAR04 | 500500 |

The second `SELECT` expression retrieves all clients located in the United States. If it is run separately, it generates the results shown in this example.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1 'Clients located in the United States';

SELECT client.clientno as client, country
FROM bluesky.client, bluesky.address
WHERE client.clientno = address.clientno
and country = 'USA';
```

| client | country |
|---|---|
| 1001 | USA |
| 2010 | USA |

Now consider what happens when the two `SELECT` expressions are joined by an EXCEPT operator. The retrieved rows for client 2010 are common to both row sets; therefore, this client is not included in the final result set. Client 8003 is located in Canada, and it is not included in the row set of the second `SELECT` expression; therefore, it meets the criteria. However, why is client 1001 included in the final result set? The rowset generated by the second `SELECT` expression is used only to set the criteria that rows retrieved from the first `SELECT` expression must pass. None of the rows retrieved by the second `SELECT` expression is passed to the result set.

The order in which the SELECT statements are presented must be carefully considered. The retrieved rows of all SELECT statements other than the first one are used only for comparison purposes. If the SELECT statements are reversed, a different result is achieved.

The next example presents the same query as shown on page 223. However, the SELECT expressions have been reversed. Clients 1001 and 2010 are both located in the United States, and, as such, they are retrieved by the first SELECT expression. These rows are then compared to the second rowset which contains clients 2010 and 8003. Only the clients retrieved from the first SELECT expression that are not also retrieved by the second SELECT expression meet the EXCEPT criteria. As a result, only client 1001 is reported.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'Clients located in the United States';
TITLE2 'Who did not use USD or place order between Jan 1 - Aug 30, 2004';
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

Clients located in the United States
Who did not use USD or place order between Jan 1 - Aug 30, 2004

| client | country |
|---|---|
| 1001 | USA |

### ALL keyword

If the ALL keyword is added to the EXCEPT operator, the processing of the query is altered. The resulting rowset of the first SELECT expression is still compared to the rowset generated by the second SELECT expression. However, not all rows in the first rowset with a matching value in the second rowset are eliminated; instead the number of matched rows between the first and second rowset becomes important. Each matched pair of rows from the two rowsets are eliminated and rows in the first rowset without a matched row in the second rowset is passed to the result set.

The next example presents the same query shown on page 223. But now the ALL keyword has been added to the EXCEPT operator. If you compare these results to those of the earlier query, you will notice that both clients 2010 and 8003 are now reported. Client 8003 is included in the output because it does not have a matching entry in the second rowset. On the other hand, client 2010 is found in both rowsets; four rows for this client appear in the first rowset and one row appears in the second. Only the single matched pair of rows for client 2010 in the first and second rowset is eliminated from the result set. The remaining three rows are unmatched and pass to the result set.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

TITLE1 'Client orders in US dollars';
TITLE2 'For clients located outside of the USA';

SELECT orders.clientno as client, country
FROM bluesky.orders, bluesky.address
WHERE orders.clientno=address.clientno
AND currency = 'USD'
AND ord_date between '01JAN2004'd and
'30AUG2004'd
EXCEPT all
SELECT client.clientno as client, country
FROM bluesky.client, bluesky.address
WHERE client.clientno = address.clientno
AND country = 'USA';
```
