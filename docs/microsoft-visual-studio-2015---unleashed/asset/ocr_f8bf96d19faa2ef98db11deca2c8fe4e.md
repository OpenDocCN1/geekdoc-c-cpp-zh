![](bbox=[0.12, 0.07, 0.88, 0.3])

FIGURE 13.28 Publishing a database.

# Note

You don't have to use Visual Studio to do the actual schema deployment to the server. By building the database project, you are generating a SQL script file with all the necessary SQL commands. You can execute that script file from within any tool that understands T-SQL (including SQL Server Management Studio itself). This is useful when the actual schema change is implemented by someone in the DBA role, who might or might not have Visual Studio installed, or who might have a specific tool that he is required to use for schema propagation.

# Creating Database Objects in Managed Code

Database objects are commonly implemented using some dialect of the SQL language. This is true with SQL Server as well, and as we have just reviewed, the Visual Studio database project allows you to craft our database objects using SQL. But using that same project, you can also design database objects using C#.

SQL Server 2005 introduced the capability of authoring SQL objects in managed code. So, instead of using Transact SQL, you can actually write your stored procedures, queries, views, and so on using C#. These are run under the auspices of SQL Server's own version of the .NET Common Language Runtime (CLR).

The SQL Server CLR supports a variety of object types that can be written in C#:

+   - Stored procedures
+   - Triggers
+   - Aggregates
+   - User-defined functions
+   - User-defined types

The following sections look at how to go about creating a straightforward stored procedure using C# instead of T-SQL.