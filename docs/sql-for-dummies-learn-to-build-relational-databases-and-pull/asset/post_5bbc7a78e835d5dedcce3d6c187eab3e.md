
The WHERE clause must meet the following two conditions:

- SaleDate must be greater than or equal to December 14, 2012.
- SaleDate must be less than or equal to December 20, 2012.

Only rows that record sales occurring during the week of December 14 meet both conditions. The query returns only these rows.

![](img/53aa434bb0522d8a751315156b105fa3_246_0.png)

Notice that the AND connective is strictly logical. This restriction can sometimes be confusing because people commonly use the word *and* with a looser meaning. Suppose, for example, that your boss says to you, “I’d like to retrieve the sales data for Ferguson and Ford.” He said, “Ferguson and Ford,” so you may write the following SQL query:

```sql
SELECT *
FROM SALES
WHERE Salesperson = 'Ferguson',
AND Salesperson = 'Ford';
```

Well, don’t take that answer back to your boss. The following query is more like what the big kahuna had in mind:

```sql
SELECT *
FROM SALES
WHERE Salesperson IN ( 'Ferguson', 'Ford' ) ;
```

The first query won’t return anything, because none of the sales in the SALES table were made by *both* Ferguson and Ford. The second query will return the information on all sales made by *either* Ferguson or Ford, which is probably what the boss wanted.

## OR

If any one of two or more conditions must be True to qualify a row for retrieval, use the OR logical connective, as in the following example:

```sql
SELECT InvoiceNo, SaleDate, Salesperson, TotalSale
FROM SALES
WHERE Salesperson = 'Ford'
OR TotalSale > 200 ;
```

This query retrieves all of Ford’s sales, regardless of how large, as well as all sales of more than $200, regardless of who made the sales.

## NOT

The NOT connective negates a condition. If the condition normally returns a True value, adding NOT causes the same condition to return a False value. If a condition normally returns a False value, adding NOT causes the condition to return a True value. Consider the following example:

```sql
SELECT InvoiceNo, SaleDate, Salesperson, TotalSale
FROM SALES
WHERE NOT (Salesperson = 'Ford');
```

This query returns rows for all sales transactions completed by salespeople other than Ford.

![](img/53aa434bb0522d8a751315156b105fa3_247_0.png)

When you use AND, OR, or NOT, sometimes the scope of the connective isn't clear. To be safe, use parentheses to make sure that SQL applies the connective to the predicate you want. In the preceding example, the NOT connective applies to the entire predicate (Salesperson = 'Ford').

## GROUP BY Clauses

Sometimes, rather than retrieving individual records, you want to know something about a group of records. The GROUP BY clause is the tool you need.

Suppose you are the sales manager of another location, and you want to look at the performance of your sales force. If you do a simple SELECT, such as the following query:

```sql
SELECT InvoiceNo, SaleDate, Salesperson, TotalSale
FROM SALES;
```

you receive a result similar to that shown in Figure 10-1.

This result gives you some idea of how well your salespeople are doing because so few total sales are involved. However, in real life, a company would have many more sales — and it wouldn't be so easy to tell whether sales objectives were being met. To do the real analysis, you can combine the GROUP BY clause with one of the aggregate functions (also called set functions) to get a quantitative picture of sales performance. For example, you can see which salesperson is selling more of the profitable high-ticket items by using the average (AVG) function as follows:

```sql
SELECT Salesperson, AVG(TotalSale)
FROM SALES
GROUP BY Salesperson;
```

![](img/53aa434bb0522d8a751315156b105fa3_248_0.png)

Figure 10-1: A result set for retrieval of sales from 12/01/2012 to 12/07/2012.

The result of this query, when run on Microsoft Access 2013 is shown in Figure 10-2. Running the query with a different database management system would retrieve the same result, but might appear a little different.

![](img/53aa434bb0522d8a751315156b105fa3_248_1.png)

Figure 10-2: Average sales for each salesperson.

As shown in Figure 10-2, the average value of Bennett's sales is considerably higher than that of the other two salespeople. You compare total sales with a similar query:

```sql
SELECT Salesperson, SUM(TotalSale)
FROM SALES
GROUP BY Salesperson;
```

This query gives the result shown in Figure 10-3.

Bennett also has the highest total sales, which is consistent with having the highest average sales.

![](img/53aa434bb0522d8a751315156b105fa3_249_0.png)

Figure 10-3: Total sales for each salesperson.

## HAVING Clauses

