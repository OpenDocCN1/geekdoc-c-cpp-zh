+   integrated security=SSPI — This uses Windows Authentication to connect to the database, which is highly recommended over using a username and password within the source code.

+   database=Northwind — This describes the database instance to connect to; each SQL Server process can expose several database instances.

> NOTE In case you forget the format of database connection strings (as many of us do now and then), the following URL is very handy: http://www.connectionstrings.com.

The Northwind example opens a database connection using the defined connection string and then closes that connection. Once the connection has been opened, you can issue commands against the data source; and when you are finished, the connection can be closed.

SQL Server has another mode of authentication: It can use Windows integrated security, so that the credentials supplied at logon are passed to SQL Server. This is accomplished by removing the uid and pwd portions of the connection string and adding Integrated security=SSPI.

In the download code available for this chapter is the file login.cs, which simplifies the examples in this chapter. It is linked to all the sample code and includes database connection information used for the examples; you can alter this to supply your own server name, user, and password as appropriate. This, by default, uses Windows integrated security; however, you can change the username and password as appropriate.

# Managing Connection Strings

In the initial release of .NET, it was up to the developer to manage the database connection strings, which was often done by storing a connection string in the application configuration file or, more commonly, hard-coding it somewhere within the application itself.

Beginning with .NET 2.0, you have a predefined way to store connection strings and even use database connections in a type-agnostic manner—for example, you can write an application and then plug in various database providers, all without altering the main application.

To define a database connection string, you should use the <connectionStrings> section of the configuration file. Here, you can specify a name for the connection and the actual database connection string parameters; in addition, you can specify the provider for the connection type. Here is an example:

```
<configuration>
...
<connectionStrings>
<add name="Northwind"
providerName="System.Data.SqlClient"
connectionString="server=(local);integrated security=SSPI;database=Northwind" />
</connectionStrings>
</configuration>
```

You use this same connection string in the other examples in this chapter.

Once the database connection information has been defined within the configuration file, you need to utilize it within the application. You will most likely want to create a method such as the following to retrieve a database connection based on the name of the connection:

```
private DbConnection GetDatabaseConnection ( string name )
{
ConnectionStringsSettings settings =
ConfigurationManager.ConnectionStrings[name];
```