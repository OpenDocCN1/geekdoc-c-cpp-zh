# Tip

If you just want to quickly see the data contents of any given table, you can right-click the table within the Server Explorer and then select Show Table Data. This initiates a new query/view designer with a `SELECT *` statement for the given table. By default, only the results pane is visible. This functionality is ideal for testing scenarios in which you need to quickly edit data in the database or observe the effects of SQL statements on a table.

# Creating Views

Views are virtual tables. They look and act just like tables in the database but are, in reality, `select` statements that are stored in the database. When you look at the content of a view, you are actually looking at the resultset for a select statement.

Because views are implemented as select statements, you create them using the query/view designer tool. In Server Explorer, right-click the Views folder under the database where you want to create the view and select Add New View. From there, you build the `select` statement just as you would for any other SQL statement.

Clicking the Update button creates (or updates) the view in the database.

# Developing Stored Procedures

A stored procedure is a SQL statement (or series of statements) stored in a database and compiled. With SQL Server, stored procedures consist of Transact-SQL (T-SQL) code and have the capability to involve many coding constructs not typically found in ad hoc queries. For instance, you can implement error-handling routines within a stored procedure and even call into operating-system functions with so-called extended stored procedures.

For a given database, right-click the stored procedures folder in Server Explorer and select Add New Stored Procedure. A template for a stored procedure will open in the query designer. The SQL Editor is a close sibling to Visual Studio’s Code Editor; it includes support for IntelliSense, syntax coloring, breakpoints, and the more general text-editing features (cut-copy-paste, word wrapping, and so on).

# Tip

Remember: if you don’t see the `Stored Procedures` folder within Server Explorer, you are likely not connecting to the data source using the native SQL Server provider. If that is the case, just add another connection to the database using the SQL Server provider.

Figure 13.17 shows the beginnings of a stored procedure in the SQL Editor window.