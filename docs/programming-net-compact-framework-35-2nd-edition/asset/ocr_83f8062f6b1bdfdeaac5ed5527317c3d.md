code used to insert a row into the remote Categories table; in fact, it was one of the rows that caused our subsequent push to fail.

# LISTING 8.5: Executing the SubmitSQL Method

```
private void mitenSubmitSQL_Click(object sender, EventArgs e)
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
        rdaNW.InternetLogin = """;
        rdaNW.InternetPassword = """;
        rdaNW.SubmitSQL(
            "INSERT Categories (CategoryName, Description) " +
            "VALUES ('New Category II', 'From SubmitSQL')",
            strConnRemote);
    }
    catch( SqlCeException exSQL )
    {
        HandleSQLEception(exSQL);
    }
    finally
    {
        rdaNW.Dispose();
    }
}
```

As is the case with the Push and Pull methods, the SubmitSQL method requires that you set property values with the information appropriate to your Web site configuration and that you correctly code your SQL statements. Once you have done that, transferring the data is a matter of a single method call.

As we are about to see, this emphasis on providing connection information through property values and the need to understand database technology continues into Merge Replication. But when you understand how your application connects to the server and how to request data from the server, you will be able to transfer data with even less code than RDA requires.