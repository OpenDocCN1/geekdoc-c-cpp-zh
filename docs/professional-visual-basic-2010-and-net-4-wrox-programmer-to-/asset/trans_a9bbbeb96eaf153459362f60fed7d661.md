

```
' GET: /Simple/
Function Index() As ActionResult
    Return View()
End Function
End Class
```

Index 操作方法简单到不能再简单了。当针对此操作发出请求时，它只是将控制权传递给一个视图，而不包含任何应用程序逻辑或数据访问。由于操作方法未指定要显示哪个视图，根据约定，ASP.NET MVC 应查找与模式 /Views/{Controller}/{Action}.aspx 匹配的文件。对于 Index 操作，该文件应为 /Views/Simple/Index.aspx，但目前该文件不存在。

方法上方的注释不是必需的，但通常会在 Visual Studio 生成的代码中看到。它指示此操作将通过对 /Simple/ 的 HTTP GET 请求来访问。这说明了另一个约定。MVC 使用的默认路由规则期望采用 controller/action/ 的形式。如果未指定任何内容，则 ASP.NET MVC 将默认调用 Index 操作方法，因此对 /Simple 或 /Simple/Index 的请求将路由到 Index 操作。您将在本章后面了解路由规则以及如何添加或修改路由规则。

由于 Index 操作的视图不存在，让我们来创建它。虽然可以手动轻松完成此操作，但没有必要；Visual Studio 将为我们创建它。在代码编辑器中，右键单击 Index 方法代码中的任意位置，并在上下文菜单中选择“添加视图”选项。在“添加视图”对话框中，保持默认值不变（参见图 23-5），然后单击“添加”按钮。您应该会看到一个类似于以下内容的新内容页：

```
<%@ Page Title="" Language="VB" MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage" %>
<asp:Content ID="Content1" ContentPlaceHolderID="TitleContent" runat="server">
    Index
</asp:Content>
<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
    <h2>Index</h2>
</asp:Content>
```

关于该页面需注意两点：默认情况下，它已在正确的文件夹中创建（即 \Views\Simple），并且它继承自 System.Web.Mvc.ViewPage 而非 System.Web.UI.Page。此时，您应该能够运行应用程序。加载到浏览器后，导航到 /Simple，您将看到类似于图 23-6 所示的页面。

![](img/855329d412afe94041d9d66af91073f1_833_0.png)

![](img/855329d412afe94041d9d66af91073f1_834_0.png)

图 23-6

现在我们将查看一个示例，其中数据从操作方法传递到视图。回到 SimpleController 类，添加一个名为 SayHello 的新操作方法，该方法接受一个名为 name 的字符串参数。发出请求时，ASP.NET 将查询字符串上的参数与方法的参数进行匹配。操作方法可以通过将参数值添加到内置的 ViewData 集合来将其传递给视图。

```
' GET: /Simple/SayHello?name=Rob
Function SayHello(ByVal Name As String) As ActionResult
    ViewData("Name") = name
    Return View()
End Function
```

来自 \Controllers\SimpleController.vb 的代码片段

通过右键单击 SayHello 函数代码中的任意位置，在上下文菜单中选择“添加视图”，然后单击“添加”按钮来创建视图。在创建的内容页中，修改 <h2> 元素的值以输出存储在 ViewData 中的 name 参数的值：

```
<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
    <h2>Hello <%-: ViewData("Name")%></h2>
</asp:Content>
```

请注意新 <%-: %> 语法的用法。这与 <%= %> 相同，不同之处在于它会自动对输出进行 HTML 编码。此新语法在 Web Forms 和 MVC 中均可用。

如果运行应用程序并导航到 /Simple/SayHello?name=Rob，您应该会看到类似于图 23-7 所示的页面。

![](img/855329d412afe94041d9d66af91073f1_835_0.png)

图 23-7

## 添加模型

在 MVC 中，模型通常指业务或领域对象。这些是表示应用程序中数据的类，以及相应的业务规则和验证。对于我们的示例应用程序，我们将使用 LINQ to SQL 在 Northwind 数据库的数据之上创建一个简单的领域模型。

如果没有可用的 Northwind 数据库，请获取图书示例代码中包含的数据库，并将其添加到项目的 App_Data 文件夹中。在 Models 文件夹中，创建一个名为 Northwind.dbml 的新 LINQ to SQL 模型，并向其中添加 Categories 和 Products 表，如图 23-8 所示。保存模型将创建 NorthwindDataContext 以及类别和产品的领域对象。

