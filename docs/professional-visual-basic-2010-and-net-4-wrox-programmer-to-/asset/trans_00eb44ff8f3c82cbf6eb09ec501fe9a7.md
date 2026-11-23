

然后，您可以使用 Windows 资源管理器或 FTP 自行复制文件。可以通过从主菜单中选择“生成 ➤ 发布网站”来访问“发布网站”实用工具。

对于使用 Web 应用程序项目的用户，Visual Studio 2010 在部署方面增加了一些有趣的新功能：Web.config 转换、集成的 Web 部署工具和 Web 一键部署。由于篇幅限制，我们无法在此处介绍此主题。有关更多信息，您可以查看 Channel 9 上的 10-4 Show 节目“使 Web 部署更轻松”（http://channel9.msdn.com/shows/10-4/10-4-Episode-10-Making-Web-Deployment-Easier/）。

## 数据驱动的应用程序

ASP.NET 提供了多个服务器控件，可让您轻松在页面中处理数据。随着应用程序数据存储在越来越多类型的数据存储区中，要想以简单且逻辑清晰的方式将这些信息获取并汇总到 Web 页面上，有时可能会令人头疼。ASP.NET 数据源控件旨在通过连接特定类型的数据存储区并代表您执行插入、更新和删除等操作来使用该数据存储区。下表详细介绍了 .NET 4 中包含的数据源控件：

| 数据源控件 | 说明 |
|---|---|
| SqlDataSource | 使您能够使用任何基于 SQL 的数据库，例如 Microsoft SQL Server 或 Oracle |
| AccessDataSource | 使您能够使用 Microsoft Access 文件 (.mdb) |
| ObjectDataSource | 使您能够使用自定义业务对象 |
| LinqDataSource | 使您能够使用 LINQ 查询所有内容——从内存集合到数据库 |
| EntityDataSource | 使您能够使用实体数据模型 |
| XmlDataSource | 使您能够使用来自 XML 源（例如文件或 RSS 源）的信息 |
| SiteMapDataSource | 使您能够使用站点地图文件 (.sitemap) 中表示的层次结构数据 |

与数据源控件配合使用，ASP.NET 提供了多个服务器控件，您可以使用这些控件在页面中显示和交互数据。这些控件具有复杂的双向数据绑定功能，可让您通过设置少数几个属性来附加到数据源控件。除了 TextBox、ListBox 和 CheckBox 等标准控件外，还有 GridView、FormView 和 ListView 等更复杂的控件。

## 使用 SqlDataSource 控件进行数据绑定

本节中的说明假设您有一个名为 SqlExpress 的 SQL Server 2005 或 2008 Express 实例。如果您拥有 SQL Server 的完整版本或使用名称不同的实例，则需要相应修改显示的连接字符串。如果您根本没有 SQL Server，获取 Express 版本的最简单方法是使用 Microsoft 的 Web 平台安装程序 (www.microsoft.com/web/downloads/platform.aspx)。

若要探索数据控件的使用，请转到 Visual Studio。通过选择“文件 ➤ 新建项目”并完成如图 21-14 所示的“新建项目”对话框，创建名为 DataControls 的新 Web 应用程序项目。创建项目后，添加名为 Step01-Sql.aspx 的新页面。

![](img/855329d412afe94041d9d66af91073f1_779_0.png)

### 图 21-14

> 本章和下一章中所有数据访问示例都需要 Northwind 数据库。要获取此数据库，您有两种选择。如果您使用的是 SQL Express，可以使用随书示例代码中包含的本地版本。只需将示例代码中的 Northwind.mdb 复制到 Web 项目的 App_Data 文件夹中。另一种选择是，如果您使用的是 SQL Express 或 SQL Server 的完整版本，则可以将 Northwind 数据库添加到 SQL Server 实例中。有关为 SQL Server 2000“附加”和发布数据库的详细信息... Details.asp?familyid=0661212e-0356-46e0-8da2-eebc53a60344&displaylang=en。尽管下载页面指示这些数据库适用于 SQL Server 2000，但它们也适用于该产品的较新版本。安装后，您将在 C:\SQL Server 2000 Sample Databases 目录中找到 Northwind.mdf 文件。

假设您现在已有示例数据库可用，可以返回到 Visual Studio 项目。从工具箱的“数据”选项卡向先前创建的页面添加 SqlDataSource 控件。此控件为非可视控件，因此在设计图面上显示为灰色框。使用 SqlDataSource 控件上的智能标记来访问“配置数据源向导”。在向导中操作时，必须选择数据连接，然后指示是否要将此连接存储在 web.config 文件中（强烈建议这样做）。图 21-15 显示了本地 Northwind 数据库的配置过程。

![](img/855329d412afe94041d9d66af91073f1_780_0.png)

### 图 21-15

在此配置过程中，您还要选择要使用的表，并测试向导生成的查询。对于本示例，请选择 Customers 表，并通过选中 * 复选框来选择每一行，如图 21-16 所示。

