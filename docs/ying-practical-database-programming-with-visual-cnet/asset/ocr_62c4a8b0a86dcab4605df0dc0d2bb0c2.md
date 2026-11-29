```
' clean up the objects used
accConnection.Close()
accConnection.Dispose()
```

Figure 3.4 Example coding for the cleanup of resources.

Unlike the Open() method, which is a key to your data access and operation to your data source, the Close() method does not throw any exceptions when you try to close a connection that has already been closed. So you do not need to use a try ... catch block to catch any error for this method.

# 3.4.2 Dispose() Method of Connection Class

The Dispose() method of the Connection class is an overloaded method and it is used to release the resources used by the Connection object. You need to call this method after the Close() method is executed to perform a cleanup job to release all resources used by the Connection object during your data access and operations to your data source. Although it is unnecessary for you to have to call this Dispose() method to do the cleanup job since one of system tools, Garbage Collection, can periodically check and clean all resources used by unused objects in your computer, it is highly recommended for you to make this kind of coding to make your program more professional and efficient. A piece of example code is shown in Figure 3.4.

Now that we finished the discussion for the first component defined in a Data Provider, the Connection object, let's take a look at the next object, the Command object. Since a close relationship exists between the Command and the Parameter object, we discuss these two objects in one section.

# 3.4.3 Command and Parameter Classes

Command objects are used to execute commands against your database such as a data query, an action query, and even a stored procedure. In fact, all data accesses and data operations between your data source and your applications are achieved by executing the Command object with a set of parameters.

Command class can be divided into different categories, and these categories are based on the different Data Providers. For the popular Data Providers, such as OLE DB, ODBC, SQL Server, and Oracle, each one has its own Command class. Each Command class is identified by a different prefix such as OleDbCommand, OdbcCommand, SqlCommand, and OracleCommand. Although these different Command objects belong to the different Data Providers, they have similar properties and methods, and they are equivalent in functionalities.

Depending on the architecture of the ADO.NET, the Command object can have two different roles when you are using it to perform a data query or a data action. Refer to Figures 3.1 and 3.2. In Figure 3.1, if a TableAdapter is utilized to perform a data query and all data tables are embedded into the DataSet as a data-caching unit, the Command object is embedded into the different query methods of the TableAdapter, such as SelectCommand, InsertCommand, UpdateCommand, and DeleteCommand, and is ex-