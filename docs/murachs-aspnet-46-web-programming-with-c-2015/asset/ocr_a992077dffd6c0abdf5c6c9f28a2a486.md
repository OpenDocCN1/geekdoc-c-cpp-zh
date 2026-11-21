# The dialog box for saving the connection string in the Web.config file

![](bbox=[0.15, 0.1, 0.75, 0.49])

# The ConnectionStrings section of the Web.config file

```
```xml
<connectionStrings>
    <add name="HalloweenConnection"
        connectionString="Data Source=(LocalDB)\\MSSQLLocalDB;
        AttachDbFilename=|DataDirectory|\\Halloween.mdf;
        Integrated Security=True" providerName="System.Data.SqlClient" />
</connectionStrings>
```
```

# Aspx code that refers to a connection string in the Web.config file

```
```asp
<asp:SqlDataSource ID="SqlDataSource1" runat="server"
    ConnectionString="<%$ ConnectionStrings:HalloweenConnection %>"
    SelectCommand="SELECT [CategoryID], [LongName] FROM [Categories]
    ORDER BY [LongName]" >
</asp:SqlDataSource>
```
```

# Description

+   * ASP.NET applications can store connection strings in the Web.config file.
+   * If you save the connection string in the Web.config file, the ConnectionString property of the data source control will include a special code that retrieves the connection string from the Web.config file.
+   * If you don't save the connection string in the Web.config file, the ConnectionString property will specify the actual connection string.
+   * It's best to always save the connection string in the Web.config file. Then, if the location of the database changes, you can change the connection string in the Web.config file rather than in each data source that uses the connection.