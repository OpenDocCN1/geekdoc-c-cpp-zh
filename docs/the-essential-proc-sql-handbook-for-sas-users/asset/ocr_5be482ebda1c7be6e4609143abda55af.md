**Tip:** If you are experiencing difficulties connecting to your database, use the PROMPT option with ODBC. It can be specified in either a CONNECT or LIBNAME statement as shown here:

```
CONNECT to ODBC (prompt);
LIBNAME bluesky ODBC PROMPT;
```

This option prompts you for your data source, user name, and password using the same windows presented in the ODBC data sources manager.

# # Data dictionary

Each DBMS has a data dictionary comprising tables and views with information about users and database objects and structures. The data dictionary can only be accessed through SAS/ACCESS and SQL Pass-Through Facility by those with appropriate authorization.

In the next example the Oracle user system queries the data dictionary *dba_users* table to obtain a list of users in the database. The OPTIONS statement limiting the number of user names reported to fifteen is applied after all rows are retrieved from the database table. The **WHERE** clause added to the inner SELECT statement eliminates system-related user names that contain a dollar sign ($). An **ORDER BY** clause was added to the outer SELECT statement to generate a sorted list of user names from the rows returned to the SAS session by the inner SELECT statement.

```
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