# # Dictionary tables

Dictionary tables provide information on SAS data libraries, data sets, system options, macros, and external files associated with the current SAS session. Although they are referred to as tables, they are actually a set of dynamic read-only views that are updated automatically each time they are accessed. The dictionary tables can be referenced in a PROC SQL query or view in the same way as other tables and views. They are also the basis for the SASHELP views.

Before you compile the information from the current SAS session for a dictionary table, one or more SAS processes may be executed, including the creation of additional views. As a result, care must be taken in the construction of queries referencing dictionary tables. A carefully constructed SELECT statement that restricts the variables returned and focuses the WHERE clause on just the required information can reduce processing.

**Tip:** Many SQL queries that select data from dictionary tables are also available through SCL functions. Whenever possible, the SCL functions should be used instead of SQL statements within submit blocks because the SCL functions are more efficient. Refer to the SAS Screen Control Language Reference for more information.

The DESCRIBE TABLE statement can be applied to any of the dictionary tables to determine the columns in the table. Each column in a dictionary table has been associated with a descriptive label for ease of use.

The SELECT statement included in the example following queries the *members* dictionary table to generate a list of the SAS files in a SAS data library. The column headings are the default labels for the selected columns.

**Tip:** To query a dictionary table, add DICTIONARY as a table qualifier; a LIBNAME statement is not required.

```
```
PROC SQL outobs=10;

TITLE1   'Dictionary.Members Sample Listing ' ;
SELECT   memname, memtype
FROM     dictionary.members;
```
```