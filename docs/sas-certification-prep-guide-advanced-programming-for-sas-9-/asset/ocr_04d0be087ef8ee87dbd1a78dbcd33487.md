# CAUTION:

Note that you must specify the library name in the WHERE clause in uppercase letters (because that is how it is stored within SAS) and enclose it in quotation marks.

```
proc sql;
select memname format=$20., nobs, nvar, crdate
from dictionary.tables
where libname='SASUSER';
```

Partial output is shown below.

| Member Name | Number of Physical Observations | Number of Variables | Date Created |
| :--- | :--- | :--- | :--- |
| ACTIVES | 50 | 4 | 05APR11:13:25:24 |
| ADMIT | 21 | 9 | 05APR11:13:25:17 |
| ADMITLUNE | 21 | 9 | 05APR11:13:25:17 |
| AIRPORTS | 50 | 4 | 05APR11:13:25:24 |
| ALL | | 12 | 05APR11:13:25:25 |
| ALLEMPS | 50 | 5 | 05APR11:13:25:24 |
| CAP2000 | 50 | 8 | 05APR11:13:25:24 |
| CAP2001 | 50 | 8 | 05APR11:13:25:24 |
| CAPACITY | 50 | 7 | 05APR11:13:25:24 |
| CAPINFO | 50 | 7 | 05APR11:13:25:24 |

Note: The nobs value for ALL is missing because it is a view, not a table.

Note: Your output might differ from that shown above, depending on the contents of your Sasuser library.

You can also use Dictionary tables to determine more specific information such as which tables in a SAS library contain a specific column.

# Example

The Dictionary.Columns table contains detailed information about variables and their attributes. As in Dictionary.Tables, the Dictionary.Columns table contains a column that is titled Memname, which lists the name of each table within a library.

```
proc sql;
describe table dictionary.columns;
```

# Table 8.9 SAS Log

```
create table DICTIONARY.COLUMNS
(
 libname char(8) label='Library Name',
 memname char(32) label='Member Name',
 memtype char(8) label='Member Type',
 name char(32) label='Column Name',
 type char(4) label='Column Type',
 length num label='Column Length',
 ...);
```

The following PROC SQL step lists all the tables in the Sasuser library that contain a column named EmpID. The dictionary column name, Memname, is specified in the