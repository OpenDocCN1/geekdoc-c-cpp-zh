As for credentials to access the database, you can either use User ID and passwords or resort to integrated security.

> Note Whatever account you use to access session state in SQL Server, make sure that it is granted the db_datareader and db_datawriter permissions at least. Note also that to configure the SQL Server environment for storing session state, administrative privileges are required, as a new database and stored procedures need to be created.

Session state in SQL Server mode supports the specification of a custom command timeout value (in seconds) to accommodate slow-responding-server scenarios. You control it through the sqlCommandTimeout attribute, as mentioned in Table 17-8.

# Creating the SQL Server Data Store

You use the aspnet_regsql.exe tool to configure the database environment by creating any needed tables, stored procedures, triggers, and jobs. In general, the tool works through the command line but also offers a visual interface. It is located in the following system folder:

```
%Windows%\Microsoft.NET\Framework\v4.0.30319
```

To create the ASPState database, you must use the command line, as shown here:

```
aspnet_regsql.exe -S [SqlServer Instance] -E -ssadd -sstype p
```

The tables that get created are named ASPStateTempApplications and ASPStateTempSessions. Figure 17-5 shows a view of the session database in SQL Server.

![](bbox=[0.18, 0.6, 0.83, 0.84])

FIGURE 17-5 The ASPState database in SQL Server Enterprise Manager.

The ASPStateTempApplications table defines a record for each currently running ASP.NET application. The table columns are listed in Table 17-9.