```
```vb
' Load a DataTable from the reader
Dim table As DataTable = GetTableFromReader(reader, "*Authors*")
```
```

Code snippet from AdoNetFeaturesTest project

The preceding code begins by calling the helper methods GetAuthorsSqlReader and GetTableFromReader to get a DataTable of the authors from the pubs database: The next code block, shown here, is where you are actually serializing the DataTable out to a binary format:

```
```vb
' Save the table in a binary format
Dim filename As String = FileIO.SpecialDirectories.MyDocuments &
"\AdoNetFeaturesTest.bin"
Using fs As New FileStream(filename, FileMode.Create)
    table.RemotingFormat = SerializationFormat.Binary
    Dim format As New BinaryFormatter
    format.Serialize(fs, table)
End Using
' Tell the user what happened
MessageBox.Show("Successfully serialized the DataTable to {0}",
    filename)
```
```

Code snippet from AdoNetFeaturesTest project

This code takes advantage of the Using statement for Visual Basic to wrap up creating and disposing of a FileStream instance that will hold your serialized DataTable data. The next step is to set the DataTable's RemotingFormat property to the SerializationFormat.Binary enumeration value. Once that is done, you simply create a new BinaryFormatter instance, and then call its Serialize method to serialize your DataTable into the FileStream instance. You then finish by showing users a message box indicating that the data has been serialized.

# DataReader Interaction

Another nice feature of the DataSet and DataTable classes is the capability to both read from and write out to a stream of data in the form of a DataReader. You will first take a look at how you can load a DataTable from a data reader. To demonstrate this, I have added a Button (loadFromReaderButton) and its associated Click event handler to TestForm.vb of the AdoNetFeaturesTest project in the Examples solution:

```
```vb
Private Sub _loadFromReaderButton_Click(ByVal sender As System.Object, _
ByVal e As System.EventArgs) Handles _loadFromReaderButton.Click
    ' Get the authors reader.
    Dim reader As SqlDataReader = GetAuthorsSqlReader()
    ' Load a DataTable from the reader.
    Dim table As DataTable = GetTableFromReader(reader, "*Authors*")
    ' Bind the grid to the table.
    BindGrid(table)
End Sub
```
```

This method is a controller method, meaning that it only calls helper methods. It begins by first obtaining a SqlDataReader from the GetAuthorsSqlReader helper method. It then calls the GetTableFromReader helper method to transform the DataReader into a DataTable. The GetTableFromReader method is where you actually get to see the DataTable's new load functionality:

```
```vb
Private Function GetTableFromReader(ByVal reader As SqlDataReader, _
ByVal tableName As String) As DataTable
    ' Create a new DataTable using the name passed in.
    Dim table As New DataTable(tableName)
```
```