```
public addressBookDB()
{
    // create the appsettingReader object
    AppSettingsReader objAppsettingreader = new AppSettingsReader() ;
    // Get the ConnectionString using the "ConnectionString" key
    strConnectionString
    =objAppsettingreader.GetValue("ConnectionString") ;
    // Get the DatabaseType using the "DatabaseType" key.
    intDatabaseType = objAppsettingreader.GetValue("DatabaseType") ;
}
```

# "GetConnectionObject" function

This function returns connection object with IDbConnection interface. This function will use connection string loaded in the "strConnectionString" property. It will do the following things :

+   - If there is no "databasetype" specified it will raise illegal provider error.
+   - Depending on databasetype it will create the connection object. For first phase we will be only providing service to access database. So the "OleDBConnection" class object will created and assigned to the interface IDbConnection.

> Note : "IDBConnection" interface is used as we need to keep every thing generalized so that we can support multiple database types like Access, SQL Server etc. Below is the pseudo-code for the same.

```
public IDbConnection GetConnectionObject()
{
    IDbConnection objConnection = null;
    if (intDatabaseType==0)
    {
        Throwexception that illegal database provider;
    }
    // If its access then use the OleDBConnection class to create
    // object.
    // Other database like oracle and sql server will be considered
    // for the second phase.
    if (intDatabaseType == 1)
    {
objConnection = new OleDbConnection();
}
    // set the connection string
    objConnection.ConnectionString = strConnectionString;
    return objConnection;
}
```

# GetCommand Function

This function will return a command object interface depending on the connection object passed. This function also returns "IDBCommand" so that we can operate with generalized command object for all database types (like Access, SQL Server etc).