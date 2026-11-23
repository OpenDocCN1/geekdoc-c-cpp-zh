

既然我们已经有了创建类别列表的方法，让我们重复该过程来创建产品列表。由于产品数量较多，我们可以按类别显示它们，以限制页面上显示的数量。在 ProductsController 中，创建一个名为 Browse 的新操作方法。它应该使用仓库获取作为参数传入的类别的产品，然后将控制权传递给 Browse 视图：

```
' GET: /Products/Browse?category=beverages
Function Browse(ByVal category As String) As ActionResult
    Dim products = repository.GetProductsForCategory(category)
    Return View(products.ToList())
End Function
```

> 代码片段来自 \Controllers\ProductsController.vb

使用与创建 Index 操作相同的步骤，为此操作创建强类型视图。在此示例中，将“视图数据类”选项设置为 MvcDemo.Product，如图 23-10 所示。

![](img/855329d412afe94041d9d66af91073f1_838_0.png)

### 图 23-10

与之前一样，生成的视图页面中 Page 指令的 Inherits 属性必须手动修改（类型参数需要为 IEnumerable(Of MvcDemo.Product)）。此视图将显示产品及其对应单价的无序列表：

```
<% Page Title="" Language="VB" MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage(Of IEnumerable(Of MvcDemo.Product))" %>
<asp:Content ID="Content1" ContentPlaceHolderID="TitleContent" runat="server">
    Browse Products
</asp:Content>
<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
    <h2>Browse Products</h2>
    <ul>
        <% For Each prod In Model%>
            <% Dim s = String.Format("{0} ({1:P})",
                prod.ProductName, prod.UnitPrice)%>
            <li><%= s %></li>
        <% Next %>
    </ul>
</asp:Content>
```

> 代码片段来自 Views\Products\Browse.aspx

运行应用程序并导航到 /Products/Browse?category=beverages 应该呈现与图 23-11 所示类似的页面。

![](img/855329d412afe94041d9d66af91073f1_839_0.png)

### 图 23-11

为了完成本节，我们将把类别列表和产品列表关联起来。我们将修改 Index 视图（即类别列表），将无序列表中的项目更改为链接，这些链接将带我们进入显示所选类别产品的页面。我们不会直接创建锚标签，而是将使用 ActionLink HTML 辅助程序为我们构建链接；具体来说，我们将使用接受链接文本、目标操作和要传递给操作的参数的重载版本：

```
<ul>
    @For Each category In Model
    <li>
        @<span> Html.ActionLink(category.CategoryName,
        "Browse", New With {.Category = category.CategoryName}) </span>
    </li>
</ul>
```

> 代码片段来自 Views\Products\Index.aspx

现在您应该能够导航到类别列表，单击其中一个链接，并获取所选类别的产品列表。

## 路由

ASP.NET MVC 的目标之一是使开发人员能够为其用户创建“友好”URL。在我们的应用程序中，最好能通过导航到 /Products/Beverages 来获取饮料类别的产品列表，而不是像现在这样使用查询字符串。

可以通过 ASP.NET 包含的路由引擎来实现此更改。该引擎使我们能够将 URL 模板映射到控制器（以及潜在的操作和参数）。当请求到来时，引擎使用模式匹配算法查找与请求“形状”匹配的模板，然后将请求路由到相应的控制器。

打开 Global.asax 文件并查找名为 RegisterRoutes 的方法。在其中，您将看到迄今为止将我们所做的请求路由到控制器和操作的代码：

```
routes.MapRoute (
    "Default", _
    "{controller}/{action}/{id}",
    New With {.controller = "Home", .action = "Index", .id = ""} _
    )
```

第一个参数是用作路由表中键的路由名称。第二个参数是 URL 模板。此模板指示可能有三个段：第一个映射到控制器名称，第二个映射到操作名称，第三个映射到 id。最后一个参数是定义段默认值的匿名类型。

添加以下代码（在现有 MapRoute 调用之上），以添加一个映射，允许我们在浏览产品时将类别名称作为 URL 的一部分：

```
routes.MapRoute ("ProductsByCategory",
    "Products/Browse/{category}",
    New With {.controller = "Products", action = "Browse", Category = ""})
```

> 代码片段来自 Global.asax

现在您应该能够运行应用程序并导航到 /Products/Browse/Beverages 或 /Products/Browse/Condiments 以查看这些类别中的产品。

## 脚手架和 CRUD 操作

我们已使用 Visual Studio 中的工具来协助创建控制器和视图，但尚未充分探索这些工具。它们具有其他功能，可帮助为 CRUD（创建、读取、更新和删除）操作的略有修改版本创建操作方法和视图。

然而，在开始创建新的 MVC 元素之前，我们需要重新审视 NorthwindRepository 类。需要两个新方法：一个用于按 ID 检索单个产品，另一个用于允许我们保存对 LINQ to SQL 实体所做的任何更改：

```
Public Function GetProduct(ByVal id As Integer) As Product
    Dim query = From prod In _context.Products
                Where prod.ProductID = id
                Select prod
    Return query.SingleOrDefault()
End Function

Public Sub Save()
    _context.SubmitChanges()
End Sub
```

> 代码片段来自 Models\NorthwindRepository.vb

完成这些更改后，我们现在可以正确地探索 Visual Studio 中的脚手架工具。它们的工作方式与 Web Forms 中的数据服务器控件非常相似。通过指示要呈现的数据类型和所需的视图类型（列表、编辑、创建等），Visual Studio 可以使用反射来确定正在呈现的对象的属性，并生成相应的标记和代码。

要查看此功能的实际效果，请创建一个名为 AdminController 的新控制器，但这次选中“为创建、更新和详细信息场景添加操作方法”选项，如图 23-12 所示。生成的代码包含 Index、Details、Create 和 Edit 操作方法的基本实现。

我们将从修改 Index 操作方法开始。当请求它时，我们将返回一个显示所有产品数据网格的视图。修改操作方法，既从 NorthwindRepository 获取所有产品，又将生成的列表传递给 Index 视图：

```
Private _repository As New NorthwindRepository()

' GET: /Admin/
Function Index() As ActionResult
    Dim products = _repository.GetProducts()
    Return View(products.ToList())
End Function
```

为 Index 操作添加强类型视图，从“视图内容”下拉列表中选择 List，如图 23-13 所示。

![](img/855329d412afe94041d9d66af91073f1_841_0.png)

### 图 23-13

选择 List 将导致 Visual Studio 生成一个表格来显示产品数据，以及创建、编辑或显示产品数据的链接。由于生成的表格对于页面来说太宽，我们将删除一些列。修改后的视图应类似于以下内容：

```
<h2>Product Index</h2>

<p>@Html.ActionLink("Create New", "Create")</p>
<table>
<tr>
    <th></th>
    <th>ProductName</th>
    <th>Category</th>
    <th>UnitPrice</th>
    <th>UnitsInStock</th>
    <th>Discontinued</th>
</tr>
<% For Each item In Model%>
<tr>
    <td>
    <%=Html.ActionLink("Edit", "Edit", New With {.id = item.ProductID})%> |
    <%=Html.ActionLink("Details", "Details", New With {.id = item.ProductID})%>
    </td>
</tr>
```

