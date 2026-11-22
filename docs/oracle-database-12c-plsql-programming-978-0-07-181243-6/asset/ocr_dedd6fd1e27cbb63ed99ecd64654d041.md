![](bbox=[0.2, 0.12, 0.85, 0.53])

FIGURE B-6. 2PC DELETE statement

in this appendix). That means a MERGE statement is ACID compliant like an INSERT or UPDATE statement.

The following subsections cover the INSERT, UPDATE, DELETE, and MERGE DML statements in more detail and provide real-world examples.

# INSERT Statement

The INSERT statement lets you enter data into tables and views in two ways: via an INSERT statement with a VALUES clause and via an INSERT statement with a query. The VALUES clause takes a list of literal values (strings, numbers, and dates represented as strings), expression values (return values from functions), or variable values.

Query values are results from SELECT statements that are subqueries (covered earlier in this appendix). INSERT statements work with scalar, single-row, and multiple-row subqueries. The list of columns in the VALUES clause or SELECT clause of a query (a SELECT list) must map to the positional list of columns that defines the table. That list is found in the data dictionary or catalog. Alternatively, the list of columns from the data catalog, you can provide a named list of those columns. The named list overrides the positional (or default) order from the data catalog and must provide at least all mandatory columns in the table definition. Mandatory columns are those that are not null constrained.