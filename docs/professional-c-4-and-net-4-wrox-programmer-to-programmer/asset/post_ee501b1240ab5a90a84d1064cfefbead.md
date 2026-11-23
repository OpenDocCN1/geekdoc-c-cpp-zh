
different views of the same underlying architecture. In addition, you visited XPath, XSL transforms, and the debugging features added to Visual Studio.

Finally, you serialized objects to XML and were able to bring them back with just a couple of method calls.

XML will be an important part of your application development for years to come. The .NET Framework has made available a very rich and powerful toolset for working with XML.

This chapter also focused on using LINQ to XML and some of the options available to you in reading and writing from XML files and XML sources, whether the source is static or dynamic.

Using LINQ to XML, you are able to have a strongly typed set of operations for performing CRUD operations against your XML files and sources. However, you can still use your XmlReader and XmlWriter code along with the LINQ to XML capabilities.

This chapter also introduced the LINQ to XML helper objects of XDocument, XElement, XNamespace, XAttribute, and XComment. You will find these are outstanding objects that make working with XML easier than ever before.

## .NET Programming with SQL Server

### WHAT'S IN THIS CHAPTER?

- Hosting the .NET runtime with SQL Server
- Classes from the namespace System.Data.SqlServer
- Creating user-defined types and aggregates
- Stored procedures
- User-defined functions
- Triggers
- Using XML data types

SQL Server 2005 was the first version of this database product to host the .NET runtime. In fact, it was the first new version of Microsoft's SQL Server product in nearly six years. It allows running .NET assemblies in the SQL Server process. Furthermore, it enables you to create stored procedures, functions, and data types with .NET programming languages such as C# and Visual Basic.

> This chapter requires a SQL Server edition hosting the CLR. This is possible with SQL Server 2005 or a later version. SQL Server 2005 and 2008 require .NET 3.5. So with the server-side projects of this chapter, the CLR version must be set to 3.5.
>
> The samples in this chapter use a newly created SqlServerSampleDB database that you can download with the code samples and the AdventureWorks database. The AdventureWorks database is a sample database from Microsoft that you can install as an optional component with SQL Server.
>
> SQL Server has many features that are not directly associated with the CLR, such as many T-SQL improvements, but they are not covered in this book. To get more information about these features, you can read Wrox's Professional Microsoft SQL Server 2008 Programming (Wiley Publishing, Inc., ISBN 978-0-470-25702-9).

### .NET RUNTIME HOST

SQL Server is a host of the .NET runtime. In versions prior to CLR 2.0, multiple hosts already existed to run .NET applications; for example, a host for Windows Forms and a host for ASP.NET. Internet Explorer is another runtime host that allows running Windows Forms controls.

SQL Server allows running a .NET assembly inside the SQL Server process, where it is possible to create stored procedures, functions, data types, and triggers with CLR code.

Every database that makes use of CLR code creates its own application domain. This guarantees that CLR code from one database doesn’t have any influence on any other database.

> You can read more about application domains in Chapter 18, “Assemblies.”

An important factor in programming for SQL Server is security. SQL Server as a .NET runtime host defines permission levels: safe, external, and unsafe.

- Safe — With the safety level safe, only computational CLR classes can be used. The assembly is able to perform only local data access. The functionality of these classes is similar to a T-SQL stored procedure. The code access security defines that the only .NET programming is execution of CLR code.

- External — With the safety level external, it is possible to access the network, file system, registry, or other databases with client-side ADO.NET.

- Unsafe — The safety level unsafe means that everything can happen, because this safety level allows you to invoke native code. Assemblies with the unsafe permission level can be installed only by a database administrator.

With SQL Server 2008 you need to use a target framework set to version 2.0 because the assemblies from this version are trusted with SQL Server 2008.

To enable custom .NET code to be run within SQL Server, the CLR must be enabled with the sp_configure stored procedure:

```
sp_configure [clr enabled], 1
reconfigure
```

The attribute class HostProtectionAttribute in the namespace System.Security.Permissions is suited for protection of the hosting environment. With this attribute, it is possible to define whether a method uses shared state, exposes synchronization, or controls the hosting environment. Because such behavior is usually not needed within SQL Server code (and could influence the performance of the SQL Server), assemblies that have these settings applied are not allowed to be loaded in SQL Server with safe and external safety levels.

For using assemblies with SQL Server, the assembly can be installed with the CREATE ASSEMBLY command. With this command, the name of the assembly used in SQL Server, the path to the assembly, and the safety level can be applied:

```
CREATE ASSEMBLY mylibrary FROM 'c:/ProcSharp/SqlServer/Demo.dll'
WITH PERMISSION SET = SAFE
```

