
## SUMMARY

The subject of data access is a large one, especially in .NET, because there is an abundance of material to cover. This chapter has provided an outline of the main classes in the ADO.NET namespaces and has shown how to use the classes when manipulating data from a data source.

First, the Connection object was explored, using both SqlConnection (SQL Server-specific) and OleDbConnection (for any OLE DB data sources). The programming model for these two classes is so similar that one can normally be substituted for the other, and the code will continue to run.

This chapter also discussed how to use connections properly, so that these scarce resources could be closed as early as possible. All of the connection classes implement the IDisposable interface, called when the object is placed within a using clause. If there is one thing you should take away from this chapter, it is the importance of closing database connections as early as possible.

In addition, this chapter discussed database commands using examples that executed with no returned data, and examples that called stored procedures with input and output parameters. It described various execute methods, including the ExecuteXmlReader() method available only on the SQL Server provider. This vastly simplifies the selection and manipulation of XML-based data.

The generic classes within the System.Data namespace were all described in detail, from the DataSet class through DataTable, DataColumn, DataRow, and on to relationships and constraints. The DataSet class is an excellent container of data, and various methods make it ideal for cross-tier data flow. The data within a DataSet is represented in XML for transport, and in addition, methods are available that pass a minimal amount of data between tiers. The ability to have many tables of data within a single DataSet can greatly increase its usability.

Having the schema stored within a DataSet is one thing, but .NET also includes the data adapter that, along with various Command objects, can be used to select data for a DataSet and subsequently update data in the data store. One of the beneficial aspects of a data adapter is that a distinct command can be defined for each of the four actions: SELECT, INSERT, UPDATE, and DELETE. The system can create a default set of commands based on database schema information and a SELECT statement. For the best performance, however, you should provide your own commands to the data adapter's commands defined appropriately to pass only the necessary information to these stored procedures.

The XSD tool (XSD.EXE) was described, using an example that showed how to work with classes based on an XML schema from within .NET. The classes produced are ready to be used within an application, and their automatic generation can save many hours of laborious typing.

Finally, this chapter discussed some best practices and naming conventions for database development.

Further information about accessing SQL Server databases is provided in Chapter 34, ".NET Programming with SQL Server."

## ADO.NET Entity Framework

### WHAT'S IN THIS CHAPTER?

- The ADO.NET Entity Framework
- Mapping between database tables and entity classes
- Creating entity classes and their features
- Object contexts
- Relationships
- Object queries
- Updates
- LINQ to Entities

The ADO.NET Entity Framework is an object-relational mapping framework that offers an abstraction of ADO.NET to get an object model based on the referential databases. This chapter gives information on the mappings between the database and the entity classes using the Conceptual Schema Definition Language (CSDL), Storage Schema Definition Language (SSDL), and the Mapping Schema Language (MSL). Different relationships between entities are covered, such as one Table-per-Hierarchy of objects, one Table-per-Type, and n-to-n relationships.

This chapter also describes different ways to access the database from the code directly with the Entity Client, using Entity SQL or helper methods that create Entity SQL, and using LINQ to Entities. Object tracking and how the data context holds change information for updating data is also shown.

> This chapter uses the Books, Formula1, and Northwind databases. You can download the Northwind database from msdn.microsoft.com. The Books and Formula1 databases are included with the download of the code samples at http://www.wrox.com.

### OVERVIEW OF THE ADO.NET ENTITY FRAMEWORK

The ADO.NET Entity Framework provides a mapping from the relational database schema to objects. Relational databases and object-oriented languages define associations differently. For example, the Microsoft sample database Northwind contains the Customers and Orders tables. To access all the Orders rows for a customer, you need to do a SQL join statement. With object-oriented languages, it is more common to define a Customer and an order class and access the orders of a customer by using an Orders property from the Customer class.

For object-relational mapping since .NET 1.0, it was possible to use the DataSet class and typed datasets. Datasets are very similar to the structure of a database containing DataTable, DataRow, DataColumn, and DataRelation classes instead of offering object-support. The ADO.NET Entity Framework gives support to directly define entity classes that are completely independent of a database structure and map them to tables and associations of the database. Using objects with the application, the application is shielded from changes in the database.

The ADO.NET Entity Framework makes use of Entity SQL to define entity-based queries to the store. LINQ to Entities makes it possible to use the LINQ syntax to query data. An entity context keeps knowledge about entities that are changed, to have information when the entities should be written back to the store.

The namespaces that contain classes from the ADO.NET Entity Framework are listed in the following table.

| NAMESPACE | DESCRIPTION |
|---|---|
| System.Data | This is a main namespace for ADO.NET. With the ADO.NET Entity Framework. This namespace contains exception classes related to entities — for example MappingException and QueryException. |
| System.Data.Common | This namespace contains classes shared by .NET data providers. The class DbProviderServices is an abstract base class that must be implemented by an ADO.NET Entity Framework provider. |
| System.Data.Common.CommandTrees | This namespace contains classes to build an expression tree. |
| System.Data.Entity.Design | This namespace contains classes used by the designer to create Entity Data Model (EDM) files. |
| System.Data.EntityClient | This namespace specifies classes for the .NET Framework Data Provider to access the Entity Framework. EntityConnection, EntityCommand, and EntityDataReader can be used to access the Entity Framework. |
| System.Data.Objects | This namespace contains classes to query and update databases. The class ObjectContext encapsulates the connection to the database and serves as a gateway for create, read, update, and delete methods. The class ObjectQuery represents a query against the store. CompiledQuery is a cached query. |
| System.Data.Objects.DataClasses | This namespace contains classes and interfaces required for entities. |

### ENTITY FRAMEWORK MAPPING

The ADO.NET Entity Framework offers several layers to map database tables to objects. You can start with a database schema and use a Visual Studio item template to create the complete mapping. You can also start designing entity classes with the designer and map it to the database where the tables and associations between the tables can have a very different structure.

The layers that need to be defined are as follows:

- Logical — This layer defines the relational data.
- Conceptual — This layer defines the .NET classes.
- Mapping — This layer defines the mapping from .NET classes to relational tables and associations.
