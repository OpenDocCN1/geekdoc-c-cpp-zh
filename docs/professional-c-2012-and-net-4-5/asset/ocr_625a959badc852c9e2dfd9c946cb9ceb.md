```
<profile>
    <providers>
        <add name="AspNetSqlProfileProvider"
             connectionStringName="LocalSqlServer" applicationName="/"
             type="System.Web.Profile.SqlProfileProvider, System.Web,
             Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a" />
    </providers>
</profile>
```

# Creating the Database

The database can be created on the fly. The first time the Profile API is used (or the Membership API that is discussed later), a new database is created. This is because the machine.config file contains the LocalSqlServer connection string that references an aspnetdb.mdf database file in the DataDirectory (App_Data). The connection named LocalSqlServer is by default used by the profile provider:

```
<connectionStrings>
    <add name="LocalSqlServer"
         connectionString="data source=.\\SQLEXPRESS;
         Integrated Security=SSPI;AttachDBFilename=|DataDirectory|\\aspnetdb.mdf;
         User Instance=true" providerName="System.Data.SqlClient" />
</connectionStrings>
```

With Visual Studio 2012, the connection string could be changed to use LocalDb instead, as shown in the Web.config file:

```
<connectionStrings>
    <clear/>
    <add name="LocalSqlServer" connectionString="data source=(localdb)\\v11.0;
     Integrated Security=SSPI;AttachDBFilename=DataDirectory|aspnetdb.mdf";
     providerName="System.Data.SqlClient" />
</connectionStrings>
```

Instead of automatically creating a database on the first request, with the sample application a database is created in advance. You can create an ASP.NET SQL Server database that includes all the tables needed for the different ASP.NET services using the aspnet_regsql tool (located in the directory of the .NET Runtime). Starting aspnet_regsql without options starts the ASP.NET SQL Server Setup Wizard, shown in Figure 39-15.

When configuring the database, you can define the database name or use the default (aspnetdb) (see Figure 39-16).

Running the wizard creates a database with all tables needed for profiles, membership, roles, personalization, and so on. If you need only a subset of the ASP.NET features and want a database with

![](bbox=[0.15, 0.668, 0.5, 0.89])

![](bbox=[0.55, 0.668, 0.9, 0.89])

FIGURE 39-15

FIGURE 39-16