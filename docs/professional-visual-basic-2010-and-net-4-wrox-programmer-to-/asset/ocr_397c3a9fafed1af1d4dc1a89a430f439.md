After creating an instance of the Command object, a DataReader is created by calling the ExecuteReader method of the Command object. Here is an example of creating a DataReader and iterating through it to print out its values to the screen.

```
Private Sub TraverseDataReader()
    ' Build the SQL and connection strings.
    Dim sql As String = "SELECT FirstName,"
    sql &= "LastName FROM Sales.Orders"
    Dim connString As String = "DataSource=pubs;"
    sql &= "(local);Integrated Security=SSPI;database=pubs;trusted_connection=true;"
    ' Initialize the SqlCommand with the SQL query and connection strings.
    Dim command As SqlCommand = New SqlCommand(sql, _
        New SqlConnection(connectionString))
    ' Open the connection.
    command.Connection.Open()
    ' Execute the query, return a SqlDataReader object.
    Dim reader As SqlDataReader = command.ExecuteReader()
    ' DataReaderBehavior.CloseFlags flag the
    ' reader to automatically close the DB connection
    ' when it is closed.
    Dim reader As SqlDataReader = _
    command.ExecuteReader(CommandBehavior.CloseConnection)
    ' Loop through the records and print the values.
    Do While reader.Read()
        Console.WriteLine(reader.GetString(1) & " " & reader.GetString(2))
    Loop
    ' Close the DataReader (and its connection).
    reader.Close()
End Sub
```

Code snippet from AdoNetFeaturesTest project

This code snippet uses the SqlCommand object to execute the query via the ExecuteReader method. This method returns a populated SqlDataReader object, which you loop through and then print out the author names. The main difference between this code and looping through the rows of a DataTable is that you have to stay connected between while you loop through the data in the DataReader object; this is because DataReader reads in only a small stream of data at a time to conserve memory space.

> At this point, an obvious design question is whether to use the DataReader or the DataSet. The answer depends upon performance and how you will use the data. If you want high performance and you only need to access the data you are retrieving once, then the DataReader is the way to go. If you need access to the same data multiple times, or if you need to model a complex relationship in memory, or if you need to use the data when not connected to the database, then the DataSet is the way to go. As always, test each option thoroughly before deciding which one is the best.

The Read method of the DataReader object is used to obtain a row from the results of the query. Each column of the returned row may be accessed by passing the name or ordinal reference of the column to the DataReader, or, for best performance, the DataReader provides a series of methods that enable you to access column values in their native data types (GetDateTime, GetDouble, GetGuid, GetInt32, and so on). Using the typed accessor methods when the underlying data type is known reduces the amount of type conversion required (converting from type Object) when retrieving the column value.

The DataReader requires a nonbuffered stream of data that enables procedural logic to efficiently process results from a data source sequentially. The DataReader is a good choice when retrieving large amounts of data; only one row of data is loaded in memory at a time. You should always call the Close method when you are through using the DataReader object, as well as close the DataReader object's database connection; otherwise, the connection will be left open until the garbage collector gets around to collecting the object. Alternately, use the Using statement to automatically close the database connection at the end of the Using clause.