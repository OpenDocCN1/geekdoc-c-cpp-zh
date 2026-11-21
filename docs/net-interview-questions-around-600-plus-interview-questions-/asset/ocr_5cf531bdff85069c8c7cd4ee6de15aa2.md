+   - Dataset is a disconnected architecture while datareader is connected architecture.

+   - Dataset can persist contents while datareader can not persist contents, they are forward only.

# ## (I) What are major difference between classic ADO and ADO.NET?

Following are some major differences between both

+   - As in classic ADO we had client and server side cursors they are no more present in ADO.NET. Note it's a disconnected model so they are no more applicable.

+   - Locking is not supported due to disconnected model.

+   - All data persist in XML as compared to classic ADO where data persisted in Binary format also.

# ## (B) What is the use of connection object?

They are used to connect a data to a Command object.

+   - An OleDbConnection object is used with an OLE-DB provider

+   - A SqlConnection object uses Tabular Data Services (TDS) with MS SQL Server

# ## (B) What is the use of command objects?

They are used to connect connection object to Datareader or dataset. Following are the methods provided by command object :

+   - ExecuteNonQuery : Executes the command defined in the CommandText property against the connection defined in the Connection property for a query that does not return any row (an UPDATE, DELETE or INSERT). Returns an Integer indicating the number of rows affected by the query.

+   - ExecuteReader : Executes the command defined in the CommandText property against the connection defined in the Connection property: Returns a “reader” object that is connected to the resulting rowset within the database, allowing the rows to be retrieved.

+   - ExecuteScalar : Executes the command defined in the CommandText property against the connection defined in the Connection property: Returns only single value (effectively the first column of the first row of the resulting rowset) any other returned columns and rows are discarded. It is fast and efficient when only a “singleton” value is required

# ## (B) What is the use of dataadapter?

These are objects that connect one or more Command objects to a Dataset object. They provide logic that would get data from the data store and populates the tables in the DataSet, or pushes the changes in the DataSet back into the data store.

+   - An OleDbDataAdapter object is used with an OLE-DB provider

+   - A SqlDataAdapter object uses Tabular Data Services with MS SQL Server.

# ## (B) What are basic methods of Dataadapter?

There are three most commonly used methods of Dataadapter :