![](img/855329d412afe94041d9d66af91073f1_780_1.png)

### 图 21-16

配置过程完成后，您会发现 web.config 文件已更改为包含连接字符串：

```xml
<configuration>
    <connectionStrings>
        <add name="NorthwindConnectionString"
            connectionString="Data Source=.\SQLEXPRESS;
            AttachDbFilename=|DataDirectory|\NORTHWND.MDF;
            Integrated Security=True;User Instance=True"
            providerName="System.Data.SqlClient" />
    </connectionStrings>
    <system.web>
    </system.web>
</configuration>
```

Web.config 中的代码片段

配置 SqlDataSource 控件后，向页面添加 GridView 控件并将其连接到 SqlDataSource。可以通过 GridView 控件的智能标记来完成此操作，如图 21-17 所示。您还可以在同一表单中为控件启用分页和排序。最后，返回智能标记并单击“自动格式”链接，为 GridView 控件提供比默认值更具吸引力的外观。选择最适合您心情的外观和感觉。

![](img/855329d412afe94041d9d66af91073f1_781_0.png)

### 图 21-17

向导生成的代码（也是您自己编写代码的方式）如下所示：

```html
<%@ Page Language="vb" AutoEventWireup="false" CodeBehind="Step01-Sql.aspx.vb"
    Inherits="DataControls.Step01_Sql" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>SqlDataSource Example</title>
</head>
<body>
    <form id="form1" runat="server">
    <div>
        <asp:GridView ID="GridView1" runat="server"
            AllowPaging="True" AllowSorting="True"
            AutoGenerateColumns="False" DataSourceID="SqlDataSource1"
            DataKeyNames="CustomerID" CellPadding="4"
            ForeColor="#333333" GridLines="None">
            <AlternatingRowStyle BackColor="White" />
            <Columns>
<asp:BoundField DataField="CustomerID" HeaderText="CustomerID"
ReadOnly="True" SortExpression="CustomerID" />
<asp:BoundField DataField="CompanyName" HeaderText="CompanyName"
SortExpression="CompanyName" />
<asp:BoundField DataField="ContactName" HeaderText="ContactName"
SortExpression="ContactName" />
<asp:BoundField DataField="ContactTitle" HeaderText="ContactTitle"
SortExpression="ContactTitle" />
<asp:BoundField DataField="Address" HeaderText="Address"
SortExpression="Address" />
<asp:BoundField DataField="City" HeaderText="City"
SortExpression="City" />
<asp:BoundField DataField="Region" HeaderText="Region"
SortExpression="Region" />
<asp:BoundField DataField="PostalCode" HeaderText="PostalCode"
SortExpression="PostalCode" />
<asp:BoundField DataField="Country" HeaderText="Country"
SortExpression="Country" />
<asp:BoundField DataField="Phone" HeaderText="Phone"
SortExpression="Phone" />
<asp:BoundField DataField="Fax" HeaderText="Fax"
SortExpression="Fax" />
</Columns>
<EditRowStyle BackColor="#2461BF" />
<FooterStyle BackColor="#507CD1" Font-Bold="True"
ForeColor="White" />
<HeaderStyle BackColor="#507CD1" Font-Bold="True"
ForeColor="White" />
<PagerStyle BackColor="#2461BF"
ForeColor="White" HorizontalAlign="Center" />
<RowStyle BackColor="#EFF3FB" />
<SelectedRowStyle BackColor="#D1DDF1"
Font-Bold="True" ForeColor="#333333" />
<SortedAscendingCellStyle BackColor="#F5F7FB" />
<SortedAscendingHeaderStyle BackColor="#6D95E1" />
<SortedDescendingCellStyle BackColor="#E9EBEF" />
<SortedDescendingHeaderStyle BackColor="#4870BE" />
</asp:GridView>
<asp:SqlDataSource ID="SqlDataSource1" runat="server"
ConnectionString="<%$ ConnectionStrings:NorthwindConnectionString %>"
SelectCommand="SELECT * FROM [Customers]"></asp:SqlDataSource>
</div>
</form>
</body>
</html>
```

Step01-Sql.aspx 中的代码片段

查看 SqlDataSource 的标记时，请注意 SelectCommand 属性包含在配置数据源时构建的查询。还要注意，ConnectionString 属性指向放置在 web.config 文件中的设置。您可以将连接字符串直接放在页面中，但如果以后需要进行更改，这可能会使维护变得更加困难。

现在来看 GridView 控件，您可以看到添加分页和排序功能是多么容易。只需将 AllowPaging 和 AllowSorting 属性添加到控件并将其值设置为 True（默认值为 False）：

```html
<asp:GridView ID="GridView1" runat="server"
AllowPaging="True" AllowSorting="True"
AutoGenerateColumns="False" DataKeyNames="CustomerID"
DataSourceID="SqlDataSource1" CellPadding="4">
```

