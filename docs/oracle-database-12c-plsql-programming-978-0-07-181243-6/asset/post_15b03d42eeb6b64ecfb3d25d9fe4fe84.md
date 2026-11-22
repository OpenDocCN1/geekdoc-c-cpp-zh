
After creating the two tables, you can manage inserts into them with the `.nextval` and `.currval` pseudocolumns. The sequence calls with the `.nextval` pseudocolumn insert primary key values, and the sequence calls with the `.currval` pseudocolumn insert foreign key values. You would perform these two INSERT statements as a group:

```
SQL> INSERT INTO parent
2   VALUES
3   ( parent_s1.nextval
4   ,'One Parent');
```

```
SQL> INSERT INTO child
2   VALUES
3   ( child_s1.nextval
4   , parent_s1.currval
5   ,'One Child');
```

The `.currval` pseudocolumn for any sequence fetches the value placed in memory by call to the `.nextval` pseudocolumn. Any attempt to call the `.currval` pseudocolumn before the `.nextval` pseudocolumn raises an ORA-02289 exception. The text message for that error says the sequence doesn't exist, which actually means that it doesn't exist in the scope of the current session. Line 4 in the insert into the child table depends on line 3 in the insert into the parent table.

You can use comments in `INSERT` statements to map columns in the table. For example, the following shows the technique for the child table from the preceding example:

```
SQL> INSERT INTO child
2   VALUES
3   ( child_s1.nextval   -- CHILD_ID
4   , parent_s1.currval  -- PARENT_ID
5   ,'One Child')        -- CHILD_NAME
6   /
```

Comments on the lines of the VALUES clause identify the columns where the values are inserted. A semicolon doesn't execute this statement, because a trailing comment would trigger a runtime exception. You must use the semicolon or forward slash on the line below the last VALUES element to include the last comment.

> **TIP**
> A comment on the last line of any statement requires that you exclude the semicolon and place it or a forward slash on the next line.

## Data Type Conversions

Oracle supports a series of conversion functions that let you convert data types from one type to another. The generic SQL conversion function is CAST, which lets you convert the following data types:

- Convert from `BINARY_FLOAT` or `BINARY_DOUBLE` data type to `BINARY_FLOAT`, `BINARY_DOUBLE`, `CHAR`, `VARCHAR2`, `NUMBER`, `DATE`, `TIMESTAMP`, `NCHAR`, `NVARCHAR`.
- Convert from CHAR or VARCHAR2 data type to BINARY_FLOAT, BINARY_DOUBLE, CHAR, VARCHAR2, NUMBER, DATE, TIMESTAMP, DATE, TIMESTAMP, INTERVAL, RAW, ROWID, UROWID, NCHAR, NVARCHAR2. Here's an example of converting a string literal data into a timestamp:

```
CAST ( '14-FEB-2011' AS TIMESTAMP WITH LOCAL TIME ZONE)
```

This example works because the date literal conforms to the default format mask for a date in an Oracle database. A nonconforming date literal would raise a conversion error. Many possibilities are available, because you can organize the valid elements of dates many ways. A nonconforming date literal should be converted by using the TO_DATE or TO_TIMESTAMP function, because each of these lets you specify an overriding date format mask value, such as this conversion to a DATE data type:

```
TO_DATE ( '2011-02-14', 'YYYY-MM-DD' )
```

or this conversion to a TIMESTAMP data type:

```
TO_TIMESTAMP ( '2011-02-14 18:11:28.1500', 'YYYY-MM-DD HH24:MI:SS.FF' )
```

Converting to an INTERVAL data type is covered in the next bullet because you first must extract a time property as a number. It's also possible that implicitly casting of a numeric string can change the base data type to an integer for you. The method of implicit or explicit conversion depends on how you get the initial data value.

- Convert from NUMBER data type to BINARY_FLOAT, BINARY_DOUBLE, CHAR, VARCHAR2, NUMBER, DATE, TIMESTAMP, NCHAR, NVARCHAR2. Interval conversions are a bit more complex, because you need more than one function to convert them. Typically, you pull the value from a DATE or TIMESTAMP data type and extract the element of time by identifying its type before converting that value to an INTERVAL type. The following provides an example:

```
NUMTODSINTERVAL ( EXTRACT ( MINUTE FROM some_date ), 'MINUTE' )
```

You will use this type of built-in function layering frequently in some situations. It's always a better approach to understand and use the built-in functions before you write your own stored functions.

