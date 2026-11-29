
Table name: ADDRESS

| clientno | address | country |
| --- | --- | --- |
| 1001 | 6015 Pine Street | USA |
| 2010 | 951 South King Drive | USA |
| 3007 | 200 Trinity St. | UK |
| 4008 | 6D Lor Ampas | Singapore |
| 5005 | 102S North Terrace | Australia |
| 6090 | Flemmingstr. 270 | Germany |
| 7008 | 190 rue de l'Arc de Triomphe | France |
| 8003 | 359 T 41st at Dunbar | Canada |

Table name: CLIENT

| clientno | company |
| --- | --- |
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Singapore |
| 5005 | University of Adelaide |
| 6090 | Heymann's |
| 7008 | Cosmos 2000 |
| 8003 | Lawrence Books |

Cartesian product or cross-join is generated

|  | clientno | company | country | address |
| --- | --- | --- | --- | --- |
| First Result Set | 1001 | University of Texas | USA | 6015 Pine Street |
|  | 2010 | Chicago State University | USA | 951 South King Drive |
| Second Result Set | 1001 | University of Texas | USA | 200 Trinity St. |
|  | 2010 | Chicago State University | USA | 200 Trinity St. |
|  | 3007 | Heffers Booksellers | UK | 200 Trinity St. |
|  | 4008 | National University of Singapore | Singapore | 200 Trinity St. |
|  | 5005 | University of Adelaide | Australia | 200 Trinity St. |
|  | 6090 | Heymann's | Germany | 200 Trinity St. |
|  | 7008 | Cosmos 2000 | France | 200 Trinity St. |
|  | 8003 | Lawrence Books | Canada | 200 Trinity St. |

If the query is rewritten in one of two ways as shown in the next example, only three rows are reported when the query is run.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\*";
SELECT c.company, a.address
FROM bluesky.client c, bluesky.address a
WHERE c.clientno = a.clientno and country = 'USA'
or c.clientno=a.clientno and country = 'UK';

SELECT c.company, a.address
FROM bluesky.client c, bluesky.address a
WHERE c.clientno = a.clientno and (country = 'USA' or country = 'UK');
```

| company | address |
| --- | --- |
| University of Texas | 6015 Pine Street |
| Chicago State University | 951 South King Drive |
| Heffers Booksellers | 200 Trinity St. |

For comparison, the query has also been rewritten as a DATA step in the next example.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\*";
PROC sort data=bluesky.address;
by clientno;

DATA MERGEALL;
MERGE bluesky.client (in=in1)
bluesky.address (in=in2);
BY clientno;
if (country='USA' or country='UK') and (in1 and in2);

PROC print noobs;
var company address;
RUN;
```

The next example illustrates an equijoin. The **WHERE** clause contains a join expression linking the product code column in the *stock* table to the product code column in the *orders* table. In this query, another criterion is added to the **WHERE** clause, restricting the retrieved rows to those with a category of arts or general. The report includes repeated books because product codes in the *stock* table may be repeated for different dates or clients in the *orders* table.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 "All general and arts books for which there are orders";

SELECT orders.prodcode "Product Code" format= $15.,
stock.category "Category" format= $10.,
stock.title "Title" format= $40.
FROM bluesky.stock, bluesky.orders
WHERE stock.prodcode = orders.prodcode
AND stock.category IN ('arts', 'general')
ORDER BY stock.category, stock.title;
```

All general and arts books for which there are orders

| Product Code | Category | Title |
| --- | --- | --- |

**Tip:** GROUP BY, HAVING, INTO, and ORDER BY clauses are all allowed in queries that include table joins.

In the following example we have the same query, but with a slightly different format. In this SELECT statement, aliases have been assigned to each table listed in the FROM clause. The use of aliases is optional, but it can make for an easier query to write. Notice that our WHERE clause is using an OR logical operator to construct the category criterion. The SELECT clause has been modified to include the DISTINCT keyword so that books ordered more than once will be included in the result set only once. Finally, the positional form of the ORDER BY clause has been included rather than the column name.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";
TITLE1 'All general and arts books for which there are orders';
SELECT DISTINCT o.prodcode "Product Code" format=$15.,
       s.category "Category" format=$10.,
       s.title "Title" format=$40.
FROM bluesky.stock s, bluesky.orders o
WHERE s.prodcode = o.prodcode
  AND (s.category = 'arts' OR s.category = 'general')
ORDER BY 2, 3;
```

| Product Code | Category | Title |
| :--- | :--- | :--- |
| 300678 | arts | Decorative Arts |
| 300289 | arts | Democracy in America |
| 300456 | arts | The Ultimate Philosophy |
| 300680 | arts | The Underground Economy |
| 600489 | general | Mountaineering Skills |
| 600125 | general | The Maestro |
| 600780 | general | Women Writers |

**Tip:** The use of parentheses is recommended when there are both join expressions and other criteria in a WHERE clause. This is especially true when combinations of AND and OR logical operators are part of the criteria.

