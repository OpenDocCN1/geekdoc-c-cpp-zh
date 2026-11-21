

## 产品列表应用程序

现在你已经了解了创建和使用 SQL 数据源及绑定控件的基本技巧，可以来看看一个使用这些技术的产品列表应用程序了。

### 用户界面

图 13-16 显示了一个简单的单页应用程序，演示了如何使用两个 SQL 数据源。页面顶部的下拉列表绑定到一个 SQL 数据源，该数据源获取公司提供的产品类别。然后，当用户从此列表中选择一个类别时，所选类别的产品将从第二个 SQL 数据源中检索，该数据源绑定到位于下拉列表下方的 DataList 控件。因此，产品将在 DataList 控件中显示。

由于此应用程序完全依赖于在 Web 窗体设计器中建立的数据绑定，因此此应用程序的代码隐藏文件不包含 C# 代码。虽然这是一个简单的应用程序，但即使是插入、更新和删除数据库数据的复杂应用程序，也通常可以用很少或不需要代码来编写。

这并不是说大多数 ASP.NET 数据库应用程序都不需要代码。例如，在接下来的三章中，你将看到需要数据库处理代码的应用程序。特别是，这些应用程序需要代码来检测数据库错误和并发冲突，并显示适当的错误消息。此外，如你在第 17 章中将学到的，你可以使用对象数据源来构建需要大量数据库处理代码的 3 层应用程序。

### 在 Web 浏览器中显示的产品列表应用程序

![](img/5cb033197cf93d63092d2de16fc45438_494_0.png)

### 描述

- 产品列表应用程序使用两个 SqlDataSource 控件从 SQL Server 数据库获取类别和产品数据，并在两个绑定控件中显示。
- 窗体顶部附近的下拉列表显示产品类别。该控件绑定到第一个数据源控件。
- DataList 控件绑定到第二个数据源控件，显示下拉列表中所选类别的产品数据。
- 此应用程序不需要在代码隐藏文件中编写 C# 代码。

### aspx 文件

图 13-17 显示了产品列表应用程序的 aspx 代码。为了让你更容易跟踪此代码，我已对数据源控件及其绑定的控件进行了着色。由于此应用程序完全依赖于在此 aspx 文件中声明的数据绑定，因此它不需要任何 C# 代码。

第一个控件是绑定到第一个 SqlDataSource 控件 SqlDataSource1 的下拉列表。在此处，下拉列表的 AutoPostBack 属性设置为 True，因此当用户选择一个类别时，页面会自动回发到服务器。

第二个控件是第一个 SqlDataSource 控件，它使用以下 SELECT 语句获取所需数据：

```
SELECT [CategoryID], [LongName] FROM [Categories]
ORDER BY [LongName]
```

因此，此数据源获取 Categories 表中每一行的 CategoryID 和 LongName 列，并根据 LongName 列对结果进行排序。然后，这些列由绑定到此数据源的下拉列表使用。

第三个控件是绑定到第二个 SqlDataSource 控件 SqlDataSource2 的 DataList 控件。由于此应用程序使用 Bootstrap，它可以使用 Bootstrap CSS 类来格式化 DataList 控件。（请记住，DataList 控件呈现为表格。）在此情况下，CssClass 属性使用 table 类为表格提供默认样式，使用 table-bordered 类在表格和单元格周围添加边框，使用 table-striped 类为表格行添加交替颜色，并使用 table-condensed 类使表格更加紧凑。

此控件的 Header 模板包含四个 span 元素，这些元素包含表格的标题。每个 span 元素包含一个 class 属性，该属性使用 Bootstrap 列类指定列的宽度。然后，Item 模板定义显示数据源检索的行中数据的标签。如你所见，这些标签的 Text 属性绑定到数据源中的一个列。还要注意，Item 模板中的标签使用与 Header 模板中的 span 元素相同的 Bootstrap 列类。因此，两个模板中的列是对齐的。此外，每个模板中的最后两列使用 Bootstrap text-right 类，因此数值数据和相应的标题右对齐。

DataList 控件的最后一个元素定义了标题的样式。与你在图 13-13 中看到的 HeaderStyle 元素类似，此元素使用深绿色背景上的白色字体来格式化标题。但是，在此情况下，样式存储在样式表中的一个类中。

### Default.aspx 文件

