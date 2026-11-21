# An introduction to ADO.NET

ADO.NET (ActiveX Data Objects) is the primary data access API for the .NET Framework. It provides the classes that are used when you develop database applications. The topics that follow introduce you to the important ADO.NET concepts.

# How the basic ADO.NET components work

Figure 12-10 presents the primary ADO.NET objects that are used when you develop database applications. To start, the data that’s retrieved from a database is stored in a dataset that contains one or more data tables. Then, the data in the data tables can be displayed in one or more controls on the page. When the data in a control is updated, the change is reflected in the data table and is passed on to the database.

To manage the flow of data between a dataset and a database, ADO.NET uses a data adapter. The data adapter uses commands that define the SQL statements to be issued. If a command contains a SELECT statement, for example, the command connects to the database using a connection and passes the SELECT statement to the database. After the SELECT statement is executed, the result set it produces is sent back to the data adapter, which stores the results in the data table.

To update the data in a database, the data adapter can use a command that contains an INSERT, UPDATE, or DELETE statement for a data table. Then, the command uses the connection to connect to the database and perform the requested operation.

When you use a SQL data source to work with the data in a database as shown in chapter 4, the data is stored in a dataset by default. Then, the data source provides the information ADO.NET needs to connect to the database, and it specifies the SQL statements ADO.NET uses to retrieve and update the data. You’ll learn more about that in the chapters that follow.

The ADO.NET classes for the data adapters, commands, and connections that work directly with a database are provided by the .NET data providers. The .NET Framework currently includes data providers for SQL Server, OLE DB, and ODBC. You can use a SQL data source to work with any of these data providers. (Although the .Net Framework also includes a data provider for Oracle, it has been deprecated and you shouldn’t use it).

Although it’s not apparent in this figure, the data in a dataset is independent of the database that the data was retrieved from. In fact, when you use a SQL data source, the connection to the database is automatically closed after each operation. Because of that, the application must work with the copy of the data that’s stored in the dataset. The architecture that’s used to implement this type of data processing is referred to as a disconnected data architecture.

Although a disconnected data architecture is more complicated than a connected architecture, it improves system performance by using fewer system resources for maintaining connections. It also works well with ASP.NET web applications, which are inherently disconnected.