If you use this prefix and do not qualify the database/owner of the stored procedure, SQL Server looks in the current scope and then jumps into the master database to search for the stored procedure there. Without the sp_ prefix, your users would get an error a little earlier. Even worse is creating a local stored procedure (one within your database) that has the same name and parameters as a system stored procedure. Avoid this at all costs. When in doubt, do not prefix.

When calling stored procedures, always prefix them with the owner of the procedure, as in dbo .selectWidget. This is slightly faster than not using the prefix, because SQL Server has less work to do to find the stored procedure. Something like this is not likely to have a huge impact on the execution speed of your application, but it is a free tuning trick.

Above all, when naming entities, whether within the database or within code, be consistent.

# SUMMARY

Data access is an extensive subject—especially in .NET, which has an abundance of material to cover. This chapter has provided an outline of the main classes in the ADO.NET namespaces and has demonstrated how to use the classes when manipulating data from a data source.

You first looked at the Connection object using both SqlConnection (SQL Server–specific) and OleDbConnection (for any OLE DB data sources). The programming model for these two classes is so similar that one can normally be substituted for the other and the code will continue to run.

This chapter also explained how to use connections properly so that they can be closed as early as possible, preserving valuable resources. All the connection classes implement the IDisposable interface, called when the object is placed within a using clause. If there is one thing you should take away from this chapter, it is the importance of closing database connections as early as possible.

In addition, this chapter discussed database commands using both examples that executed with no returned data and examples that called stored procedures with input and output parameters. It described various execute methods, including the ExecuteXmlReader method available only on the SQL Server provider. This vastly simplifies the selection and manipulation of XML-based data.

The generic classes within the System.Data namespace were described in detail, from the DataSet class through DataTable, DataColumn, DataRow, including relationships and constraints. The DataSet class is an excellent data container and various methods make it ideal for cross-tier data flow. The data within a DataSet is represented in XML for transport and methods are available that pass a minimal amount of data between tiers. The capability to have many tables of data within a single DataSet can greatly increase its usability.

Having the schema stored within a DataSet is useful, but .NET also includes the data adapter that, along with various Command objects, can be used to select data for a DataSet and subsequently update data in the data store. One of the beneficial aspects of a data adapter is that a distinct command can be defined for each of the four actions: SELECT, INSERT, UPDATE, and DELETE. The system can create a default set of commands based on database schema information and a SELECT statement. For the best performance, however, a set of commands tuned to your application and your database’s commands defined appropriately to pass only the necessary information to these stored procedures.

The XSD tool (XSD.EXE) was also described, using an example that showed how to work with classes based on an XML schema from within .NET. The classes produced using this tool are ready to be used within an application and their automatic generation can save many hours of laborious typing.

Finally, this chapter discussed some best practices and naming conventions for database development. Further information about accessing SQL Server databases is provided in Chapter 33 “ADO.NET Entity Framework.”