![](img/855329d412afe94041d9d66af91073f1_835_1.png)

图 23-8

我们可以在此停止，并让控制器直接访问数据模型，但这样做会降低可测试性，并导致整个应用程序中查询重复。为避免这些问题，我们将创建一个封装对数据模型访问的类。

在 Models 文件夹中，创建一个名为 NorthwindRepository 的新类。在其中创建三个方法：一个返回所有类别，一个返回所有产品，一个返回特定类别中的产品。在所有三个方法中，按产品或类别的名称对结果进行排序。

```vb
Public Class NorthwindRepository
    Private _context As New NorthwindDataContext()

    Public Function GetCategories() As IQueryable(Of Category)
        Dim query = From cat In _context.Categories
                    Order By cat.CategoryName
                    Select cat
        Return query
    End Function

    Public Function GetProducts() As IQueryable(Of Product)
        Dim query = From prod In _context.Products
                    Order By prod.ProductName
                    Select prod
        Return query
    End Function

    Public Function GetProductsForCategory(ByVal categoryName As String) _
        As IQueryable(Of Product)
        Dim query = From prod In _context.Products
                    Where prod.Category.CategoryName = categoryName
                    Order By prod.ProductName
                    Select prod
        Return query
    End Function
End Class
```

来自 \Models\NorthwindRepository.vb 的代码片段

## 视图

既然有了模型，我们就可以创建一些更像传统业务应用程序中所创建的控制器、操作和视图。首先，我们将查看显示数据库中数据的视图；本章后面我们将添加允许修改数据的视图。

创建一个名为 ProductsController 的新控制器。应修改 Index 操作以获取类别列表并返回一个将显示它们的视图：

```vb
Public Class ProductsController
    Inherits System.Web.Mvc.Controller

    Private _repository As New NorthwindRepository()

    ' GET: /Products/

    Function Index() As ActionResult
        Dim categories = _repository.GetCategories().ToList()
        Return View(categories)
    End Function
End Class
```

来自 \Controllers\ProductsController.vb 的代码片段

请注意，我们不是使用 ViewData 集合（这将是弱类型的）将类别列表传递给视图，而是将其作为第一个参数传递给 View 方法。这使我们能够创建一个强类型视图，即知道自己正在呈现类别对象的视图。像以前一样打开“添加视图”对话框，但这次选中“创建强类型视图”复选框，并从“视图数据类”下拉列表中选择 MvcDemo.Category。目前，我们将保持“视图内容”下拉列表中的默认值 Empty。您将在本章后面看到使用此下拉列表中其他值的效果。

在生成的视图页中，您将在无序列表中显示类别名称：

```
<%@ Page Title="" Language="VB" MasterPageFile="~/Views/Shared/Site.Master"
    Inherits="System.Web.Mvc.ViewPage(Of IEnumerable(Of MvcDemo.Category))" %>

<asp:Content ID="Content1" ContentPlaceHolderID="TitleContent" runat="server">
    Product Categories
</asp:Content>

<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
    <h2>Product Categories</h2>

    <ul>
    <% For Each category In Model %>
        <li><%: category.CategoryName %></li>
    <% Next %>
    </ul>
</asp:Content>
```

首先要注意的是 Page 指令的 Inherits 属性的值。ViewPage 是泛型类型，因此将类型参数设置为页面中使用的数据类型的名称，使该数据能够以强类型方式访问。当此页面由 Visual Studio 生成时，类型参数被设置为 MvcDemo.Category（我们在“添加视图”对话框中提供的类型名称）。由于我们使用的是类别列表而不是单个类别，因此需要手动将其更改为 IEnumerable(Of MvcDemo.Category)。

另一处可能引人注目的是用于生成无序列表的代码。如果您做过经典 ASP 编程，这种将 HTML 标记与 VB 代码混合的风格会唤起回忆（可能是可怕的回忆）。是的，在构建 ASP.NET MVC 视图时，这种编程风格确实会回归，但其对可读性和可维护性的潜在负面影响大大降低，因为视图页将包含最少的逻辑且没有数据访问代码。

如果运行应用程序并导航到 /Products，您应该会看到类似于图 23-9 所示的页面。

![](img/855329d412afe94041d9d66af91073f1_837_0.png)

图 23-9

