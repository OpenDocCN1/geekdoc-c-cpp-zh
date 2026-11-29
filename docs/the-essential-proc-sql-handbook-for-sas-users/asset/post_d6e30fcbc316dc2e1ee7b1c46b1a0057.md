
Important connection options specific to several commonly used database systems are covered in later sections of this chapter. Each of the options discussed below can be added to either the CONNECT or LIBNAME statement. The following table summarizes the availability of each option.

## DBPROMPT and DEFER options

By default, when a LIBNAME or CONNECT statement is initiated, a connection to the DBMS is established. If DEFER=YES is specified on the LIBNAME statement, the database connection is deferred until the libref is encountered in an SQL statement. If it is specified in the CONNECT statement, the database connection is deferred until the first SQL Pass-Through Facility statement is processed.

If DBPROMPT=YES is specified in the LIBNAME or CONNECT statement in lieu of connection parameters, the parameters needed to make a connection to a DBMS are obtained through interactive prompts.

Tip: If you set DBPROMPT=YES, the value of the DEFER option is automatically set to YES, overriding the default. Set DEFER=NO explicitly to make the database connection when the LIBNAME statement is processed; otherwise, prompts will appear each time the libref is encountered.

## READBUFF option

The READBUFF option specifies the number of rows of DBMS data to read into the buffer. When this option is set, network traffic may be reduced and performance improved because a number of rows are fetched in a single call to the database and read into the buffer. However, it is important to note that SAS memory usage increases with this option because SAS stores these rows in memory. Moreover, if the tables in the database from which the rows are drawn undergo frequent changes, the data in memory may not represent the most up-to-date data stored in the tables.

## DBCOMMIT option

The DBCOMMIT option specifies the number of rows to be processed by an UPDATE, DELETE, or INSERT statement before the changes are committed or made permanent in the database. All changes made prior to a commit can be undone or rolled back. It can be beneficial to set DBCOMMIT to a number that allows you to check your changes before they become permanent.

Tip: If DBCOMMIT is set to zero, a single commit is issued after PROC SQL completes. If a rollback occurs, all changes made with UPDATE, DELETE, or INSERT statements since PROC SQL was invoked are undone.

Caution: If you set another option, AUTOCOMMIT=YES, changes made with an UPDATE, DELETE, or INSERT are committed immediately upon execution. In this case a rollback is not possible; changes must be undone manually. I do not recommend this option when global changes to a table are being made.

## DBCREATE_TABLE_OPTS option

This option forces PROC SQL to pass all database-specific clauses of a CREATE TABLE statement and the CREATE TABLE statement itself directly to the database. This is useful when creating table columns with data types not available in SAS.

## SCHEMA option

By default, the schema accessed through the DBMS connection is that of the user specified in the CONNECT or LIBNAME statement. An alternate schema may be set with the SCHEMA option.

## PRESERVE_COL_NAMES, PRESERVE_TAB_NAMES, and PRESERVE_NAMES options

The PRESERVE_COL_NAMES option preserves spaces, special characters, and mixed case in the column names while PRESERVE_TAB_NAMES option does the same for table names. Both options are combined with the PRESERVE_NAMES.

Tip: To use column or table names that are not allowed in SAS, set DQUOTE=ANSI as an option when you invoke PROC SQL.

## Oracle interface

Note: SAS Release 6.12 can only connect to Oracle releases 7.3 and 8.0. SAS Release 8 or later is required for connections to Oracle 8i and Oracle 9i.

The username and password must be enclosed in quotation marks if they contain spaces or nonalphanumeric characters. A default password of NULL is used if the password is omitted.

### PRESERVE_COMMENTS option

The PRESERVE_COMMENTS option allows you to pass additional information called hints to the ORACLE query optimizer to direct Oracle to process the query using a specific processing method. The hints are entered as comments enclosed by /* and */ in the SQL query and are passed to Oracle directly.

Tip: The PRESERVE_COMMENTS option must be included in the LIBNAME or CONNECT statement for hints to be passed to Oracle.

The next example illustrates a connection to an ORACLE database assigned the alias orablue. The database path, bluesky is the service name associated with the database in the tnsnames.ora file. A hint INDX is specified after the SELECT keyword to direct Oracle to use the product index when processing the query.

```sql
PROC SQL;
CONNECT to oracle as orablue
   (user=scott password=tiger path=bluesky
    preserve_comments buffsize=500);

SELECT *
FROM connection to orablue

   (SELECT /* +indx(product) */
       product, title, stock
    FROM bluesky.stock
    WHERE product = '300456' or product = '300680')
   ;

DISCONNECT from orablue;
```

Tip: Oracle hints are always preceded by a plus (+) sign.

### BUFFSIZE option

The BUFFSIZE option sets the number of rows to be retrieved from a table or view with each fetch. The default value is 250 rows per fetch with up to 32,767 rows per fetch permitted. The upper limit is dependent on the available memory and in most cases the maximum number of rows is not practical.

## Sybase interface

Tip: All connection arguments for Sybase are case-sensitive. Lowercase strings must be enclosed in quotation marks.

The username and password must be enclosed in quotation marks if they contain spaces or nonalphanumeric characters. A default password of NULL is used if the password is omitted.

### SYBBUFSZ option

The SYBBUFSZ parameter specifies the number of rows retrieved from a database view or table to be written to the buffer. The buffer size is dynamically set by the SAS/ACCESS interface to accommodate the number of specified rows when data is read from the table or view. The amount of available system memory should be considered in the assignment of this parameter. If this parameter is omitted from the CONNECT statement, retrieved rows are not written to a buffer, which may adversely affect performance.

## DB2 interface

Tip: All connection arguments for DB2 are case-sensitive. Lowercase strings must be enclosed in quotation marks.

The username and password must be enclosed in quotation marks if they contain spaces or nonalphanumeric characters. A password must be specified if a username is included, unless the authentication is provided through the operating system.

## ODBC, OLE DB, and SQL Server interface

Both relational and nonrelational database management systems may be accessed through Open Database Connectivity (ODBC). A data source is defined for the database in the Windows ODBC manager using an appropriate driver.

### QUALIFIER option

In addition to the SCHEMA option, a qualifier can be set, allowing a three-part identifier for database objects.

Tip: If you are experiencing difficulties connecting to your database, use the PROMPT option with ODBC. It can be specified in either a CONNECT or LIBNAME statement as shown here:

```sql
CONNECT to ODBC (prompt);
LIBNAME bluesky ODBC PROMPT;
```

This option prompts you for your data source, user name, and password using the same windows presented in the ODBC data sources manager.

## Data dictionary

Each DBMS has a data dictionary comprising tables and views with information about users and database objects and structures. The data dictionary can only be accessed through SAS/ACCESS and SQL Pass-Through Facility by those with appropriate authorization.

In the next example the Oracle user system queries the data dictionary *dba_users* table to obtain a list of users in the database. The OPTIONS statement limiting the number of user names reported to fifteen is applied after all rows are retrieved from the database table. The **WHERE** clause added to the inner SELECT statement eliminates system-related user names that contain a dollar sign ($). An **ORDER BY** clause was added to the outer SELECT statement to generate a sorted list of user names from the rows returned to the SAS session by the inner SELECT statement.

```sql
PROC SQL;
OPTIONS OBS=15;
CONNECT to oracle as orablue
    (user=system password=manager path=bluesky);
SELECT *
FROM connection to orablue
    (SELECT username
     FROM dba_users
     WHERE username not like ('%$%'))
ORDER BY username;
DISCONNECT from orablue;
```
