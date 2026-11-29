A history of the development of ADONET 2.0 is first introduced in this chapter. Different data-related objects are discussed such as Data Access Object (DAO), Remote Data Object (RDO), Open Database Connectivity (ODBC), OLE DB, and the ADO. The difference between the ADO and the ADO.NET is provided in detail.

Fundamentally, the ADONET is a class container and it contains three basic components: Data Provider, DataSet, and DataTable. Furthermore, the Data Provider contains four subcomponents: Connection, Command, TableAdapter, and DataReader. You should keep in mind that the Data Provider comes in multiple versions based on the type of database you are using in your applications. So from this point of view, all four sub-components of the Data Provider are called Data Provider-dependent components. The popular versions of the Data Provider are:

+   - OLE DB Data Provider
+   - ODBC Data Provider
+   - Microsoft SQL Server Data Provider
+   - Oracle Data Provider

Each version of Data Provider is used for one specific database. One exception is that both OLE DB and ODBC Data Providers can work for some other databases, such as Microsoft Access, Microsoft SQL Server, and Oracle databases. In most cases, you should use the matched version of the Data Provider for a specific database. Even the OLE DB and ODBC can work for that kind of database since the former can provide more efficient processing technique and faster accessing and manipulating speed compared with the latter.

To access and manipulate data in databases, you can use one of two ADONET 2.0 architectures: You can use the DataAdapter to access and manipulate data in the DataSet that is considered as a DataTables collector by executing some properties of the DataAdapter, such as SelectCommand, InsertCommand, UpdateCommand, and DeleteCommand. Alternatively, you can treat each DataTable as a single table object and access and manipulate data in each table by executing the different methods of the Command object, such as ExecuteReader and ExecuteNonQuery.

A key point in using the Connection object of the Data Provider to set up connection between your applications and your data source is the connection string, which has a different format and style depending on the database you are using. The popular components of the connection string include Provider, Data Source, Database, User ID, and Password. But some connection strings only use a limited number of components, such as the Data Provider for the Oracle database.

An important point in using the Command object to access and manipulate data in your data source is the Parameter component. The Parameter class contains all properties and methods that can be used to set up specific parameters for the Command object. Each Parameter object contains a set of parameters, and each Parameter object can be assigned to the Parameters collection that is one property of the Command object.

The latest version of ADONET, ADO.NET 3.5 is discussed with some examples in the last section in this chapter. The properties and functionalities of the ADONET 3.5 Entity Framework (EF) and ADO.NET 3.5 Entity Framework Tools (EFT) are discussed in detail. The core of ADONET 3.5 EF, Entity Data Model, and associated Item