memory structures to hold the data in an intermediate form. Instead, it streams the data just as it would if the procedure were written in T-SQL.

The next most commonly used method for returning data is the version of the Send method that takes a SqlDataReader. With this method, your code can return a block of data pointed at by a SqlDataReader. This method, as well as the version of Send that takes a SqlDataRecord, are commonly used when some processing of the data is needed before returning. They do require that some memory structures be created, so they do not return data as fast as the ExecuteAndSend method.

The version of Send taking a SqlDataRecord object can be a handy method for constructing and returning a single row of data (or when using SendResultsRow).

The SqlDataRecord class is new with the Microsoft.SqlServer.Server namespace, and represents a single row of data. Why a new data type? Why not just leverage DataSet? The creators needed an object that was capable of being converted into the tabular data stream format used by SQL Server, and the DataSet would need to have this functionality added to it.

There are two ways to return a SqlDataRecord. If only a single row of data needs to be returned, then you use the Send(SqlDataRecord) method. If multiple records will be returned, then you use the SendResultsStart, SendResultsRow, and SendResultsEnd methods (see below). In each case, you are responsible for creating and populating the values for each column in the SqlDataRecord.

Columns within a SqlDataRecord are defined using the SqlMetaData class. Each column requires the definition of an instance of a separate SqlMetaData object, with the constructor of SqlDataRecord taking a parameter array of these objects. Each SqlMetaData object defines the type, size, and maximum length (if appropriate) of the data for the column. The following code creates a SqlDataRecord with four columns:

```
```vb
Dim rec As SqlDataRecord
rec = New SqlDataRecord(
    New SqlMetaData("col1", SqlDbType.Int),
    New SqlMetaData("col2", SqlDbType.VarChar, 25),
    New SqlMetaData("col3", SqlDbType.Float),
    New SqlMetaData("col4", SqlDbType.Text, 512))
```
```

You can retrieve data from each of the columns in two ways. You can use the GetValue method, which returns the value stored in the nth column of the SqlDataRecord as an object, or you can return the data as a particular data type using one of the many GetXXX methods, where XXX is the type required. For example, to return the value stored in the second column of the preceding example as a string, you would use GetString(1). Similarly, there are SetValue and SetXXX methods for setting the value of each column.

Once you have created your SqlDataRecord and populated its values, you return it to the client by passing it to the Send method of the SqlPipe, as shown in the following code:

```
```vb
rec.SetInt32(0, 42)
rec.SetString(1, "Some string")
rec.SetFloat(2, 3.14)
rec.SetString(3, "Some longer string")
SqlContext.Pipe.Send(rec)
```
```

The version of the Send method that takes a string is slightly different from the other two variants. Rather than return data, the intent of the Send(String) version is to return information back to the calling application; it's the equivalent of the T-SQL print statement. You can receive this data by adding a handler to the InfoMessage event of the SqlConnection.

The final three methods of the SqlPipe used for returning multiple rows of data are used together. SendResultsStart marks the beginning of a set of rows, SendResultsRow is used to send each row, and SendResultsEnd marks the end of the set of rows.

In addition to marking the start of the block of data, SendResultsStart is used to define the structure of the returned data. This is done by using a SqlDataRecord instance. Once you have called SendResultsStart, the only valid methods of SqlPipe that you can use are SendResultsRow and SendResultsEnd. Calling any other method will cause an exception. The records you send back with each