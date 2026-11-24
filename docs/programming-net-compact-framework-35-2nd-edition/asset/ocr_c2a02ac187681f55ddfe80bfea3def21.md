here we cover some of the differences between SQL Server CE and SQL Server that you might encounter while using the .NET Compact Framework's ADO.NET classes.

We begin by recapping some statements regarding the differences between SQL Server and SQL Server CE as they relate to accessing each from your application.

+   Connecting to a SQL Server database is more complicated than connecting to a SQL Server CE database.
+   - A network connection to the server must exist.
+   - One server can host multiple SQL Servers.
+   - One SQL Server can contain many databases.
+   - SQL Server provides for detailed user access security.

+   The syntax is more complete in SQL Server than in SQL Server CE.
+   - Views, triggers, functions, and stored procedures are supported.
+   - GRANT, REVOKE, and DENY statements are supported, along with system stored procedures for maintaining user access rights.
+   - The ANSI standard INFORMATION_SCHEMA views are supported.

+   Data integrity is more rigorous in SQL Server than in SQL Server CE.
+   - Triggers and stored procedures provide for additional server-side data checking that cannot be overridden by the application.
+   - User access permissions can be granted at the table and stored procedure levels.

+   Stored procedures are supported in SQL Server but not in SQL Server CE.
+   - Parameterized application functionality can be defined on the server and invoked from the client.
+   - The SqlCommand class contains built-in support for stored procedures.

+   Some System.Data.SqlServerCE classes, properties, methods, and events are not available in System.Data.SqlClient.
+   - No Engine class exists. Instead, databases must be created by submitting DDL statements.
+   - The data reader's Seek method is not supported.

+   The relationship between a connection and a data reader is different.
+   - SQL Server allows multiple open connections but only one open reader per open connection.
+   - SQL Server CE allows only one open connection but multiple open readers per open connection.