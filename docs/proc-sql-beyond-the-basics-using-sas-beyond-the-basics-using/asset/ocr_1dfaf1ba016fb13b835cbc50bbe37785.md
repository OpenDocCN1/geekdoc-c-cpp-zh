# Reflexive or Self Joins

The final type of inner join is referred to as a reflexive join, which is also known as a self join. As its name implies, a self join makes an internal copy of a table, and then joins the copy to itself. Essentially, a join of this type joins one copy of a table to itself for the purpose of exploiting and illustrating comparisons between table values. For example, suppose that you want to compare the prices of products side-by-side by product type with the less expensive product appearing first (as shown in the first three columns of the example results).

# SQL Code

```
PROC SQL;
   SELECT products.prodname, products.prodtype,
          products.prodcost,
          products_copy.prodname, products_copy.prodtype,
          products_copy.prodcost
   FROM  PRODUCTS, PRODUCTS_COPY
   WHERE products.prodtype =
         products_copy.prodtype AND
         products.prodcost <
         products_copy.prodcost;

QUIT;
```

+   1. The PRODUCTS table is the primary table that is specified in the FROM clause.
+   2. A copy of the PRODUCTS table called PRODUCTS_COPY is joined with the PRODUCTS table.
+   3. The WHERE clause requests the same type of products to be compared side-by-side with the less expensive product appearing first.

# Results

| Product Name | Product Type | Product Cost | Product Name | Product Type | Product Cost |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Dream Machine | Workstation | $3,200.00 | Business Machine | Workstation | $3,300.00 |
| Analog Cell Phone | Phone | $35.00 | Office Phone | Phone | $130.00 |
| Analog Cell Phone | Phone | $35.00 | Digital Cell Phone | Phone | $175.00 |
| Office Phone | Phone | $130.00 | Digital Cell Phone | Phone | $175.00 |
| Spreadsheet Software | Software | $299.00 | Database Software | Software | $399.00 |
| Wordprocessor Software | Software | $299.00 | Database Software | Software | $399.00 |
| Graphics Software | Software | $299.00 | Database Software | Software | $399.00 |