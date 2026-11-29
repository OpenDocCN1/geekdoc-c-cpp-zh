an existing table and rows of data from that table can be used to populate the new table. If a libref is specified, the newly created table will be permanent.

**SAS/ACCESS and SQL Pass-Through Facility users:** Having difficulty creating a table in a database using PROC SQL? Permission to create objects is required in order to successfully create a table in a database. Modify your CREATE statement so that the newly created table resides in a native SAS library instead of a database. If the modified statement is successful, lack of appropriate permission is the reason you cannot create your table in the database. Contact your database administrator to arrange for the necessary permission to be added to your user account.

Regardless of the form of the CREATE statement, the INSERT statement can be used after the table is created to add rows of data. The ALTER statement can also be applied to the tables to change the structure.

# New table definition

*General form:*

```
```
CREATE TABLE   table-name
( column-name   data type <column modifier>
<,column-name   data type <column modifier>...>
);
```
```

*Data types:*

```
```
CHARACTER| CHAR| VARCHAR <width>
INTEGER| INT| SMALLINT
DECIMAL| DEC| NUMERIC| FLOAT <width <,ndec>>
REAL| DOUBLE PRECISION
DATE
```
```

*Column modifiers:*

```
```
INFORMAT=informat w.d
FORMAT=format w.d
LABEL='label'
LENGTH='length'
```
```