```
{
    // Clear the ComboBox.
    comboKeys.Items.Clear();

    // A connection, a command, and a reader
    SqlCeConnection connDB =
        new SqlCeConnection(strConn);
    SqlCeCommand cmmdDB =
        new SqlCeCommand(strGetProductIDs, connDB);
    SqlCeDataReader drdrDB;

    // Open the connection.
    connDB.Open();

    // Submit the SQL statement and receive
    // the SqlCeReader for the results set.
    drdrDB = cmmdDB.ExecuteReader();

    // Read each row. Add the contents of its
    // only column as an entry in the ComboBox.
    // Close the reader when done.
    while ( drdrDB.Read() )
    {
        comboKeys.Items.Add(drdrDB["ProductID"]);
    }

    drdrDB.Close();

    // Close the connection.
    connDB.Close();

    // Start responding to ComboBox's
    // SelectedIndexChanged events.
    this.boolloading = false;
}
```

```
private void LoadOneProduct( int intProductID)
{
    // A connection, a command, and a reader
    SqlCeConnection connDB = new SqlCeConnection(strConn);
    SqlCeCommand cmmdDB = new SqlCeCommand(strSQL, connDB);
    SqlCeDataReader drdrDB;

    // Open the connection.
    connDB.Open();

    // Set the Command object to retrieve
    // rows from one table via one index.
    // Then retrieve the reader.
    cmmdDB.CommandType = CommandType.TableDirect;
```