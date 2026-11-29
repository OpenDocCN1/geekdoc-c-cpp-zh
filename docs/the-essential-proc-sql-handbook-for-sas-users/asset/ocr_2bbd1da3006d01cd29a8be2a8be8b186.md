**Tip:** Optional clauses such as ORDER BY, WHERE and GROUP BY may be added to both the inner and outer SELECT statements.

# ## EXECUTE statement

*General form:*

```
```
EXECUTE (DBMS-specific-SQL-statement) BY dbms-name|alias
```
```

Statements other than SELECT are issued directly to a DBMS through an EXECUTE statement. All statements included in an EXECUTE statement are written using database-specific SQL options and syntax. Processing of EXECUTE SQL statements is handled exclusively by the database.

The EXECUTE statement is limited to a single SQL statement such as SELECT, UPDATE, or GRANT. When entering new rows of data into an existing table, a separate EXECUTE statement is required for each INSERT statement.

**Tip:** The EXECUTE statement provides the ability to submit database-specific SQL statements directly to a database from your SAS session.

# ## DISCONNECT statement

*General form:*

```
```
DISCONNECT FROM <dbms-name | alias>
```
```

A DISCONNECT statement is issued to sever the connection to a database. If more than one database connection is active, the database alias assigned on the CONNECT statement must be included or all database connections will be terminated.

# ## SAS/ACCESS LIBNAME statement

As of SAS Version 8, the LIBNAME statement can be used to specify a connection to either a DBMS or a traditional SAS library. The parameters necessary to establish a connection with the database are added to the LIBNAME statement or the USING clause.