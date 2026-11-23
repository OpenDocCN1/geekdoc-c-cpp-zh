Note how you use the `CommandBehavior.CloseConnection` enumeration value on the `SqlDataReader.ExecuteReader` method. This tells the `SqlCommand` object to automatically close the database connection when the `SqlDataReader.Close` method is called.

> If your command contains output parameters or return values, they will not be available until the DataReader is closed.

# # Executing Commands Asynchronously

In ADO.NET, additional support enables Command objects to execute their commands asynchronously, which can result in a huge perceived performance gain in many applications, especially in Windows Forms applications. This can come in very handy, especially if you ever have to execute a long-running SQL statement. This section examines how this functionality enables you to add asynchronous processing to enhance the responsiveness of an application.

The `SqlCommand` object provides three different asynchronous call options: `BeginExecuteReader`, `BeginExecuteNonQuery`, and `BeginExecuteXmlReader`. Each of these methods has a corresponding “end” method — that is, `EndExecuteReader`, `EndExecuteNonQuery`, and `EndExecuteXmlReader`. Now that you are familiar with the DataReader object, let’s look at an example using the `BeginExecuteReader` method to execute a long-running query.

In the AdoNetFeaturesTest project, I have added a button and an associated Click event handler to the form that will initiate the asynchronous call to get a DataReader instance:

```
```vb.net
Private Sub _testAsyncCallButton_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles _testAsyncCallButton.Click
    ' Build a connection for the async call to the database
    Dim connection As SqlConnection = GetPubConnection()
    connection.ConnectionString &= " Asynchronous Processing=true;"
    ' Build a command to call the stored procedure
    Dim cmd As New SqlCommand("usp_Long_Running_Procedure", connection)
    ' Set the command type to stored procedure
    cmd.CommandType = CommandType.StoredProcedure
    ' The reader requires an open connection
    connection.Open()
    ' Make the asynchronous call to the database
    command.BeginExecuteReader(AddressOf Me.AsyncCallback, _
        command, CommandBehavior.CloseConnection)
End Sub
```
```

Code snippet from AdoNetFeaturesTest project

The first thing you do is reuse your helper method `GetPubsConnection` to get a connection to the pubs database. Next, and this is very important, you append the statement “Asynchronous Processing=true” to your Connection object’s connection string. This must be set in order for ADO.NET to make asynchronous calls to SQL Server.

After getting the connection set, you then build a `SqlCommand` object and initialize it to be able to execute the `usp_Long_Running_Procedure` stored procedure. This procedure simulates a long-running query by using the SQL Server `WAITFOR DELAY` statement to create a 20-second delay before it executes the `usp_Authors_Get_All` stored procedure. As you can probably guess, the `usp_Authors_Get_All` stored procedure simply selects all of the authors from the authors table. The delay is added simply to demonstrate