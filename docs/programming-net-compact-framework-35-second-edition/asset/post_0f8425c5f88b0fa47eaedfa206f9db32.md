
```
"DELETE Categories WHERE CategoryID = 3";
cmdLocal.ExecuteNonQuery();

cmdLocal.CommandText =
   " INSERT Categories ( CategoryName ) " +
   " VALUES ( 'new Category I' ) ";
cmdLocal.ExecuteNonQuery();
}
catch ( SqlCeException exSQL )
{
   HandleSQLException(exSQL);
}
finally
{
   cmdLocal.Dispose();
   connLocal.Close();
}
}
```

Figure 8.6 shows the Categories data after modification. The row for CategoryID = 3 has been deleted, the row for CategoryID = 2 has been modified, and a new row with CategoryID = 10 has been added.

The inserted and modified rows are marked in the s_operation column; the deleted row is represented in the MySysRDA_Tombstone table.

![](img/2f1aa64dd495785f02701c4a6de4cd61_442_0.png)

Figure 8.6: The Categories Table after Updates

## 8.3.2.5 Pushing Data

To propagate the table's changes back to the desktop SQL Server, you use the Push method of the SqlCeRemoteDataAccess class. This is shown in Listing 8.4.

### LISTING 8.4: An RDA Push

```
private void mitemPush_Click(object sender, EventArgs e)
{
    // Create an RDA object.
    SqlCeRemoteDataAccess rdaNW =
        new SqlCeRemoteDataAccess();
    try
    {
        // Have RDA:
        // Create local tables named Categories and
        // ErrorCategories.
        // Connect to the remote server and submit
        // the changes.
        rdaNW.LocalConnectionString = strConnLocal;
        rdaNW.InternetUrl = strURL;
        rdaNW.InternetLogin = "";
        rdaNW.InternetPassword = "";
        rdaNW.Push("Categories", strConnRemote);
    }
    catch( SqlCeException exSQL )
    {
        HandleSQLException(exSQL);
    }
    finally
    {
        rdaNW.Dispose();
    }
}
```

After the Push method completes, you can detect the rows that failed to update at the server due to concurrency conflicts by accessing the local table that was specified as a Pull method parameter. In our case, this was the ErrorCategories table, shown in Figure 8.10, specified as the last parameter in the following code snippet extracted from Listing 8.1.

```
rdaNW.Pull("Categories",
    "SELECT CategoryID, CategoryName " + 
    " FROM Categories",
    strConnRemote,
    RdaTrackOption.TrackingOnWithIndexes,
    "ErrorCategories");
```

Figure 8.7 shows the contents of the Categories table that we pulled to the local database.

When we push the changes back to the SQL Server database, using the code in Listing 8.4, the following activities occur.

- 1. The modified row from our local database is modified on the server.
- 2. The deleted row in our local database fails to delete because of a foreign key violation; there are some Confections products in the remote database, so the category cannot be deleted.
- 3. The inserted row from our local database fails to insert because a CategoryID = 10 row already exists in the remote database. Perhaps some other user added this row; perhaps we added it with a SubmitSQL method call.

This can be verified by viewing the contents of the Categories table on the server after the push has completed, as shown in Figure 8.8.

When the Push method executed, it raised the exception shown in Figure 8.9. As a result of the exception, the rows shown in Figure 8.10 were added to the SQL Server CE ErrorCategories table.

| CategoryID | CategoryName | Description | Picture |
|---|---|---|---|
| 1 | Beverages | Soft drinks, coffees, teas, beers, ales | <Binary> |
| 2 | Condiments | Sweet and savory sauces... | <Binary> |
| 3 | Confections | Desserts, candies, sweet breads | <Binary> |
| 4 | Dairy Products | Cheeses | <Binary> |
| 5 | Grains/Cereals | Breads, crackers, pasta, cereal | <Binary> |
| 6 | Meat/Poultry | Prepared meats | <Binary> |
| 7 | Produce | Dried fruit and bean curd | <Binary> |
| 8 | Seafood | Seaweed and fish | <Binary> |
| 9 | Beer/Wine | Beer and Wine | <Binary> |

Figure 8.7: Remote Data before the Push

