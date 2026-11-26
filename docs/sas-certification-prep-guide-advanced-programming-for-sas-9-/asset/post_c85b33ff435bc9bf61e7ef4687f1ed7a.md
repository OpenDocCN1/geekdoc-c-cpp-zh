

### Table 5.5 Numeric Data Types Supported by PROC SQL

| Specified Data Type | Description | SAS Data Type |
|---|---|---|
| NUMERIC (or NUM) | floating-point | NUMERIC |
| DECIMAL (or DEC) | floating-point | NUMERIC |
| FLOAT | floating-point | NUMERIC |
| REAL | floating-point | NUMERIC |
| DOUBLE PRECISION | floating-point | NUMERIC |
| INTEGER (or INT) | integer | NUMERIC |
| SMALLINT | integer | NUMERIC |
| DATE | date | NUMERIC with a DATE7. informat and format |

The following PROC SQL step is very similar to the previous example. The only difference is that this step specifies three supported data types other than CHAR and NUM: VARCHAR, DATE, and FLOAT.

```sql
proc sql;
   create table work.discount2
      (Destination varchar(3),
       BeginDate date,
       EndDate date,
       Discount float);
```

PROC SQL will convert these data types to either character or numeric, as indicated in the charts above. Therefore, the table Work.Discount2 (created by this PROC SQL step) and Work.Discount (created by the previous PROC SQL step) will contain identical columns.

By supporting data types other than SAS data types, PROC SQL can save you time. In many cases, you can copy native code from an implementation of SQL that is external to SAS without having to modify the data types.

## Specifying Column Widths

In SAS, the default column width for both character and numeric columns is 8 bytes. However, character and numeric data values are stored differently:

- Character data is stored one character per byte.
- Numeric data is stored as floating point numbers in real binary representation, which allows for 16- or 17-digit precision within 8 bytes.

PROC SQL allows you to specify a column width for character columns but not for numeric columns.

> Note: PROC SQL allows the WIDTH and NDEC (decimal places) arguments to be included in the column specification for the DECIMAL, NUMERIC, and FLOAT data types. However, PROC SQL ignores this specification and uses the SAS defaults.

## Specifying Column Modifiers

In a column specification, the column width follows the data type and is specified as an integer enclosed in parentheses:

```
column-name data-type <(column-width)> <column-modifier-1<...column-modifier-n>>
```

In the following PROC SQL step, the first column specification indicates a column width of 3 for the character column Destination:

```sql
proc sql;
create table work.discount
   (Destination char(3),
   BeginDate num format=date9.,
   EndDate num format=date9.,
   Discount num);
```

Because the last three columns are numeric, no width is specified and these columns will have the default column width of 8 bytes.

## Specifying Column Modifiers

In the CREATE TABLE statement, a column specification might include one or more of the following SAS column modifiers: INFORMAT=, FORMAT=, and LABEL=. Column modifiers, if used, are specified at the end of the column specification.

```
column-name data-type <(column-width)> <...column-modifier-1<...column-modifier-n>>
```

> Note: A fourth SAS column modifier, LENGTH=, is not allowed in a CREATE TABLE clause. It can be used in a SELECT clause.

### Example

The following PROC SQL step creates the table Work.Departments by specifying 4 columns. The column modifiers LABEL= and FORMAT= are used to specify additional column attributes.

```sql
proc sql;
create table work.departments
   (Dept varchar(20) label='Department',
   Code integer label='Dept Code',
   Manager varchar(20),
   AuditDate num format=date9.);
```

The SAS log verifies that the table was created.

### Table 5.6 SAS Log

```
NOTE: Table WORK.DEPARTMENTS created, with 0 rows and 4 columns.
```

## Displaying the Structure of a Table

### Overview

Sometimes you want to look at the structure (the columns and column attributes) of a table that you created or of a table that was created by someone else. When you create a table, the CREATE TABLE statement writes a message to the SAS log, which indicates the number of rows and columns in the table that was created. However, that message does not contain information about column attributes.

If you are working with an existing table that contains rows of data, you can use a PROC SQL query to generate a report that shows all of the columns in a table. However, the report does not list the column attributes, and a PROC SQL query will not generate output for an empty table.

