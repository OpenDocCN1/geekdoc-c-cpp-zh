# Bluesky library member information - ORDER tables

| Member Name | Type | Indexes | Path Name |
| :--- | :--- | :--- | :--- |
| ALLORDERS | VIEW | no | C:\mydata\bluesky bookstore |
| COPYORDERS | DATA | yes | C:\mydata\bluesky bookstore |
| NEWORDER | DATA | no | C:\mydata\bluesky bookstore |
| NEW_ORDER | DATA | no | C:\mydata\bluesky bookstore |
| ORDER | DATA | no | C:\mydata\bluesky bookstore |
| ORDERPEND | DATA | yes | C:\mydata\bluesky bookstore |
| ORDERS | DATA | no | C:\mydata\bluesky bookstore |
| ORDER_2001_2002 | DATA | no | C:\mydata\bluesky bookstore |
| REORDER | DATA | no | C:\mydata\bluesky bookstore |

> Tip: When trying to match to a libname, memname, or memtype, you must have the enclosed character string on the WHERE clause in uppercase.

# Columns

The *columns* dictionary table provides detailed information on the columns defined for each table known to the SAS session. The next example includes a report on the columns of the *columns* table generated with the DESCRIBE command.

```
PROC SQL;
DESCRIBE table dictionary.columns;
```

# SAS log:

```
NOTE: SQL table DICTIONARY.COLUMNS was created like:

create table DICTIONARY.COLUMNS
(
    libname char(8) label='Library Name',
    memname char(32) label='Member Name',
    memtype char(8) label='Member Type',
    name char(32) label='Column Name',
    type char(4) label='Column Type',
    length num label='Column Length',
    npos num label='Column Position',
    varnum num label='Column Number in Table',
    (    label char(256) label='Column Label',
```