You can analyze the grouped data further by using the HAVING clause. The HAVING clause is a filter that acts similar to a WHERE clause, but on groups of rows rather than on individual rows. To illustrate the function of the HAVING clause, suppose the sales manager considers Bennett to be a class by himself. His performance distorts the overall data for the other salespeople. (Aha — a curve-wrecker!) You can exclude Bennett’s sales from the grouped data by using a HAVING clause as follows:

```sql
SELECT Salesperson, SUM(TotalSale)
FROM SALES
GROUP BY Salesperson
HAVING Salesperson <> 'Bennett';
```

This query gives you the result shown in Figure 10-4. Only rows where the salesperson is not Bennett are considered.

![](img/53aa434bb0522d8a751315156b105fa3_249_1.png)

Figure 10-4: Total sales for all salespeople except Bennett.

## ORDER BY Clauses

Use the ORDER BY clause to display the output table of a query in either ascending or descending alphabetical order. Whereas the GROUP BY clause gathers rows into groups and sorts the groups into alphabetical order, ORDER BY sorts individual rows. The ORDER BY clause must be the last clause that you specify in a query. If the query also contains a GROUP BY clause, the clause first arranges the output rows into groups. The ORDER BY clause then sorts the rows within each group. If you have no GROUP BY clause, then the statement considers the entire table as a group, and the ORDER BY clause sorts all its rows according to the column (or columns) that the ORDER BY clause specifies.

To illustrate this point, consider the data in the SALES table. The SALES table contains columns for InvoiceNo, SaleDate, Salesperson, and TotalSale. If you use the following example, you see all the data in the SALES table — but in an arbitrary order:

```sql
SELECT * FROM SALES ;
```

In one implementation, this may be the order in which you inserted the rows in the table; in another implementation, the order may be that of the most recent updates. The order can also change unexpectedly if anyone physically reorganizes the database. That’s one reason it’s usually a good idea to specify the order in which you want the rows. You may, for example, want to see the rows in order by the SaleDate like this:

```sql
SELECT * FROM SALES ORDER BY SaleDate ;
```

This example returns all the rows in the SALES table in order by SaleDate.

![](img/53aa434bb0522d8a751315156b105fa3_250_0.png)

For rows with the same SaleDate, the default order depends on the implementation. You can, however, specify how to sort the rows that share the same SaleDate. You may want to see the sales for each SaleDate in order by InvoiceNo, as follows:

```sql
SELECT * FROM SALES ORDER BY SaleDate, InvoiceNo ;
```

This example first orders the sales by SaleDate; then for each SaleDate, it orders the sales by InvoiceNo. But don’t confuse that example with the following query:

```sql
SELECT * FROM SALES ORDER BY InvoiceNo, SaleDate ;
```

This query first orders the sales by InvoiceNo. Then for each different InvoiceNo, the query orders the sales by SaleDate. This probably won’t yield the result you want, because it’s unlikely that multiple sale dates will exist for a single invoice number.

The following query is another example of how SQL can return data:

```sql
SELECT * FROM SALES ORDER BY Salesperson, SaleDate ;
```

This example first orders by Salesperson and then by SaleDate. After you look at the data in that order, you may want to invert it, as follows:

```sql
SELECT * FROM SALES ORDER BY SaleDate, Salesperson ;
```

This example orders the rows first by SaleDate and then by Salesperson.

All these ordering examples are in ascending (ASC) order, which is the default sort order. The last SELECT shows sales first — and, within a given date, shows sales for 'Adams' before 'Baker'. If you prefer descending (DESC) order, you can specify this order for one or more of the order columns, as follows:

```sql
SELECT * FROM SALES ORDER BY SaleDate DESC, Salesperson ASC ;
```

This example specifies a descending order for sale dates, showing the more recent sales first, and an ascending order for salespeople, putting them in alphabetical order. That should give you a better picture of how Bennett's performance stacks up against that of the other salespeople.

## Limited FETCH

Whenever the ISO/IEC SQL standard is changed, it is usually to expand the capabilities of the language. This is a good thing. However, sometimes when you make such a change you cannot anticipate all the possible consequences. This happened with the addition of limited FETCH capability in SQL:2008.

The idea of the limited FETCH is that although a SELECT statement may return an indeterminate number of rows, perhaps you care only about the top three or perhaps the top ten. Pursuant to this idea, SQL:2008 added syntax shown in the following example:

```sql
SELECT Salesperson, AVG(TotalSale)
FROM SALES
GROUP BY Salesperson
ORDER BY AVG(TotalSale) DESC
FETCH FIRST 3 ROWS ONLY;
```

That looks fine. You want to see who your top three salespeople are in terms of those who are selling mostly high priced products. However, there is a
