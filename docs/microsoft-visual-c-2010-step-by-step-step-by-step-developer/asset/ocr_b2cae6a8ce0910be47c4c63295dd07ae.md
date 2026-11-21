# 7. Replace the comment in the try block with the code shown in bold here:

```
try
{
    SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
    builder.DataSource = @".\\SQLEXpress";
    builder.InitialCatalog = "Northwind";
    builder.IntegratedSecurity = true;
    dataConnection.ConnectionString = builder.ConnectionString;
}
```

To connect to a SQL Server database, you must construct a connection string that specifies the database to connect to, the instance of SQL Server holding this database, and how the application will identify itself as a valid user of the database to SQL Server. The simplest way to do this is to use a SqlConnectionStringBuilder object. The SqlConnectionStringBuilder class exposes properties for each of the elements of a connection string. You can then read a complete connection string that combines all of these elements in the correct format from the ConnectionString property.

This code uses a SqlConnectionStringBuilder object to build a connection string for accessing the Northwind database running on the instance of SQL Server Express on your computer. The code specifies that the connection will use Windows Authentication to connect to the database. This is the preferred method of access because you do not have to prompt the user for any form of user name or password, and you are not tempted to hard-code user names and passwords into your application.

The connection string is stored in the ConnectionString property of the SqlConnection object, which you will use in the next step.

You can also encode many other elements in the connection string by using the SqlConnectionStringBuilder class—the properties shown in this example are a minimal but sufficient set. See the documentation supplied with Visual Studio 2010 for more details.

# 8. Add the following statement shown in bold to the code in the try block:

```
try
{
    ...
    dataConnection.Open();
}
```

This statement uses the connection string specified by the ConnectionString property of the dataConnection object to open a connection to the database. If the connection is successful, you can use the dataConnection object to perform database commands and queries. If the connection is unsuccessful, the statement throws a SqlException exception.