To display a list of columns and column attributes for one or more tables in the SAS log, regardless of whether the tables contain rows of data, you can use the DESCRIBE TABLE statement in PROC SQL.

General form, DESCRIBE TABLE statement:

```
DESCRIBE TABLE table-name-1 <, ... table-name-n>;
```

where

table-name

specifies the table to be described as one of the following:

- a one-level name
- a two-level libref.table name
- a physical pathname that is enclosed in single quotation marks.

The DESCRIBE TABLE statement writes a CREATE TABLE statement that includes column definitions to the SAS log for the specified table, regardless of how the table was originally created. For example, if the DESCRIBE TABLE statement specifies a table that was created with the DATA step, a CREATE TABLE statement will still be displayed.

> Note: The DESCRIBE TABLE statement also displays information about any indexes that are defined on a table. You can learn more about using the DESCRIBE TABLE statement to display information about indexes in “Creating and Managing Indexes Using PROC SQL” on page 238.

As an alternative to the DESCRIBE TABLE statement, you can use SAS procedures, like PROC CONTENTS, to list a table’s columns and column attributes. PROC CONTENTS generates a report instead of writing a message to the SAS log, as the DESCRIBE TABLE statement does. You can learn more about using PROC CONTENTS in “Creating Samples and Indexes” on page 470.

### Example

Earlier in this chapter, the empty table Work.Discount was created by using the CREATE TABLE statement and column specifications shown below:

```sql
proc sql;
create table work.discount
   (Destination char(3),
   BeginDate num format=date9.,
   EndDate num format=date9.,
   Discount num);
```

The following DESCRIBE TABLE statement writes a CREATE TABLE statement to the SAS log for the table Work.Discount:

```sql
proc sql;
describe table work.discount;
```

> Note: For more information about the BUFSIZE= option, see “Using the BUFSIZE= Option” on page 715.

### Table 5.7 SAS Log

```
NOTE: SQL table WORK.DISCOUNT was created like:

create table WORK.DISCOUNT( bufsize=4096 )
   (
   Destination char(3),
   BeginDate num format=DATE9.,
   EndDate num format=DATE9.,
   Discount num
   );
```

## Creating an Empty Table That is like Another Table

### Overview

Sometimes you want to create a new table that has the same columns and attributes as an existing table, but has no rows. To create an empty table that is like another table, use a CREATE TABLE statement with a LIKE clause.

General form, CREATE TABLE statement with a LIKE clause:

```
CREATE TABLE table-name
   LIKE table-1;
```

where

- table-name
  specifies the name of the table to be created.
- table-1
  specifies the table whose columns and attributes will be copied to the new table.

### Example

Suppose you want to create a new table, Work.Flightdelays2, that contains data about flight delays. You would like the new table to contain the same columns and attributes as the existing table Sasuser.Flightdelays, but you do not want to include any of the existing data. The following PROC SQL step uses a CREATE TABLE statement and a LIKE clause to create Work.Flightdelays2:

```sql
proc sql;
   create table work.flightdelays2
   like sasuser.flightdelays;
```

The following DESCRIBE TABLE statement displays the structure of the empty table Work.Flightdelays2:

```sql
proc sql;
   describe table work.flightdelays2;
```

### Table 5.8 SAS Log

```
NOTE: SQL table WORK.FLIGHTDELAYS2 was created like:
create table WORK.FLIGHTDELAYS2( bufsize=8192 )
(
   Date num format=DATE9. informat=DATE9.,
   FlightNumber char(3),
   Origin char(3),
   Destination char(3),
   DestCategory char(15),
   DestinationType char(15),
   DayOfWeek num,
   Delay num
);
```

Work.Flightdelays2 contains eight columns, as listed.

## Specifying a Subset of Columns from a Table

If you want to create an empty table that contains only a specified subset of columns from an existing table, use the SAS data set options DROP= or KEEP=.

General form, DROP= and KEEP= data set options:

```
(DROP | KEEP =column-1< ...column-n>)
```

where

column

specifies the name of a column to be dropped or kept. Multiple column names must be separated by spaces. The entire option must be enclosed in parentheses.

In the CREATE TABLE statement, the DROP= or KEEP= option can be inserted in either of the following locations:

- between the name of the table that is being created and the LIKE clause (as shown in the following example)

