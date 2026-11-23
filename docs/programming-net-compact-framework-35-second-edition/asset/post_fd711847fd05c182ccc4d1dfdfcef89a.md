
```
cmdDB.ExecuteNonQuery();
// Close the connection.
connDB.Close();
}
}
}
```

The LoadProductIDs routine submits a SELECT statement and uses a DataReader object to process all the rows retrieved by that SELECT statement. Note that the properties of the SqlCeCommand object must be initialized before a DataReader object can be created. Because the reader is not positioned to the first row when created, the Read method must be called at the start of the iterative loop, not at the end of the loop. In general, this makes for cleaner code and is a definite improvement over past ADO classes.

The LoadOneProduct routine uses the Seek method followed by the Read method to retrieve a single row from the database. Note also that a call to the Read method must follow the call to the Seek method. Without this call to the Read method, no row would be in the reader. Although there would be no row in the reader if the Read method call were missing, no exception would be raised. From ADO.NET's point of view, nothing has gone wrong: you simply have an empty reader.

As you can see from the output shown earlier in Figure 6.12, all the columns came from the Products table, a built-in limitation of the Seek method. Listing 6.7 shows an alternative version of the LoadOneProduct method. It uses a WHERE clause rather than a Seek method index to specify the desired product. As the output in Figure 6.13 shows, this alternative version of the LoadOneProduct method can gather fields from more than one table, resulting in the more informative CategoryName field associated with each product, rather than the less informative CategoryID field. However, as mentioned earlier, this version of the method executes more slowly.

## LISTING 6.7: An Alternative Version of the LoadOneProduct Method

```
private void LoadOneProduct( int intProductID)
{
    // Append the desired ProductID to the SELECT statement.
    string strSQL = strGetOneProduct + intProductID;
    // A connection, a command, and a reader
    SqlCeConnection connDB = new SqlCeConnection(strConn);
    SqlCeCommand cmdDB = new SqlCeCommand(strSQL, connDB);
    SqlCeDataReader drdrDB;

    // Open the connection.
    connDB.Open();

    // Submit the SQL statement and receive
    // the SqlCeReader for the one-row
    // results set.
    drdrDB = cmdDB.ExecuteReader();

    // Read the first (only) row.
    // Display it. Close the reader.
    if ( drdrDB.Read() )
    {
        LoadControlsFromRow(drdrDB);
    }
    drdrDB.Close();

    // Close the connection.
    connDB.Close();
}
```

![](img/2f1aa64dd495785f02701c4a6de4cd61_312_0.png)

FIGURE 6.13: The Output from a join Using the Alternative LoadOneProduct Method

We mentioned earlier that the DataReader object returned from the ExecuteReader method is not yet positioned to the first row. But it is already open, and it is your responsibility to close it. Unlike the desktop DataReader objects, which live in the multiuser environment, the SqlCeDataReader object was written for the mobile-device world. This means you can have multiple readers open on the same connection at one time. This is a somewhat necessary capability, given that you are allowed only one open SqlCeConnection object per database at a time.

The current rows of a DataReader object and a DataRow object are not the same thing. A DataRow is an object unto itself, while the current row of a DataReader is not. As we saw, we access the contents of the current row of a DataReader object by using methods and properties of the DataReader itself.

## 6.3.7 Updating a SQL Server CE Database

Now that we have presented data to the user, we'll continue by allowing the user to modify that data and submit those modifications to the database. We already presented an example of this when we first populated our database. So, the code you are about to see is very similar to code you have already seen.

The application that allows the user to change the product name does so by reacting to the textProductName.Validated event as shown here:

```
private void textProductName_Validated(object sender,
    EventArgs e)
{
    // Update this product row in the database.
    UpdateSelectedRow(int.Parse(textProductID.Text), textProductName.Text);
}
```

The called routine updates the product row as shown in Listing 6.8.

## Listing 6.8: The UpdateSelectedRow Method

