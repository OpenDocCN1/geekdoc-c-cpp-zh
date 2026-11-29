
```sas
format char(49) label='Column Format',
  informat char(49) label='Column Informat',
  idxusage char(9) label='Column Index Type',
  sortedby num label='Order in Key Sequence',
  xtype char(12) label='Extended Type',
  notnull char(3) label='Not NULL?',
  precision num label='Precision',
  scale num label='Scale',
  transcode char(3) label='Transcoded?'
  );
```

**Tip:** The highlighted columns were added to the columns dictionary table in SAS Version 9.

The next example includes a SELECT statement that gives information on the columns in a pending orders table of the Bluesky Publishing company. The type of index associated with each column is stored in the column index type (idxusage) column of the *columns* table. If a table column has both a simple and a composite index, the index type is set to BOTH.

```sql
PROC SQL;

TITLE  'Report on Pending Order table columns';
SELECT  name, type, length, idxusage
FROM    dictionary.columns
WHERE   libname = 'BLUESKY' and memname = 'ORDERPEND';
```

Report on Pending Order table columns

| Column Name | Column Type | Column Length | Column Index Type |
| :--- | :--- | :--- | :--- |
| prodCode | char | 6 | COMPOSITE |
| ord_date | num | 8 | SIMPLE |
| quantity | num | 8 |  |
| tosale | num | 8 |  |
| currency | char | 3 |  |
| delCode | char | 3 |  |
| clientNo | num | 8 |  |
| invoice | char | 10 | COMPOSITE |

The next example shows another report generated from the `columns` dictionary table. In this case the format and label information for the table is reported. A column label was permanently assigned to the product code (prodcode) column when the `ordpend` table was created.

**Tip:** Refer to Chapter 6, "Creating and Managing Tables and Views" for details on how to apply column labels, formats and informats to a column on the CREATE TABLE statement.

```sql
PROC SQL;

TITLE 'Report on Pending Order table columns';
TITLE2 'Formats and Labels';
SELECT name format=$10., type, format format=$10., informat
      format=$10.,
      label format=$20.
FROM dictionary.columns
WHERE libname = 'BLUESKY' and memname = 'ORDERPEND';
```

![](img/7f8c1489153dfbbd285318e55a852e80_452_0.png)

The dictionary table values can also be assigned to macro variables for later use. In the next example the `columns` dictionary table is used to assign a list of numeric columns in the `orders` table to a macro variable. The macro variable is then used in a second SELECT statement to generate a report as shown in the second example following.

```sql
PROC SQL;

SELECT name
INTO :collist separated by ','
FROM dictionary.columns
WHERE libname = 'BLUESKY' and memname = 'ORDERS'
   and type = 'num';

%put List of numeric columns in orders table - &collist;
```

## SAS log:

List of numeric columns in orders table - ord_date,quantity,totsale,clientNo

```sql
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

SELECT &collist
FROM bluesky.orders
WHERE ord_date > '01JUL2004'D;
```

| ord_date | quantity | totsale | clientNo |
|---|---|---|---|
| 20JUL04 | 335 | 11390 | 5005 |
| 23JUL04 | 590 | 15487.5 | 3007 |
| 23JUL04 | 1500 | 82500 | 5005 |
| 23JUL04 | 10 | 657.5 | 6090 |
| 23JUL04 | 400 | 13600 | 7008 |

## Tables

The *tables* dictionary table provides detailed information on the tables known to the SAS session. This table is very useful in setting the number of observations and variables in a macro program. The next example includes a report on the columns of the *tables* dictionary table generated with the DESCRIBE command.

```sql
PROC SQL;
DESCRIBE table dictionary.tables;
```

**SAS log:**

NOTE: SQL table DICTIONARY.TABLES was created like:

```sql
create table DICTIONARY.TABLES
(
 libname char(8) label='Library Name',
 memname char(32) label='Member Name',
 memtype char(8) label='Member Type',
 ddm_memtype char(32) label='DDMS Member Type',
 memlabel char(256) label='Dataset Label',
 typenum char(8) label='Dataset Type',
 cdate num format=DATETIME informat=DATETIME label='Date Created',
 mdate num format=DATETIME informat=DATETIME label='Date Modified',
 nobs num label='Number of Physical Observations',
 obslen num label='Observation Length',
 nvar num label='Number of Variables',
 protect char(3) label='Type of Password Protection',
 compress char(8) label='Compression Routine',
 encrypt char(8) label='Encryption',
 npage num label='Number of Pages',
 filesize num label='Size of File',
 pcompress num label='Percent Compression',
 reuse char(3) label='Reuse Space',
 bufsize num label='Bufsize',
 delobs num label='Number of Deleted Observations',
 nlobs num label='Number of Logical Observations',
 maxvar num label='Longest Variable Name',
 maxlabel num label='Longest Label',
 maxgen num label='Maximum Number of generations',
 gen num label='Generation number',
 attr char(3) label='Dataset Attributes',
 indextpe char(9) label='Type of Indexes',
 datatype char(32) label='Data Representation',
 sortname char(8) label='Name of Collating Sequence',
 sorttype char(4) label='Sorting Type',
 sortchar char(8) label='Character Sorted By',
 reqvector char(24) format=SHEX48 informat=SHEX48 label='Requirements Vector',
 datarepname char(170) label='Data Representation Name',
 encoding char(256) label='Data Encoding',
 audit char(3) label='Audit Trail Active?',
audit_before char(3) label='Audit Before Image',
audit_admin char(3) label='Audit Admin Image',
audit_error char(3) label='Audit Error Image',
audit_data char(3) label='Audit Data Image'
);
```

**Tip:** A number of new columns, highlighted in the above example were added to the *tables* dictionary table in SAS Version 9.

The next example includes a report of selected columns from the dictionary table *tables* for the members of the bluesky library. In addition to information about the number of variables, it includes columns for both the number of observations and the number of deleted observations.

```sql
PROC SQL;

SELECT memname, nobs, obslen, nvar, delobs
FROM   dictionary.tables where libname = 'BLUESKY';
```

| Member Name | Number of Observations | Observation Length | Number of Variables | Number of Deleted Observations |
|---|---:|---:|---:|---:|
| ADDRESS | 23 | 160 | 7 | 14 |
| CLIENT | 16 | 133 | 7 | 8 |
| CURRENCY | 56 | 19 | 3 | 28 |
| ORDERS | 62 | 54 | 8 | 32 |
| ORDRPT | . | 80 | 4 | 0 |
| ORD_DATA | 30 | 64 | 8 | 0 |
| REPRINT | 12 | 9 | 2 | 6 |
| SHIPPING | 10 | 36 | 3 | 5 |
| STOCK | 120 | 139 | 10 | 90 |

On careful review of the table, you will notice that the *ordrpt* member does not have any observations, although there are four variables with a combined observation or row length of eighty. *Ordrpt* is a view and as such it does not hold observations.

**Tip:** The dictionary table *tables* will not provide the number of observations in a view because a view is populated with observations when it is referenced in a query. A SELECT statement with a count function issued against the view will report the number of observations in the view.

It is important to note that the *number of observations* column may include rows that have been deleted from the table. It is a count of the number of observations occupying space in the table, which is not necessarily equal to the number of observations with values. The space occupied by deleted rows cannot be used to store incoming rows in the table unless the COMPRESS and REUSE options were specified when the table was first created.

**Caution:** To correctly assign the number of logical observations from *dictionary.tables* to a variable in a program the following calculation should be done:

Number of observations - Number of deleted observations

where the number of observations and the number of deleted observations are the column values taken from *dictionary.tables*

**New to SAS Version 9 -** A new column called *nlobs* that contains the number of logical observations was introduced to the *tables* dictionary table. It stores the number of logical observations generated by the above calculation.

In the table following a portion of the BlueSky Publishing Company *shipping* table, with its five observations, is shown. The highlighted rows in the table represent observations that were deleted from the table previously. The space occupied by these observations is still in use by the table, although they no longer have any values associated with them. In the report generated from the *tables* dictionary table in the preceding example above, the *number of observations* for the *shipping* table is reported as ten and the *number of deleted observations* is five.

**Tip:** Count functions and the macro variable *SQLOBS* report only the undeleted rows in a table because the deleted rows are not accessed during SQL queries. *SQLOBS* increments by one each time a new row is read from a table.

Table name: SHIPPING

| delcode | deltype | charge |
|---------|---------|--------|
| EXE | 2 day Express shipping | 15 |
| | | |
| UPS | US postal service | 10 |
| | | |
| EXP | express mail | 10 |
| EXA | express air delivery | 15 |
| GRN | ground delivery | 10 |

![](img/7f8c1489153dfbbd285318e55a852e80_456_0.png)
