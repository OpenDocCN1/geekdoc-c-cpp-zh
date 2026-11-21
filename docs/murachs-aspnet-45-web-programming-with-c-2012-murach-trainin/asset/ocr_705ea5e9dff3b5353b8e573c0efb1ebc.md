# A web.config file that uses custom role and membership providers

```
<configuration>
<connectionStrings>
<add name="LocalDbProviderConnectionString"
connectionString="Data Source=(LocalDB)\v11.0;AttachDbFilename=
|DataDirectory|\ASPNETDB.mdf;Integrated Security=True"
providerName="System.Data.SqlClient" />
</connectionStrings>
<system.web>
...
<roleManager defaultProvider="AspNetSqlLocalDbProvider">
<providers>
<clear />
<add name="AspNetSqlLocalDbProvider"
connectionStringName="LocalDbProviderConnectionString"
type="System.Web.Security.SqlRoleProvider" />
</providers>
</roleManager>
<membership defaultProvider="AspNetSqlLocalDbProvider">
<providers>
<clear />
<add name="AspNetSqlLocalDbProvider"
connectionStringName="LocalDbProviderConnectionString"
type="System.Web.Security.SqlMembershipProvider" />
</providers>
</membership>
</system.web>
</configuration>
```

# Description

+   - If you're using SQL Server Express, you can use the Web Site Administration Tool out of the box with no configuration needed. This tool uses the ASPNETDB.mdf database file in the App_Data folder.
+   - If you're using SQL Server Express LocalDB, you need to modify the web.config file as shown above before you can use the Web Site Administration Tool. First, you must provide the connection string for the default data provider. Second, you must provide settings for the default role and membership providers, which use the connection string for the default data provider.
+   - Whether you're using SQL Server Express or the LocalDB version of SQL Server Express, you don't need to create the ASPNETDB.mdf database file. It will be created automatically when you start using the Web Site Administration Tool.
+   - If you want to create custom role and membership providers, you can do that. For more information, please refer to the MSDN documentation.

# Note

+   - The connection string in the connectionStrings element above is shown on two lines due to space considerations. In your web.config file, it should be on one line.