In each of the above examples, only two tables have been joined. Both PROC SQL and the DATA step MERGE statement allow for multiple table joins. However, several DATA steps would be required to create such a statement, each preceded by an appropriate PROC SORT.

The next example shows an equijoin between four tables in PROC SQL. Take careful notice of the join criteria. Two columns of the orders table are used in the joins. The stock and orders tables are joined by product code (prodcode) and the orders and client tables are joined by the client number (clientno) in the same statement.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore";

TITLE1 'Book Orders - First Quarter 2004';

SELECT client.company "Company" format= $30.,
address.city "City" format= $15.,
orders.ord_date "Order Date" ,
stock.title "Title" format= $30.

FROM bluesky.client, bluesky.address,
bluesky.orders, bluesky.stock

WHERE stock.prodcode=orders.prodcode
AND client.clientno=address.clientno
AND orders.clientno=client.clientno
AND ord_date between '01JAN2004'd and '30MAR2004'd

ORDER BY client.company, orders.ord_date;
```

Book Orders - First Quarter 2004

| Company | City | Order Date | Title |
| --- | --- | --- | --- |
| Cosmos 2000 | Paris | 10MAR04 | Science of Biology |
| Heffers Booksellers | Cambridge | 07MAR04 | Science and Technology |
| Lawrence Books | Vancouver | 01FEB04 | The Maestro |
| Lawrence Books | Vancouver | 10MAR04 | Medical Education in School |
| Lawrence Books | Vancouver | 10MAR04 | Computer: Beginners Guide |
| National University of Singapo | Singapore | 01FEB04 | Women Writers |
| National University of Singapo | Singapore | 10MAR04 | The Maestro |

**Tip:** Complex queries can be easier to understand if space is included between SELECT statement clauses.

Compare the PROC SQL example above with the DATA step statements and procedures required to accomplish the same task shown in the next example.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

PROC sort data=bluesky.client;
by clientno;

PROC sort data=bluesky.address;
by clientno;

DATA clntadd (keep=clientno company city);
MERGE bluesky.client (in=in1)
bluesky.address (in=in2);
BY clientno;
if in1 and in2;

PROC SORT data=bluesky.stock;
by prodcode;

PROC SORT data=bluesky.orders;
by prodcode;

DATA stkorder(keep=ord_date clientno title);
MERGE bluesky.stock (in=in1)
bluesky.orders (in=in2);
BY prodcode;
if in1 and in2;
if ord_date >= '01JUN2004'd and ord_date <= '30MAR2004'd;

PROC SORT data=stkorder;
by clientno;

PROC SORT data=clntadd;
by clientno;

DATA final;
MERGE stkorder (in=in1)
clntadd (in=in2);
BY clientno;
if in1 and in2;

PROC SORT data=final;
by company ord_date;

PROC print noobs;
var company city ord_date title;
RUN;
```

Let's take a closer look at the mechanics of the join shown in the above example. The tables shown in the following figure represent selected portions of each of the tables that are used in the join. The client number (clientno) is common to the *orders*, *client*, and *address* tables and can be used to join those tables. The product code (prodcode), common to the *orders* and *stock* tables, is used to join the *orders* and *stock* tables. Notice that the *orders* table is joined twice, using two different columns, prodcode, and clientno to link the *orders* table to the *stock* and *client* tables.

The SQL optimizer determines an execution plan for the query which sets out the order in which the joins are processed and the method used for each join based on cost-efficiency. The following occurs in the join process; however, the order in which the SQL optimizer elects to process them may differ from that described:

- Each value in the clientno column of the *client* table is checked against the values in the clientno column of the *address* table. Matching rows are combined to form a single internal table with columns from both the *address* and *client* tables. In the tables below, only the rows for client numbers 2010, 3007, and 4008 are linked.

- Each value in the clientno column of the *orders* table is checked against the values in the clientno column of the *client* table. Matching rows are combined to form a single internal table with columns from both the *client* and *orders* tables. In the tables below, only the rows for client numbers 4008 and 3007 are linked.

- The prodcode column values in the *orders* table are compared to each prodcode value in the *stock* table, joining rows with matching values together. In the tables below, only the rows for product code numbers 100345 and 100406 are linked.

- Finally, the combined *stock-orders* table and the combined *client-orders-address* table are compared, linking rows with matching clientno values. Only those rows from all tables that meet all of the join conditions are reported. In the tables below, only a single row meets all of the join conditions: clientno 3007, Heffers Booksellers in Cambridge, ordering product 100406.

The SQL optimizer evaluates whether a MERGE, INDEX, or HASH join method provides the best performance for each join. An execution plan, specifying the order of the joins, join method, and other aspects of the join process is developed by the optimizer. To view the execution plan, invoke PROC SQL with the _METHOD option. Information on the SQL optimizer and the interpretation of execution plans is included in Chapter 6, “Creating and Managing Tables and Views.”