With Visual Studio 2010, the permission level of the generated assembly can be defined with the Database tab of the project properties, as shown in Figure 34-1.

![](img/70ec1e507fa16a933b9a183760a019c9_1018_0.png)

FIGURE 34-1

### MICROSOFT.SQLSERVER.SERVER

Chapter 30, “Core ADO.NET,” discusses classes from the namespace System.Data.SqlClient. This section discusses another namespace, the Microsoft.SqlServer.Server namespace. The Microsoft.SqlServer.Server namespace includes classes, interfaces, and enumerations specific to the .NET Framework. However, many of the System.Data.SqlClient classes are also needed within server-side code as you will see.

The following table lists the major classes from the Microsoft.SqlServer.Server namespace and their functionality.

| CLASS | DESCRIPTION |
| :--- | :--- |
| SqlContext | Like an HTTP context, the SQL context is associated with the request of a client. With static members of the SqlContext class, SqlPipe, SqlTriggerContext, and WindowsIdentity can be accessed. |
| SqlPipe | With the SqlPipe class, results or information can be sent to the client. This class offers the methods ExecuteAndSend(), Send(), and SendResultsRow(). The Send() method has different overloads to either send a SqlDataReader, SqlDataRecord, or string. |
| SqlDataRecord | The SqlDataRecord represents a single row of data. This class is used in conjunction with SqlPipe to send or receive information from the client. |
| SqlTriggerContext | The SqlTriggerContext class is used within triggers. This class provides information about the trigger that was fired. |

This namespace also includes several attribute classes: SqlProcedureAttribute, SqlFunctionAttribute, SqlUserDefinedAttribute, and SqlTriggerAttribute. These classes are used for deployment of stored procedures, functions, user-defined types, and triggers in SQL Server. When deploying from Visual Studio, it is required that you apply these attributes. When deploying the database objects using SQL statements, these attributes are not necessary to help, because some properties of these attributes influence the characteristics of the database objects.

You see these classes in action later in this chapter when writing stored procedures and user-defined functions is discussed, but first, the following section looks into creating user-defined types with C#.

### USER-DEFINED TYPES

User-defined types (UDTs) can be used similarly to normal SQL Server data types to define the type of a column in a table. With older versions of SQL Server, it was already possible to define UDTs. Of course, these UDTs could be based only on SQL types, such as the ZIP type shown in the following code. The stored procedure sp_addtype allows you to create user-defined types. Here the user-defined type ZIP is based on the char data type with a length of 5. NOT NULL specifies that NULL is not allowed with the ZIP data type. By using ZIP as a data type, it is no longer necessary to remember that it should be 5 char long and not null.

```
EXEC sp_addtype 'ZIP', 'CHAR(5)', 'NOT NULL';
```

With SQL Server 2005 and later, UDTs can be defined with CLR classes. However, this feature is not meant to add object orientation to the database; for example, to create a Person class to have a Person data type. SQL Server is a relational data store, and this is still true with UDTs. You cannot create a class hierarchy of UDTs, and it is not possible to derive properties of UDTs with a SELECT statement. If properties of UDTs should be available, for example, FirstName or LastName, they must be accessible as a part of a Person object must be sorted (for example, by FirstName or LastName), it is still possible to define columns for first name or last name inside a Persons table or to use the XML data type.

UDTs are meant for very simple data types. Before .NET, it was also possible to create custom data types; for example, the ZIP data type. With UDTs it is not possible to create a class hierarchy, and they are not meant to get complex data types to the database. One requirement of a UDT is that it must be convertible to a string, because the string representation is used to display the value.

How the data is stored within SQL Server can be defined; either an automatic mechanism can be used to store the data in a native format, or you can convert the data to a byte stream to define how the data should be stored.

### Creating UDTs

In this example, you create a SqlCoordinate type representing the world coordinates longitude and latitude for easily defining the location of places, cities, and the like. To create CLR objects with Visual Studio, create a new Visual C# SQL CLR Database Project in the category Database Projects + SQL Server, and add a UDT by using the User-Defined Type template from the Solution Explorer. The name of the UDT should be SqlCoordinate.

With the template, the base functionality of a custom type is already defined:

```
using System;
using System.Data;
using System.Data.SqlClient;
using System.Data.SqlTypes;
using Microsoft.SqlServer.Server;

[Serializable]
[Microsoft.SqlServer.Server.SqlUserDefinedType(Format.Native)]
public struct SqlCoordinate : INullable
{
    public override string ToString()
    {
        // Replace the following code with your code
        return "";
    }

    public bool IsNull
    {
        get
        {
            // TODO: Insert code here
            return false;
        }
    }
}
