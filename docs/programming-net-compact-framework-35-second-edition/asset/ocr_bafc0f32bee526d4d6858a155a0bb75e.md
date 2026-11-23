```
// Close the connection.
connDB.Close();
}
```

If the application allowed more than one field to be updated, we would set a "needs updating" flag within the Validated event handler of each field and react to the ComboBox control's SelectedIndexChanged event and the form's Close event by doing the update at that point, if needed.

If this application is the only application accessing a database, it does not need to open and close the connection each time a query is submitted to the database. In that situation, we could move the Open and Close calls into the form's Load and Closed events, respectively.

You have now seen how to use the SqlCeConnection, SqlCeCommand, and SqlCeDataReader classes to retrieve data from a SQL Server CE database, present that data to the user in controls on the form, accept changes from the user, and submit those changes back to the database. And that, in turn, completes our coverage of SQL Server CE in the two-tiered application.

# ## 6.3.8 The SqlCeDataAdapter Class

It is time to address the three-tiered approach, the approach that has you move data between your SQL Server CE database and a data set. You cannot do that without using and understanding the SqlCeDataAdapter class, the primary means for moving data between a database and a data set.

# ### 6.3.8.1 Using a SqlCeDataAdapter Object to Retrieve Data

Just as the SqlCeCommand class has a property that holds the SqlCeConnection object to be used, the SqlCeDataAdapter class has a SelectCommand property that holds the SqlCeCommand object to be used to retrieve the data. The SqlCeDataAdapter class also holds three other command properties, all optional, for inserting database records (InsertCommand), updating database records (UpdateCommand), and deleting database records (DeleteCommand).

It also has the Fill method, which is used to connect to the database, execute the SELECT command, create the data table if necessary, and place the selected rows into the data table. Thus, the following code creates a data table named Categories in a previously created data set named dsetDB, connects to the ourProduceCo database, submits the SELECT statement, and places the returned rows into the Categories table: