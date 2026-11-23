+   The costs associated with maintaining an index can outweigh its performance value, because an index is updated each time a row in a table is added, deleted, or modified.

Two types of indexes can be defined and used in PROC SQL: simple and composite. When a simple index is created, it references only a single column. In contrast, a composite index references two or more columns in a table.

# Creating a Simple Index

A simple index is specifically defined for one column in a table and must be the same name as the column. Suppose that you want to create an index that consists of product type (PRODTYPE) in the PRODUCTS table. Once created, the index becomes a separate object located in the SAS library.

# SQL Code

```
PROC SQL;
CREATE INDEX PRODTYPE ON PRODUCTS(PRODTYPE);
QUIT;
```

# SAS Log Results

```
PROC SQL;
CREATE INDEX PRODTYPE ON PRODUCTS(PRODTYPE);
NOTE: Simple index PRODTYPE has been defined.
QUIT;
NOTE: Procedure SQL used:
real time 0.37 seconds
```

+   The simple index is assigned a name of PRODTYPE, which must be the same as the column name.

+   The simple index is defined on the PRODUCTS table.

+   The PRODTYPE column in the PRODUCTS table is designated as the column to be used by the index.

# Creating a Composite Index

A composite index is specifically defined for two or more columns in a table and must have a different name from the column names. Suppose that you want to create an index that consists of manufacturer number (MANUNUM) and product type (PRODTYPE) located in the PRODUCTS table. You should be aware that only one composite index is allowed per set of columns, but more than one composite index is allowed. The composite index, as with the simple index, becomes a separate object located in the SAS library.