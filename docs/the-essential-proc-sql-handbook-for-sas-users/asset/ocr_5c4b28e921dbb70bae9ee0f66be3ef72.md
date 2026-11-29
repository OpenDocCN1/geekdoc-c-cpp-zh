The SAS/ACCESS LIBNAME statement is supported for DB2, Oracle, Informix, Teradata, OLE DB, Sybase, ODBC, and PC files.

The SAS/ACCESS interface to CA-OpenIngres was discontinued in Version 9. In addition, SAS/ACCESS interfaces to DB2 and Oracle under VM and the Rdb interface under Alpha/OpenVMS, OS/2, and OpenVMS VAX platforms have also been discontinued.

Microsoft SQL Server databases are accessed through ODBC in a Windows Environment. SAS Version 9 introduced access to Microsoft SQL Server databases in UNIX environments using the SQL Pass-Through Facility.

A SAS/ACCESS LIBNAME engine, PC files was added in SAS Release 9.1 for Microsoft Access and Excel.

An example of a LIBNAME statement referencing a schema called blue sky in an Oracle database called master is shown below. The user name and password are included in the LIBNAME statement. By default the schema consists of objects owned by the user which in this case would be scott’s schema. The schema option is used here to open access to a collection of objects owned by blue sky. Only those objects that the user scott has been granted access to in the blue sky schema are available.

```
```
LIBNAME  bluesky ORACLE
user = scott password = tiger path = master schema =
bluesky;
```
```

Subsequent references to a permanent table includes both a first-level and second-level name. The first-level name refers to the library name referenced in the LIBNAME statement. The second-level name identifies the specific table in the database.

**Tip**: Multiple LIBNAME statements can be issued for a SAS session, allowing for a link to one or more database locations and SAS data libraries.

If the LIBNAME statement references a database, the table will be stored in that database. An example of the creation of a table called orders in the blue sky schema stored in the master database is shown below. The CREATE statement is executed by the user scott; it will be successful only if the user has the necessary privileges in the database. The newly created table will belong to the blue sky schema.

All database objects created using PROC SQL are associated with the schema of the user indicated in the LIBNAME statement unless the SCHEMA option is set. A schema is a collection of objects owned by a user. Essentially, each database object has a two-level name, with a user ID used as a qualifier. By default, each time you connect to a database you are working within your own schema.