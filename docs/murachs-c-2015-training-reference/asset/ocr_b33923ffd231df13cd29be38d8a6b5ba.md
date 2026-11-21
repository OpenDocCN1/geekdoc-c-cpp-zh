# # An introduction to ADO.NET

ADO.NET (ActiveX Data Objects .NET) is the primary data access API for the .NET Framework. It provides the classes that you use as you develop database applications with C# as well as other .NET languages. These classes can be divided into two categories: the .NET data providers, which provide the classes that you use to access the data in a database, and datasets, which provide the classes that you use to store and work with data in your applications.

# # The .NET data providers

A .NET data provider is a set of classes that enable you to access data that’s managed by a particular database server. All .NET data providers must include core classes for creating the four types of objects listed in the first table in figure 17-10. You’ll learn more about how these objects work in the topics that follow.

The second table in this figure lists the three data providers that come with the .NET Framework. The SQL Server data provider is designed to provide efficient access to a Microsoft SQL Server database. The OLE DB data provider is a generic data provider that can access any database that supports the industry standard OLE DB interface. Although you can use the OLE DB data provider to access a SQL Server database, you shouldn’t do that unless you plan on migrating the data to another database since the SQL Server data provider is optimized for accessing SQL Server data. The ODBC provider lets you access any database that can work with ODBC, another industry standard database interface.

Although the current.NET Framework also includes an Oracle provider, it has been deprecated and will be dropped from a future release of the .NET Framework. Because of that, you shouldn’t use this provider for new application development. Instead, you can use the .NET data provider that’s available from Oracle.

In addition to the .NET data provider developed by Oracle, several other database vendors have developed .NET data providers that are optimized for use with their databases. For example, .NET data providers are available for the popular MySQL database and for SQL Anywhere. Before you develop an application using the OLE DB or ODBC providers, then, you should check with your database vendor to see if a specialized .NET data provider is available.

The third table in this figure lists the names of the classes you use to create objects using the SQL Server, OLE DB, or ODBC provider. Notice that these classes use prefixes (“Sql,” “OleDb,” and “Odbc”) to indicate which provider each class belongs to.

When you develop a C# application that uses ADO.NET, you’ll want to add a using directive for the namespace that contains the data provider classes at the beginning of each source file that uses those classes. That way, you won’t have to qualify the references to these classes. These namespaces are listed in the second table in this figure.