- Convert from DATETIME or INTERVAL data type to CHAR, VARCHAR2, DATE, TIMESTAMP, DATE, TIMESTAMP, INTERVAL, NCHAR, NVARCHAR.
- Convert from RAW data type to CHAR, VARCHAR2, RAW, NCHAR, NVARCHAR.
- Convert from ROWID or UROWID data type to CHAR, VARCHAR2, ROWID, UROWID, NCHAR, NVARCHAR.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_842_0.png)

> NOTE You cannot cast a UROWID to a ROWID in the UROWID of an index-organized table.

- Convert from NCHAR or NVARCHAR2 data type to BINARY_FLOAT, BINARY_DOUBLE, NUMBER, NCHAR, NVARCHAR.

## Inserting Arrays and Nested Tables

The ability to insert arrays and nested tables in an Oracle database is an important feature made possible by the object-relational technology of the database. You can access these embedded structures only through the containing table, which makes them much like inner classes in object-oriented programming. From a database modeling perspective, they're ID-dependent data sets, because the only relationship is through the row of the containing table.

You can walk through a simple design and development by creating a collection of a scalar data type, a table that contains the data type, and then an INSERT statement to populate the table with data. You create the user-defined collection data type of a scalar data type by using this syntax:

```
CREATE TYPE number_array IS VARRAY(10) OF NUMBER;
```

A collection of scalar variables like the number_array is a specialized collection known as an Attribute Data Type (ADT). After you have the user-defined ADT collection type, create a table that uses it and a sequence for an automatic numbering column, like so:

```
SQL> CREATE TABLE sample_nester
  2 , ( nester_id NUMBER
  3 , array_column NUMBER_ARRAY);
SQL> CREATE SEQUENCE sample_nester_s1;
```

You enter values into the table by calling a collection constructor. Calls are made to the data type name, not the column name, like so:

```
SQL> INSERT INTO sample_nester
  2 VALUES
  3 ( sample_nester_s1.nextval
  4 , NUMBER_ARRAY(0,1,2,3,4,5,6,7,8,9));
```

Here are formatting instructions and an ordinary query against this table:

```
SQL> COLUMN array_column FORMAT A44
SQL> SELECT * FROM sample_nester;
```

It returns the following:

| NESTER_ID | ARRAY_COLUMN |
| :--- | :--- |
| 1 | NUMBER_ARRAY(0, 1, 2, 3, 4, 5, 6, 7, 8, 9) |

The value in the array_column is a call to the user-defined ADT collection data type's constructor. This collection is a simple array of ten numbers. You can join the nester_id column against all ten elements in the collection with the following syntax:

```
SQL> SELECT nester_id
  2 , collection.column_value
  3 FROM sample_nester CROSS JOIN TABLE(array_column) collection;
```

The TABLE function extracts the element of the collection into a SQL result set, which can then be treated like a normal set of rows from any table. Oracle always returns collections of base scalar data types into a column_value column, which is a hidden column for ADTs. The results from the sample query follow:

| NESTER_ID | COLUMN_VALUE |
| :--- | :--- |
| 1 | 0 |
| 1 | 1 |
| 1 | 2 |
| ... | ... |
| 1 | 8 |
| 1 | 9 |

Here's a multilevel INSERT statement based on the employee table. The following inserts a single-row that contains an address_list collection of two instances of the address_type user-defined object type, which in turn holds a collection of a street_list nested table of variable-length strings:

```
SQL> INSERT INTO employee
  2  ( employee_id
  3  , first_name
  4  , last_name
  5  , home_address )
  6  VALUES
  7  ( employee_s1.nextval
  8  , 'Sam'
  9  , 'Yodamite'
 10  , address_list(
 11    address_type( 1
 12    , street_list('1111 Broadway','Suite 322')
 13    , 'Oakland'
 14    , 'CA'
 15    , '94612')
 16  , address_type( 2
 17    , street_list('1111 Broadway','Suite 525')
 18    , 'Oakland'
 19    , 'CA')
 20    , '94612'));
```

Lines 10 through 20 insert a nested table (list) of two address_type instances. The sequence numbers are manually entered because this type of design would always start elements with the nested table with a sequence value of 1. This is an implementation of an ID-dependent relationship. The nested table is accessible only through the row of a table, and as such, it acts only when connected with the containing row.

> **NOTE**
> Nested tables are complex to access and model. As mentioned earlier in this appendix, they also create type chaining, which presents maintenance headaches during major software releases. If you opt to use nested tables, you should have a good reason for adding the complexity.
