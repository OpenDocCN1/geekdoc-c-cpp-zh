

![](img/855329d412afe94041d9d66af91073f1_823_0.png)

### 图 22-32

![](img/855329d412afe94041d9d66af91073f1_823_1.png)

### 图 22-33

## 使用客户端服务调用和客户端模板

正如你所见，使用 UpdatePanel 为页面添加类似 Ajax 的行为非常简单，不需要对页面开发方式进行重大更改。你还能获得流量减少的好处，因为响应中仅发送包含在 UpdatePanel 内的页面区域的标记。

不过，也存在一些缺点。主要缺点是每个请求都会运行完整的页面生命周期。这意味着即使其中一些标记将被丢弃（因为位于 UpdatePanel 之外），服务器上仍会生成整个页面的标记。第二个缺点是请求和响应的大小。尽管我们已将其从完整页面回发中大幅减少，但我们还可以做得更好得多（稍后你将看到）。

让我们修改应用程序，采用更纯粹的 Ajax 实现，即从客户端 JavaScript 调用 Web 服务。示例应用程序中已在 Demo03-Ajax.aspx 中完成此操作。

我们需要做的第一件事是确保要调用的 Web 服务能够生成 JavaScript 代理。如果使用的是 ASMX Web 服务，只需将 [System.Web.ScriptServices.ScriptService] 特性添加到服务类型即可。如果查看示例代码，我们的服务类型 (NorthwindService.asmx.vb) 已经具有该特性，因此可以直接使用。如果使用的是 WCF 服务，则需要一个使用 webHttpBinding 并在其终结点行为中包含 enableWebScript 元素的终结点。

