# 8.3.2.5 Pushing Data

To propagate the table's changes back to the desktop SQL Server, you use the Push method of the SqlCeRemoteDataAccess class. This is shown in Listing 8.4.

# LISTING 8.4: An RDA Push

```
private void mItemPush_Click(object sender, EventArgs e)
{
    // Create an RDA object.
    SqlCeRemoteDataAccess rdaNw =
        new SqlCeRemoteDataAccess();
    try
    {
        // Have RDA:
        // Create local tables named Categories and
        // ErrorCategories.
        // Connect to the remote server and submit
        // the changes.
        rdaNw.LocalConnectionString = strConnLocal;
        rdaNw.InternetUrl = strURL;
        rdaNw.InternetLogin = "";
        rdaNw.InternetPassword = "";
        rdaNw.Push("Categories", strConnRemote);
    }
    catch (SqlCeException exSQL)
    {
        HandleSqlException(exSQL);
    }
    finally
    {
        rdaNw.Dispose();
    }
}
```

After the Push method completes, you can detect the rows that failed to update at the server due to concurrency conflicts by accessing the local table that was specified as a Pull method parameter. In our case, this was the ErrorCategories table, shown in Figure 8.10, specified as the last parameter in the following code snippet extracted from Listing 8.1.

```
rdaNw.Pull("Categories",
    "SELECT CategoryID, CategoryName " +
    "FROM Categories",
    strConnRemote,
    RdaTrackOption.TrackingOnWithIndexes,
    "ErrorCategories");
```