# A SqlDataSource that's bound to a drop-down list

![](bbox=[0.15, 0.1, 0.78, 0.41])

# The aspx code for the SqlDataSource control

```
```xml
<asp:SqlDataSource ID="SqlDataSource1" runat="server"
    ConnectionString="<%$ ConnectionStrings:HalloweenConnectionString %>"
    SelectCommand="SELECT [CategoryID], [LongName] FROM [Categories]
    ORDER BY [LongName]" >
</asp:SqlDataSource>
```
```

# Basic SqlDataSource control properties

| Property | Description |
| :--- | :--- |
| ID | The ID for the SqlDataSource control. |
| Runat | Must specify “server.” |
| ConnectionString | The connection string. In most cases, you should use a <%$ expression to specify the name of a connection string saved in the Web.config file (see figure 13-4). |
| ProviderName | The name of the .NET data provider used to access the database. The default is System.Data.SqlClient. |
| SelectCommand | The SQL SELECT statement executed by the data source to retrieve data. |

# Description

+   * A SqlDataSource control (or SQL data source) provides the information an application needs to connect to a database and retrieve the data needed by the application. It can also be used to insert, update, and delete data.
+   * A SQL data source can be bound to another control, such as a drop-down list or a DataList control. Then, the data that’s retrieved by the data source is displayed in that control.