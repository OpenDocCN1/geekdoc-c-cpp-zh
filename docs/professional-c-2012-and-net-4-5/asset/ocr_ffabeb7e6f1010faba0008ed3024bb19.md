First, mapping information is all done via C# code. This chapter provides information about all these programming models.

You will learn about the mappings between the database and the entity classes using the Conceptual Schema Definition Language (CSDL), the Storage Schema Definition Language (SSDL), and the Mapping Schema Language (MSL). Different relationships between entities are covered, such as the one table per hierarchy of objects, one table per type, and n-to-n relationships.

This chapter also describes different ways to access the database from the code directly with the EntityClient provider, using Entity SQL or helper methods that create Entity SQL, and using LINQ to Entities. Also described are object tracking and how the data context holds change information for updating data. Finally, you’ll learn how POCO (Plain Old CLR Objects) can be used with the Entity Framework, and how to use the Code First programming model.

> NOTE This chapter uses the Books and Formulal databases. These databases are included with the download of the code samples at http://www.wrox.com.

The ADO.NET Entity Framework provides a mapping from the relational database schema to objects. Relational databases and object-oriented languages define associations differently. For example, the sample database Formulal contains the Racers and RaceResults tables. To access all the RaceResults rows for a racer, you need to do a SQL join statement. With object-oriented languages, it is more common to define a Racer class and a RaceResult class and access the race results of a racer by using a RaceResults property from the Racer class.

For object-relational mapping since .NET 1.0, it has been possible to use the DataSet class and typed data sets. Data sets are very similar to the structure of a database containing DataTable, DataRow, DataColumn, and DataRelation classes instead of offering object-support. The ADO.NET Entity Framework supports directly defining entity classes that are completely independent of a database structure and mapping them to tables and associations of the database. Using objects with the application, the application is shielded from changes in the database.

The ADO.NET Entity Framework offers Entity SQL to define entity-based queries to the store (an extension to T-SQL). LINQ to Entities makes it possible to use the LINQ syntax to query data. An object context acts as a bridge regarding entities that are changed, retaining information for when the entities should be written back to the store.

The namespaces that contain classes from the ADO.NET Entity Framework are listed in the following table:

| NAMESPACE | DESCRIPTION |
| :--- | :--- |
| System.Data | A main namespace for ADO.NET. With the ADO.NET Entity Framework, this namespace contains exception classes related to entities—for example, MappingException and QueryException. |
| System.Data.Common | Contains classes shared by .NET data providers. The class DbProviderServices is an abstract base class that must be implemented by an ADO.NET Entity Framework provider. |
| System.Data.Common.CommandTrees | Contains classes to build an expression tree. |
| System.Data.Entity | Contains classes for the Code First development model. |
| System.Data.Entity.Design | Contains classes used by the designer to create Entity Data Model (EDM) files. |