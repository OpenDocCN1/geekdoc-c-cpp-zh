This LINQ technology, LINQ to Entities, allows developers to create flexible, strongly typed queries against the Entity Framework object context by using LINQ expressions and the LINQ standard query operators directly from the development environment. The queries are expressed in the programming language itself and not as string literals embedded in the application code, as is usually the case in applications written in the Microsoft .NET Framework 2.0. Syntax errors as well as errors in member names and data types will be caught by the compiler and reported at compile time, reducing the potential for type problems between the Entity Data Model and the application.

LINQ to Entities queries use the Object Services infrastructure. The ObjectContext class is the primary class for interacting with an Entity Data Model as CLR objects. The developer constructs a generic ObjectQuery instance through the ObjectContext. The ObjectQuery generic class represents a query that returns an instance or collection of typed entities. The returned entity objects are updatable and are located in the object context. This is also true for entity objects that are returned as members of anonymous types.

# 4.7.1 Object Services Component

Object Services is a component of the Entity Framework that enables you to query, insert, update, and delete data, expressed as strongly typed common language runtime (CLR) objects that are instances of entity types. Object Services supports both LINQ and Entity SQL queries against types defined in an Entity Data Model (EDM). Object Services materializes returned data as objects and propagates object changes back to the persisted data store. It also provides facilities for tracking changes, binding objects to controls, and handling concurrency. Object Services is implemented by classes in the System.Data.Objects and System.Data.Objects.DataClasses namespaces.

# 4.7.2 ObjectContext Component

The ObjectContext class encapsulates a connection between the .NET Framework and the database. This class serves as a gateway for Create, Read, Update, and Delete operations, and it is the primary class for interacting with data in the form of objects that are instances of entity types defined in an EDM. An instance of the ObjectContext class encapsulates the following:

+   - A connection to the database, in the form of an EntityConnection object
+   - Metadata that describes the model, in the form of a MetadataWorkspace object
+   - An ObjectStateManager object that manages objects persisting in the cache

The Entity Framework tools consume a conceptual schema definition language (CSDL) file from a relational database and generate the object-layer code. This code is used to work with entity data as objects and to take advantage of Object Services functionality. This generated code includes the following data classes:

+   - A class that represents the EntityContainer for the model and is derived from ObjectContext
+   - Classes that represent entities and inherit from EntityObject