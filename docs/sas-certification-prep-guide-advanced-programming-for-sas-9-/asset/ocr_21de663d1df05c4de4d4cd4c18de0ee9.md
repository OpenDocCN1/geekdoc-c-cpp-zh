```
EndDate num format=date9.,
Discount num);
```

The SAS log confirms that the table has been created.

# Table 5.3 SAS Log

NOTE: Table WORK.DISCOUNT created, with 0 rows and 4 columns.

In this example and all other examples in this chapter, you are instructed to save your data to a temporary table (in the library Work) that will be deleted at the end of the SAS session. To save the table permanently in a different library, use the appropriate libref instead of the libref Work in the CREATE TABLE clause.

In the next few sections, you will learn more about specifying data types and column modifiers in a column specification.

Note: You will learn to insert rows of data in a table later in this chapter.

# Specifying Data Types

When you create a table by defining columns, you must specify a data type for each column, following the column name:

```
column-name data-type <(column-width)> <column-modifier-1<...column-modifier-n>>
```

For example, the following PROC SQL step (shown also in the previous section) defines four columns: one character column (Destination) and three numeric columns (BeginDate, EndDate, and Discount):

```
proc sql;
create table work.discount
(Destination char(3),
BeginDate num format=date9.,.
EndDate num format=date9.,.
Discount num);
```

SAS tables use two data types: numeric and character. However, PROC SQL supports additional data types (many, but not all, of the data types that SQL-based databases support). Therefore, in the CREATE TABLE statement, you can specify any of 10 different data types. When the table is created, PROC SQL converts the supported data types that are not SAS data types to either numeric or character format.

# Table 5.4 Character Data Types Supported by PROC SQL

| Specified Data Type | SAS Data Type |
|---|---|
| CHARACTER (or CHAR) | CHARACTER |
| VARCHAR | CHARACTER |