| CategoryID | CategoryName | Description | Picture |
|---|---|---|---|
| 1 | Beverages | Soft drinks, coffees, teas, beers, ales | <Binary> |
| 2 | Condiments | Sweet and savory sauces... | <Binary> |
| 3 | Confections | Desserts, candies, sweet breads | <Binary> |
| 4 | Dairy Products | Cheeses | <Binary> |
| 5 | Grains/Cereals | Breads, crackers, pasta, cereal | <Binary> |
| 6 | Meat/Poultry | Prepared meats | <Binary> |
| 7 | Produce | Dried fruit and bean curd | <Binary> |
| 8 | Seafood | Seaweed and fish | <Binary> |
| 9 | Beer/Wine | Beer and Wine | <Binary> |
| 10 | New Category II | From SubmitSQL | <Binary> |

Figure 8.8: Remote Data after the Push

![](img/2f1aa64dd495785f02701c4a6de4cd61_445_0.png)

### FIGURE 8.9: The Push Method Error Message

![](img/2f1aa64dd495785f02701c4a6de4cd61_445_1.png)

### FIGURE 8.10: The ErrorCategories Table after the Push

There is no automatic conflict resolution in RDA. You must examine the failed rows placed in the error table and decide what changes to make to the data on your device as a result of the failed server updates.

## 8.3.2.6 The SubmitSQL Method

The SubmitSQL method is pretty self-explanatory. It bypasses the SQL Server CE database completely and simply submits a SQL statement to the SQL Server for processing. This method is used for submitting updates to the server. (If you submit a SELECT statement, no exception will be thrown, but you will not accomplish anything.) For example, Listing 8.5 shows the code used to insert a row into the remote Categories table; in fact, it was one of the rows that caused our subsequent push fail.

### LISTING 8.5: Executing the SubmitSQL Method

```
private void itemSubmitSQL_Click(object sender, EventArgs e)
{
    // Create an RDA object.
    SqlCeRemoteDataAccess rdaNW = new SqlCeRemoteDataAccess();
    try
    {
        // Have RDA:
        // Create local tables named Categories and
        // ErrorCategories.
        // Connect to the remote server and submit
        // the changes.
        rdaNW.LocalConnectionString = strConnLocal;
        rdaNW.InternetUrl = strURL;
        rdaNW.InternetLogin = "";
        rdaNW.InternetPassword = "";
        rdaNW.SubmitSQL(
            "INSERT Categories (CategoryName, Description)" +
            "VALUES ('New Category II', 'From SubmitSQL')",
            strConnRemote);
    }
    catch( SqlCeException exSQL )
    {
        HandleSQLException(exSQL);
    }
    finally
    {
        rdaNW.Dispose();
    }
}
```

As is the case with the Push and Pull methods, the SubmitSQL method requires that you set property values with the information appropriate to your Web site configuration and that you correctly code your SQL statements. Once you have done that, transferring the data is a matter of a single method call.

As we are about to see, this emphasis on providing connection information through property values and the need to understand database technology continues into Merge Replication. But when you understand how your application connects to the server and how to request data from the server, you will be able to transfer data with even less code than RDA requires.

## 8.4 Using Merge Replication

If you have worked with replication, you know that prior planning and design are important. First-time replicators often think that having the same data in two places and needing to keep that data in sync is an easy task. But consider just two examples of the unexpected complexity involved in replication.

- SQL Server provides a capability called triggers; a change in TableX automatically causes a change to occur in TableY. But SQL Server CE does not support triggers. If TableX and TableY are replicated down to a SQL Server CE database, a change in TableX does not cause an automatic change to TableY. Thus, the same statement executed on the “same” table, TableX, produces different results in TableY, and the two copies of TableY are not in sync.

- If you replicate a table that has a foreign key, you need to replicate the primary key table as well as validate the rows inserted into the foreign key table. Perhaps you wish to replicate only some of the rows in the foreign key table—say, only the rows for delivery route West92. You want to replicate only those rows from the primary key table (the Products table) that are relevant to delivery route West92. But delivering route code probably is not a column in the Products table, so how do you specify which Products table rows should be replicated? (As we will see later in this chapter, you can accomplish this by publishing all the tables involved in enforced relationships or by adding a horizontal filter that extends outward to include related rows from other tables.)

At first, such considerations may make you wish for the perceived simplicity of RDA. But after you examine some key differences between Merge Replication and RDA, you will realize that Merge Replication is quite attractive. Merge Replication requires less code than RDA. Merge Replication provides the ability to have the server control much of the application logic, instead of having the logic distributed to the device. For example, Ranged Identity columns and dynamic horizontal partitions are two key areas where the logic resides on the server and not on the device. This can substantially reduce the amount of code on the device and allow application maintenance to be performed on the server rather than on the device.
