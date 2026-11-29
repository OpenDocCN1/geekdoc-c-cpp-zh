As shown in Table 3.2, this Data Provider is a new version and it can only work for the SQL Server version 7.0 and later. If an old version of SQL Server is used, you need to use either an OLE DB.NET or a SQLOLEDB Data Provider.

# 3.4.1.4 Oracle Data Provider

This Data Provider is an add-on component to the .NET Framework that provides access to the Oracle database. All classes related to this Data Provider are located in the System.Data.OracleClient namespace. This provider relies upon Oracle Client Interfaces provided by the Oracle Client software. You need to install the Oracle Client software on your computer to use this Data Provider.

Microsoft provides multiple ways to access the data stored in an Oracle database, such as Microsoft ODBC for Oracle and OLE DB. You should use this Oracle Data Provider to access the data in an Oracle data source since this one provides the most efficient way to access the Oracle database.

This Data Provider can only work for the recent versions of the Oracle database such as 8.1.7 and later. For old versions of the Oracle database, you need to use either MSDAO RA or an OLE DB.NET.

As we mentioned in the previous parts, all different Data Providers use the similar objects, properties, and methods to perform the data operations for the different databases. In the following sections, we will make a detailed discussion for these similar objects, properties, and methods used for the different Data Providers.

# 3.4.2 Connection Class

As shown in Figures 3.1 and 3.2, the Data Provider contains four subclasses and the Connection component is one of them. This class provides a connection between your applications and the database you selected to connect to your project. To use this class to set up a connection between your application and the desired database, you need first to create an instance or an object based on this class. Depending on your applications, you can create a global connection instance for your entire project or you can create some local connection objects for each of your form windows. Generally a global instance is a good choice since you do not need to perform multiple open and close operations for connection objects. A global connection instance is used in all sample projects in this book.

The Connection object you want to use depends on the type of the data source you selected. Data Provider provides four different Connection classes and each one is matched to one different database. Table 3.3 lists these popular Connection classes used for the different data sources.

The new keyword is used to create a new instance or object of the Connection class. Although different Connection classes provide different overloaded constructors, two popular constructors are utilized widely for Visual C#.NET 2008. One of them does not accept any argument, but another one accepts a connection string as the argument, and this constructor is the most commonly used for data connections.

The connection string is a property of the Connection class, and it provides all necessary information to connect to your data source. Regularly this connection string contains