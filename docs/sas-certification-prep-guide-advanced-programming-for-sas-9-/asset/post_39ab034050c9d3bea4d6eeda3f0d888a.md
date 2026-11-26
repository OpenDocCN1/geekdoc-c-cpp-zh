
options msglevel=i;
proc sql;
   select *
   from marchflights
   where flightnumber='182';
```

The message in the SAS log shows that the index was used in processing.

### Table 6.6 SAS Log

| SAS Log |
|---------|
| INFO: Index daily selected for WHERE clause optimization. |

### Example: Query That Does Not Use an Index

Suppose you submit a different query that also references the key column FlightNumber:

```
proc sql;
   select *
   from marchflights
   where flightnumber in ('182', '202');
```

In this example, the SAS log shows that the query does not use the index.

### Table 6.7 SAS Log

| SAS Log |
|---------|
| INFO: Index daily not used. Sorting into index order may help. |
| INFO: Index daily not used. Increasing bufno to 8 may help. |

Note: For more information about the BUFSIZE= option, see “Using the BUFSIZE= Option” on page 715.

Note: SAS Version 8 displays informational messages that indicate when an index is used, but does not display messages that indicate when an index is not used.

Because the OPTIONS statement is global, the settings remain in effect until you modify them or until you end your SAS session. Therefore, you do not need to specify MSGLEVEL=i in this second query or any subsequent queries until you want to change the setting or until your SAS session ends.

## Controlling Index Usage

In general, it is recommended that you allow SAS to decide whether to use an index, or which index to use, in processing a PROC SQL query (or other SAS program). However, in some situations, such as testing, you might find it useful to control the use of indexes by SAS.

To control index usage, use the IDXWHERE= and IDXNAME= SAS data set options to override the default settings. You can use either of these options, but you cannot use both options at the same time. As with other SAS data set options, you specify the IDXWHERE= or IDXNAME= option in parentheses after the table name in the FROM clause of a PROC SQL query.

### Using IDXWHERE= to Direct SAS to Use or Not to Use an Index

The IDXWHERE= option enables you to override the decision that SAS makes about whether to use an index.

General form, IDXWHERE= option:

```
IDXWHERE=YES | NO;
```

where

- YES: tells SAS to choose the best index to optimize a WHERE expression, and to disregard the possibility that a sequential search of the table might be more resource-efficient.

- NO: tells SAS to ignore all indexes and satisfy the conditions of a WHERE expression with a sequential search of the table.

Note: Use the IDXWHERE=NO option when you know an available index will not optimize WHERE clause processing.

### Example

In an earlier example, you used the option MSGLEVEL=I to verify that PROC SQL does use an index to process the following query:

```
options msglevel=i;
proc sql;
   select *
   from marchflights
   where flightnumber='182';
```

To force SAS to ignore the index and to process the rows of the table sequentially, specify IDXWHERE=NO in the query:

```
proc sql;
   select *
   from marchflights (idxwhere=no)
   where flightnumber='182';
```

A message in the SAS log indicates that SAS was forced to process the data sequentially.

### Table 6.8 SAS Log

| SAS Log |
|---------|
| INFO: Data set option (IDXWHERE=NO) forced a sequential pass of the data rather than use of an index for where-clause processing. |

### Using IDXNAME= to Direct SAS to Use a Specified Index

The IDXNAME= option directs SAS to use an index that you specify, even if SAS would have selected not to use an index or to use a different index.

General form, IDXNAME= option:

```
IDXNAME=index-name;
```

where index-name specifies the name of the index that should be used for processing.

SAS uses the specified index if the following conditions are true:

- The specified index must exist.
- The specified index must be suitable by having at least its first or only column match a condition in the WHERE expression.

Note: Use the IDXNAME= option when you know the better index so SAS does not have to do the evaluation.

### Example

In an earlier example, a composite index named daily was defined on the columns FlightNumber and Date in the temporary table Marchflights. Suppose you create a second index, a simple index, on the column Date (the secondary key in the composite index) by using the following PROC SQL step:

```
proc sql;
   create index Date
   on work.marchflights(Date);
```

Next, you submit the following query:

```
proc sql;
   select *
   from marchflights
   where date='01MAR2000'd;
```

The WHERE clause in this query references the key column Date. By default, SAS decides whether to use an index and, if an index is used, which index to use. The SAS log indicates that, with both a simple and a composite index defined on Date, PROC SQL used the simple index Date to process the query.

### Table 6.9 SAS Log

| SAS Log |
|---------|
| INFO: Index Date selected for WHERE clause optimization. |

Note: This example assumes that the option MSGLEVEL=I, which was specified in the previous example, is still in effect.

You decide that you want to force PROC SQL to use the index daily instead of Date, so you add IDXNAME= to your query:

```
proc sql;
   select *
   from marchflights (idxname=daily)
   where flightnumber='182';
```

After this query is submitted, a message in the SAS log indicates that PROC SQL used the index daily:

### Table 6.10 SAS Log

| SAS Log |
|---------|
| INFO: Index daily selected for WHERE clause optimization. |

## Dropping Indexes

### Overview

To drop (delete) one or more indexes, use the DROP INDEX statement.

General form, DROP INDEX statement:

```
DROP INDEX index-name-1 <, ...index-name-n>
FROM table-name;
```

where

index-name specifies an index that exists.

table-name specifies a table that contains the specified index(es). The table-name can be one of the following:

- a one-level name
- a two-level libref.table name
- a physical pathname that is enclosed in single quotation marks.

### Example: Dropping a Composite Index

The following PROC SQL step uses the DROP INDEX statement to drop the composite, unique index daily from the temporary table Marchflights. (This index was created in an example earlier in this chapter.)

```
proc sql;
drop index daily
from work.marchflights;
```

When this step is submitted, the SAS log displays a message indicating that the index has been dropped.

### Table 6.11 SAS Log

| SAS Log |
|---------|
| NOTE: Index daily has been dropped. |

## Summary

### Contents

This section contains the following topics.

- “Text Summary” on page 253
- “Syntax” on page 254
- “Sample Programs” on page 254
- “Points to Remember” on page 255

### Text Summary

### Understanding Indexes

An index is an auxiliary file that is defined on one or more of a table’s columns, which are called key columns. The index stores the unique column values and a system of directions that enable access to rows in that table by index value. When an index is used to process a PROC SQL query, PROC SQL accesses directly (without having to read all the prior rows) instead of sequentially.

You can create two types of indexes:

- simple index (an index on one column)
- composite index (an index on two or more columns).

You can define either type of index as a unique index, which requires that values for the key column(s) be unique for each row.

### Deciding Whether to Create an Index

When deciding whether to create an index, you must weigh any benefits in performance improvement against the costs of increased resource usage. Certain classes of PROC SQL queries can be optimized by using an index. To optimize the performance of your PROC SQL queries, you can follow some basic guidelines for creating indexes.

### Creating an Index

To create an index on one or more columns of a table, use the CREATE INDEX statement. To specify a unique index, you add the keyword UNIQUE.

### Displaying Index Specifications

To display a CREATE INDEX statement in the SAS log for each index that is defined for one or more specified tables, use the DESCRIBE TABLE statement.

### Managing Index Usage

To manage indexes effectively, it is important to know how SAS decides whether to use an index and which index to use.

To find out whether an index is being used, specify the SAS option MSGLEVEL=I in an OPTIONS statement before the PROC SQL statement. This option enables SAS to write
