# The dialog box for saving the connection string in the.web.config file

![](bbox=[0.16, 0.11, 0.71, 0.47])

# The ConnectionStrings section of the.web.config file

```
<connectionStrings>
    <add name="HalloweenConnectionString"
         connectionString="Data Source=(LocalDB)\\v11.0;
             AttachDbFilename=|DataDirectory|\\Halloween.mdf;
             Integrated Security=True" providerName="System.Data.SqlClient" />
</connectionStrings>
```

# Aspx code that refers to a connection string in the.web.config file

```
<asp:SqlDataSource ID="SqlDataSource1" runat="server"
    ConnectionString="<%$ ConnectionStrings:HalloweenConnectionString %>"
    SelectCommand="SELECT [CategoryID], [LongName] FROM [Categories]"
    ORDER BY [LongName]">
</asp:SqlDataSource>
```

# Description

+   - ASP.NET applications can store connection strings in the.web.config file.
+   - If you save the connection string in the.web.config file, the ConnectionString attribute of the data source control will include a special code that retrieves the connection string from the.web.config file.
+   - If you don't save the connection string in the.web.config file, the ConnectionString attribute will specify the actual connection string.
+   - It's best to always save the connection string in the.web.config file. Then, if the location of the database changes, you can change the connection string in the.web.config file rather than in each data source that uses the connection.