```
<body>
<div class="container">
<header class="jumbotron"><%-- image set in site.css --%></header>
<main>
<form id="form1" runat="server" class="form-horizontal">
<div class="form-group">
<label id="lblCategory" for="ddlCategory"
class="col-xs-4 col-sm-offset-1 col-sm-3 control-label">
Choose a category:</label>
<div class="col-xs-8 col-sm-5">
<asp:DropDownList ID="ddlCategory" runat="server"
AutoPostBack="true" DataSourceID="SqlDataSource1"
DataTextField="LongName" DataValueField="CategoryID"
CssClass="form-control">
</asp:DropDownList>
<asp:SqlDataSource ID="SqlDataSource1" runat="server"
ConnectionString='<%$ ConnectionStrings:HalloweenConnection %>'
SelectCommand="SELECT [CategoryID], [LongName]
FROM [Categories] ORDER BY [LongName]">
</asp:SqlDataSource>
</div>
</div>
<div class="form-group">
<div class="col-xs-12 col-sm-offset-1 col-sm-9">
<asp:DataList ID="dlProducts" runat="server"
DataKeyField="ProductID" DataSourceID="SqlDataSource2"
CssClass="table table-bordered table-striped
table-condensed">
<HeaderTemplate>
<span class="col-xs-3">ID</span>
<span class="col-xs-3">Product</span>
<span class="col-xs-3 text-right">Unit Price</span>
<span class="col-xs-3 text-right">On Hand</span>
</HeaderTemplate>
<ItemTemplate>
<asp:Label ID="lblID" runat="server"
Text='<%# Eval("ProductID") %>'
CssClass="col-xs-3" />
<asp:Label ID="lblName" runat="server"
Text='<%# Eval("Name") %>' CssClass="col-xs-3" />
<asp:Label ID="lblUnitPrice" runat="server"
Text='<%# Eval("UnitPrice", "{0:C}") %>'
CssClass="col-xs-3 text-right" />
<asp:Label ID="lblOnHand" runat="server"
Text='<%# Eval("OnHand") %>'
CssClass="col-xs-3 text-right" />
</ItemTemplate>
<HeaderStyle CssClass="bg-halloween" />
</asp:DataList>
```

在此清单的第 2 页中，你可以看到第四个控件，即 DataList 控件使用的 SqlDataSource。它使用以下 SELECT 语句：

```
SELECT [ProductID], [Name], [UnitPrice], [OnHand]
FROM [Products]
WHERE ([CategoryID] = @CategoryID)
ORDER BY [ProductID]
```

在此处，WHERE 子句指定只检索 CategoryID 列等于 CategoryID 参数值的那些行。

为了使此功能正常工作，ControlParameter 元素指定 CategoryID 参数的值是从 ddlCategory 控件的 SelectedValue 属性获取的。

### Default.aspx 文件

### 第 2 页

```
<asp:SqlDataSource ID="SqlDataSource2" runat="server"
ConnectionString="<%$ ConnectionStrings:HalloweenConnection %>"
SelectCommand="SELECT [ProductID], [Name], [UnitPrice],
[OnHand] FROM [Products]
WHERE ([CategoryID] = @CategoryID)
ORDER BY [ProductID]" >
<SelectParameters>
<asp:ControlParameter ControlID="ddlCategory"
Name="CategoryID" PropertyName="SelectedValue"
Type="String" />
</SelectParameters>
</asp:SqlDataSource>
</div>
</div>
</form>
</main>
</div>
</body>
```

## 如何使用 SQL 数据源的高级功能

SqlDataSource 控件提供了几个你可能希望在应用程序中使用的高级功能。以下主题将介绍这些功能。

## 如何创建可以更新数据库的数据源

与 ADO.NET 数据适配器类似，SQL 数据源可以包含 INSERT、UPDATE 和 DELETE 语句，这些语句允许你根据用户对绑定数据控件所做的更改自动更新基础数据库。要自动生成这些语句，你可以选中图 13-18 所示对话框中的第一个复选框，该对话框在你单击图 13-5 所示对话框中的 Advanced 按钮时显示。你也可以选中乐观并发复选框，这将增强生成的语句，以便它们检查自数据源检索原始数据以来，更新或删除的行是否已更改。

请注意，要使此功能正常工作，你正在更新的表的主键列必须包含在 SELECT 语句中。这是因为此列用于标识正在更新或删除的行。因此，如果高级 SQL 生成选项对话框中的 Generate 选项未启用，可能是因为你尚未选择主键列。

此图中的代码显示了在请求 INSERT、UPDATE 和 DELETE 语句且不使用乐观并发时生成的 aspx 元素。在此处，InsertCommand、UpdateCommand 和 DeleteCommand 属性提供语句，而 InsertParameters、UpdateParameters 和 DeleteParameters 子元素定义这些语句使用的参数。由于未使用乐观并发，无论自最初检索以来数据是否已更改，这些语句都将更新数据库，这可能导致数据损坏。

但是，如果你选中 Use Optimistic Concurrency 复选框，则更新和删除命令将包含 WHERE 子句，用于比较每个列的值与最初检索的值。由于这些值作为参数传递，生成的 aspx 代码将包含定义这些参数的其他元素。SqlDataSource 控件还将包含两个其他属性。第一个指示应使用乐观并发，第二个指示应用于保存原始列值的参数名称的格式。然后，如果自最初检索以来任何列的值已更改，将拒绝更新或删除操作，你的应用程序需要提供处理该情况的代码。你将在第 14 章中了解其工作原理。