```
private void UpdateSelectedRow(int intProductID,
    string strProductName)
{
    // A connection and a command
    SqlCeConnection connDB = new SqlCeConnection(strConn);
    SqlCeCommand cmdDB = new SqlCeCommand();
    // Open the connection.
    connDB.Open();

    // Update the product name for the selected product.
    cmdDB.Connection = connDB;
    cmdDB.CommandText =
        " UPDATE Products " +
        " SET ProductName = '" + strProductName + "'" +
        " WHERE ProductID = '" + intProductID;
    cmdDB.ExecuteNonQuery();

    // Close the connection.
    connDB.Close();
}
```

If the application allowed more than one field to be updated, we would set a "needs updating" flag within the Validated event handler of each field and react to the ComboBox control's SelectedIndexChanged event and the form's Close event by doing the update at that point, if needed.

If this application is the only application accessing a database, it does not need to open and close the connection each time a query is submitted to the database. In that situation, we could move the Open and Close calls into the form's Load and Closed events, respectively.

You have now seen how to use the SqlCeConnection, SqlCeCommand, and SqlCeDataReader classes to retrieve data from a SQL Server CE database, present that data to the user in controls on the form, accept changes from the user, and submit those changes back to the database. And that, in turn, completes our coverage of SQL Server CE in the two-tiered application.

## 6.3.8 The SqlCeDataAdapter Class

It is time to address the three-tiered approach, the approach that has you move data between your SQL Server CE database and a data set. You cannot do that without using and understanding the SqlCeDataAdapter class, the primary means for moving data between a database and a data set.

### 6.3.8.1 Using a SqlCeDataAdapter Object to Retrieve Data

Just as the SqlCeCommand class has a property that holds the SqlCeConnection object to be used, the SqlCeDataAdapter class has a SelectCommand property that holds the SqlCeCommand object to be used to retrieve the data. The SqlCeDataAdapter class also holds three other command properties, all optional, for inserting database records (InsertCommand), updating database records (UpdateCommand), and deleting database records (DeleteCommand).

It also has the Fill method, which is used to connect to the database, execute the SELECT command, create the data table if necessary, and place the selected rows into the data table. Thus, the following code creates a data table named Categories in a previously created data set named dsetDB, connects to the ourProduceCo database, submits the SELECT statement, and places the returned rows into the Categories table:

```
SqlCeDataAdapter daptDB =
new SqlCeDataAdapter(
"SELECT * FROM Categories",
"Data Source=My Documents\OurProduceCo.sdf");
daptDB.Fill(dsetDB, "Categories");
```

When you look at the code, it seems that only one object, the SqlCeDataAdapter object, is being created, for there is only one new function call. Actually, four objects are created; one is then disposed, and the remaining three are kept. The overloaded constructor shown here created a connection object and a command object from the parameters we provided, as well as creating the data adapter object. A reference to that command object is now stored in the adapter's SelectCommand property, and a reference to the connection object is now stored in the command object's Connection property. A fourth object, a data reader object, was created, was used to retrieve the rows, and was then closed and disposed.

The second parameter of the Fill method is the name to be given to the new data table in the data set. This name is completely unrelated to any table name in the underlying database. It may be the same name as a database table name, but no inherent relationship is assumed based on the choice of name.

The Fill method leaves the connection object in the state in which the method found the object. If the connection is open at the time the method is called, the connection is left open. If the connection is closed at the time the method is called, the Fill method opens the connection, retrieves the rows, places them into a data table, and closes the connection.

The Fill method creates a new data table if a data table of the same name does not already exist. If the data table does exist, primary key values are used to determine whether each incoming row should create a new row or update an existing row.

At this point it's reasonable to ask, "Why is a separate object needed to move the data between the database and the data set? Why can't the data table just 'pull' the rows in, similar to the way an ADO Recordset object pulls data into itself by using its Open method?"

A data table cannot load itself because it is provider-independent. That is, the DataSet and DataTable classes have no knowledge of SQL Server, Pocket Access, or SQL Server CE. They do not know how to perform such tasks as translating the underlying data types into .NET data types or obtaining schema definitions from the underlying data source. We need a
