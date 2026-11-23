
## SQL Code

```sql
PROC SQL;
   SELECT prodnum, prodname, prodtype
   FROM PRODUCTS
   WHERE NOT EXISTS
      (SELECT *
       FROM INVOICE
       WHERE PRODUCTS.prodnum = INVOICE.prodnum );
QUIT;
```

- 1. The (inner) subquery receives its value(s) from the main (outer) query. With the value(s), the subquery runs and passes the results back to the main query where the WHERE clause and the NOT EXISTS condition are processed.
- 2. The inner query selects matching product and invoice information and passes it to the outer query.

## Results

| Product Number | Product Name | Product Type |
|---|---|---|
| 1700 | Travel Laptop | Laptop |
| 2102 | Digital Cell Phone | Phone |
| 2200 | Office Phone | Phone |
| 5003 | Wordprocessor Software | Software |
| 5004 | Graphics Software | Software |

Correlated subqueries are useful for placing restrictions on the results of an entire query with a HAVING clause (or, when combined with a GROUP BY clause, of an entire group). Suppose that you want to know which manufacturers have more than one invoiced product.

In the next example, the subquery compares the manufacturer number in the PRODUCTS table with the manufacturer number in the INVOICE table. A HAVING clause and a COUNT function are specified to select all manufacturers with two or more invoices. Because an aggregate (summary) function is used in an optional HAVING clause, a GROUP BY clause is not needed to select the manufacturers with two or more invoices. An EXISTS condition is specified in the outer query's WHERE clause to capture only those manufacturers that match the subquery.

## SQL Code

```sql
PROC SQL;
   SELECT prodnum, prodname, prodtype
   FROM PRODUCTS
   WHERE EXISTS
      (SELECT *
       FROM INVOICE
       WHERE PRODUCTS.manunum = INVOICE.manunum
       HAVING COUNT(*) > 1);
QUIT;
```

The (inner) subquery receives its value(s) from the main (outer) query. With the value(s), the subquery runs and passes the results back to the main query where the WHERE clause and the EXISTS condition are processed.

The inner query specifies a HAVING clause in order to subset manufacturers with two or more invoices.

## Results

| Product Number | Product Name | Product Type |
|---|---|---|
| 5001 | Spreadsheet Software | Software |
| 5002 | Database Software | Software |
| 5003 | Wordprocessor Software | Software |
| 5004 | Graphics Software | Software |

## Set Operations

Now that you have seen how tables are combined with join queries and subqueries, let's look at another type of complex query. The SQL procedure provides users with several table operators: INTERSECT, UNION, OUTER UNION, and EXCEPT, which are commonly referred to as set operators. In contrast to joins and subqueries where query results are combined horizontally, the purpose of each set operator is to combine or concatenate query results vertically. Essentially, set operators construct compound queries by combining the result sets of two or more queries.

## Rules for Set Operators

Set operators adhere to basic rules of operation.

- 1. If a SELECT statement consists of more than one set operator, set operators will be applied in the order specified.
- 2. By default, duplicate rows are eliminated from the results.
- 3. To allow duplicates, the ALL option must be specified with a set operator.
- 4. Arguments are evaluated from left to right.
- 5. Set operators can be used in
  - a. Queries
  - b. Subqueries
  - c. Derived tables
  - d. View definitions
  - e. INSERT with SELECT clause

## Set Operators and Precedence

Set operators adhere to an order of precedence. The following precedence rules apply:

- 1. When more than one set operator is specified, each is applied in the order specified:
  - a. Top to bottom
  - b. Left to right
- 2. The default order of precedence for processing set operators follows:
  - a. INTERSECT
  - b. UNION and/or EXCEPT
  - c. When parentheses are specified, the default order of precedence can be altered.

## Accessing Rows from the Intersection of Two Queries

The INTERSECT operator creates query results that consist of all the unique rows from the intersection of the two queries. Put another way, the intersection of two queries (A and B) is represented by C, which indicates that the rows that are produced occur in both A and in B. As Figure 7.1 shows, the intersection of both queries is represented in the shaded area (C).

## Figure 7.1: Intersection of Two Queries

![](img/35fc29006f7296688c128c185681e324_294_0.png)

To see all products that cost less than $300.00 and product types classified as “phone”, you could construct a simple query with a WHERE clause or specify the intersection of two separate queries. The next example illustrates a simple query that specifies a WHERE clause to display phones that cost less than $300.00.

## SQL Code

```sql
PROC SQL;
SELECT *
FROM PRODUCTS
WHERE prodcost < 300.00 AND
      prodtype = 'Phone';
QUIT;
```

## Results

| Product Number | Product Name | Manufacturer Number | Product Type | Product Cost |
|---|---|---|---|---|
| 2101 | Analog Cell Phone | 210 | Phone | $35.00 |
| 2102 | Digital Cell Phone | 210 | Phone | $175.00 |
| 2200 | Office Phone | 220 | Phone | $130.00 |

The INTERSECT approach can be constructed to produce the same results as in the previous example. The INTERSECT process assumes that the tables in each query are structurally identical to each other. It overlays the columns from both queries based on position in the SELECT statement. Should you attempt to intersect two queries with different table structures, the process might fail due to differing column types, or the results might contain data integrity issues.

The most significant distinction between the two approaches, and one that might affect large table processing, is that the first query example (using the AND operator) takes less time to process: 0.05 seconds versus 0.17 seconds for the second approach (using the INTERSECT operator). The next example shows how the INTERSECT operator achieves the same result less efficiently.

## SQL Code

```sql
PROC SQL;
SELECT *  ①
FROM PRODUCTS
WHERE prodcost < 300.00
INTERSECT  ②
SELECT *  ①
FROM PRODUCTS
WHERE prodtype = "Phone";
QUIT;
```

- ① It is assumed that the tables in both queries are structurally identical because the wildcard character “*” is specified in the SELECT statement.
- ② The INTERSECT operator produces rows that are common to both queries.

## Results

| Product Number | Product Name | Manufacturer Number | Product Type | Product Cost |
|---|---|---|---|---|
| 2101 | Analog Cell Phone | 210 | Phone | $35.00 |
| 2102 | Digital Cell Phone | 210 | Phone | $175.00 |
| 2200 | Office Phone | 220 | Phone | $130.00 |

## Accessing Rows from the Combination of Two Queries

The UNION operator preserves all of the unique rows from the combination of queries. The result is the same as if an OR operator is used to combine the results of each query. Put another way, the union of two queries (A and B) represents rows in A or B or both A and B. As illustrated in Figure 7.2, the union represents the entire shaded area (A, B, and C).

## Figure 7.2: Union of Two Queries

![](img/35fc29006f7296688c128c185681e324_296_0.png)

The UNION operator automatically eliminates duplicate rows from the results, unless the ALL keyword is specified as part of the UNION operator. The column names assigned to the results are derived from the names in the first query.

In order for the union of two or more queries to be successful, each query must specify the same number of columns of the same or compatible types. Type compatibility means that column attributes are defined the same way. Because column names and attributes are derived from the first table, data types must be of the same type. The data types of the result columns are derived from the source table(s).

To see all products that cost less than $300.00 or products that are classified as a workstation, you have a choice between using OR as shown in the following query or UNION as shown in the next query. As illustrated in the output from both queries, the results are identical no matter which query is used.