接下来，我们需要向 ScriptManager 添加一个服务引用和几个脚本引用。由于我们将从客户端调用服务，需要确保 JavaScript 代理已添加到页面中，服务引用将处理此事。脚本引用确保页面可以访问所需的客户端库。传统上，客户端库作为 System.Web.Extensions 程序集中的嵌入式资源部署。随着 .NET 4 Beta 2 的发布，微软决定将 Microsoft Ajax Library 独立发布，使该库的更新频率高于 .NET Framework。Microsoft Ajax Library 的最新版本可从 CodePlex (http://ajax.codeplex.com) 下载。

对于示例应用程序，已下载 ASP.NET Ajax Library 911 Beta，并将 JavaScript 文件添加到 Client 项目名为 Scripts 的文件夹中。

```
<asp:ScriptManager ID="ScriptManager1" runat="server">
    <Scripts>
        <asp:ScriptReference Path="~/Scripts/MicrosoftAjax.js" />
        <asp:ScriptReference Path="~/Scripts/MicrosoftAjaxTemplates.js" />
    </Scripts>
    <Services>
        <asp:ServiceReference Path="NorthwindService.asmx" />
    </Services>
</asp:ScriptManager>
```

代码片段来自 Client/Demo03-Ajax.aspx

如果知道应用程序能可靠地访问 Internet，可以选择使用 Microsoft Ajax 内容分发网络 (CDN)。这样，应用程序可以直接从 Microsoft 网站加载所需的 JavaScript 文件，而无需将其包含在每个项目中。另一个好处是 ScriptManager 控件知道 CDN，因此你只需设置一个属性，ScriptManager 就会自动确保在每个响应中包含所需的 JavaScript 文件。

```
<asp:ScriptManager EnableCdn="true" ID="ScriptManager1" runat="server">
    <Services>
        <asp:ServiceReference Path="NorthwindService.asmx" />
    </Services>
</asp:ScriptManager>
```

由于我们将从客户端调用服务以获取客户数据，因此也将在客户端呈现客户数据。我们将使用 HTML 表替换 UpdatePanel、GridView 及其关联的 ObjectDataSource。该表稍有不同之处在于，我们将使用客户端模板功能启用客户端数据绑定。这允许我们为表体定义一个模板，其中包含将绑定到模板的对象属性的占位符。对于简单绑定，属性名称用双花括号括起来（例如，{{CustomerID}}）；但是，使用类似于 WPF 的语法（例如，[Binding Path=CompanyName, Converter=dateConverter-xx]）支持更复杂的绑定场景。稍后你将创建一个 JavaScript 控件并将其附加到 body 元素。dataView 将类似于我们之前使用的服务器端 dataSource 控件。它将是接收数据并通过数据绑定机制填充目标元素的对象。

需要注意的最后一个重要点是 tbody 元素上的 class 属性。它需要将值设置为 "sys-template"，数据绑定才能正常工作：

```
<table id="customersTable" cellspacing="0" border="1">
<thead>
<tr>
<th>Customer ID</th>
<th>Company Name</th>
<th>Contact Name</th>
<th>Contact Title</th>
<th>Order Count</th>
</tr>
</thead>
<tbody id="customersBody" class="sys-template">
<tr>
<td>{{CustomerID}}</td>
<td>{{CompanyName}}</td>
<td>{{ContactName}}</td>
<td>{{ContactTitle}}</td>
<td align="right">{{OrderCount}}</td>
</tr>
</tbody>
</table>
```

代码片段来自 Client\Demo03-Ajax.aspx

最后，我们需要添加 JavaScript 代码来填充刚刚创建的表。让我们先看看页面加载时会发生什么。就像服务器端有 Page_Load 事件处理程序一样，我们可以在 JavaScript 中创建 pageLoad 函数，框架会在客户端元素初始化后为我们调用它。

页面加载时，我们希望创建用于填充表体的 DataView；然后填充表；最后，我们希望挂钩一个事件处理程序，以便当用户选择不同的国家时，表会刷新。创建 DataView 时，我们将传递一个字符串参数，该参数使用 CSS 选择器语法来标识要附加的元素。在此情况下，该元素是表体。要显示客户，我们将调用一个名为 showCustomers 的自定义函数，我们将稍后添加该函数。要向 DropDownList 添加事件处理程序，我们将使用 $addHandler 捷径方法，指示当发生 change 事件时，我们希望调用 showCustomers 函数：

```
var custView;
function pageLoad() {
    custView = sys.create.dataView("#customersBody");
    showCustomers();
    $addHandler($get("DropDownList1"), "change", showCustomers);
}
```

代码片段来自 Client\Demo03-Ajax.aspx

显示客户的代码非常简单。首先，我们从 DropDownList 获取用户选择的国家名称。然后，我们调用 Web 服务以获取所选国家的客户。这是异步完成的，因此 Web 服务调用采用两个参数：国家和服务操作完成时要调用的函数名称（通常称为回调函数）。服务操作返回时，回调函数将接收表示客户的数据（作为 JavaScript 数组）。要更新表，我们只需将数组提供给 DataView；它将处理数据绑定和呈现：

```
function showCustomers() {
    var country = $get("DropDownList1").value;
    Client.NorthwindService.GetCustomersByCountry(country, showCustomersComplete);
}

function showCustomersComplete(data) {
    custView.set_data(data);
}
```

代码片段来自 Client\Demo03-Ajax.aspx

我们的页面现在已完成并准备好进行测试。完整的代码和标记如下所示：

```
<%@ Page Language="vb" AutoEventWireup="false" CodeBehind="Demo03-Ajax.aspx.vb"
    Inherits="Client.Demo03_Ajax" %>

<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title>Ajax</title>
    <link href="Site.css" rel="stylesheet" type="text/css" />
    <script type="text/javascript">
        var custView;
        function pageLoad() {
            custView = Sys.create.dataView("#customersBody");
            showCustomers();
            $addHandler($get("DropDownList1"), "change", showCustomers);
        }

        function showCustomers() {
            var country = $get("DropDownList1").value;
            Client.NorthwindService.GetCustomersByCountry(
                country, showCustomersComplete);
        }

        function showCustomersComplete(data) {
            custView.set_data(data);
        }
    </script>
</head>
<body>
    <form id="form1" runat="server">
    <div>
    <asp:ScriptManager ID="ScriptManager1" runat="server">
    <Scripts>
        <asp:ScriptReference Path="~/Scripts/MicrosoftAjax.js" />
        <asp:ScriptReference Path="~/Scripts/MicrosoftAjaxTemplates.js" />
    </Scripts>
    <Services>
        <asp:ServiceReference Path="NorthwindService.asmx" />
    </Services>
    </asp:ScriptManager>
    <asp:ObjectDataSource ID="ObjectDataSource1" runat="server"
```

