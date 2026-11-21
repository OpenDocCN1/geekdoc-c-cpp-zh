

## GridView 和 ObjectDataSource 控件的 aspx 代码

```
<asp:GridView ID="grdProducts" runat="server"
    AutoGenerateColumns="False" DataKeyNames="ProductID"
    DataSourceID="ObjectDataSource1" AllowPaging="True" PageSize="8"
    AllowSorting="True" OnSorting="grdProducts_Sorting">
    <Columns>
        <asp:BoundField DataField="ProductID" HeaderText="ID"
            ReadOnly="True" SortExpression="ProductID">
            <HeaderStyle HorizontalAlign="Left" />
            <ItemStyle Width="75px" />
        </asp:BoundField>
        <asp:BoundField DataField="Name" HeaderText="Name"
            SortExpression="Name">
            <HeaderStyle HorizontalAlign="Left" />
            <ItemStyle Width="200px" />
        </asp:BoundField>
        <asp:BoundField DataField="CategoryID" HeaderText="Category"
            SortExpression="CategoryID" />
        <asp:BoundField DataField="UnitPrice" HeaderText="Price"
            DataFormatString="{0:c}"
            ItemStyle HorizontalAlign="Right" />
        <asp:BoundField DataField="OnHand" HeaderText="On Hand"
            ItemStyle HorizontalAlign="Right" />
    </Columns>
</asp:GridView>
<asp:ObjectDataSource ID="ObjectDataSource1" runat="server"
    SelectMethod="GetProducts" TypeName="ProductDB">
    EnablePaging="True" StartRowIndexParameterName="startIndex"
    SelectCountMethod="SelectCount" MaximumRowsParameterName="maxRows"
    SortParameterName="sortOrder" />
</asp:ObjectDataSource>
```

## Default.aspx.cs 文件

```
public partial class Default_aspx : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        if (!IsPostBack)
            ViewState["InitialSort"] = true;
    }

    protected void grdProducts_Sorting(object sender, GridViewSortEventArgs e)
    {
        if (ViewState["InitialSort"] == null)
        {
            ViewState.Remove("InitialSort");
            if (e.SortExpression == ProductDB.DefaultSortColumn)
                e.SortDirection = SortDirection.Descending;
        }
    }
}
```

## 如何创建支持分页和排序的数据访问类

图 17-19 显示了上一图中对象数据源所使用的数据访问类的代码。该类包含三个方法，GetProduct 是一个选择方法，按请求的顺序返回请求页面的产品。此处未显示的名为 LoadProductList 的方法使用标准 ADO.NET 代码从数据库获取所有产品，并将其存储在类级别声明的名为 productList 的 List<Product> 对象中。该方法使用缓存，因此产品只需从数据库检索一次。之后，它们从缓存中检索。（因为选择方法不返回数据集，因此无法使用对象数据源的缓存属性来完成此操作。）最后，名为 SelectCount 的方法返回产品列表中的产品计数。

在继续之前，你应该注意在类级别编码的公共常量。这是上一图中你所见的代码隐藏文件所使用的常量。它表明，默认情况下，产品按 Name 列的升序排列。

选择方法的主体首先调用 LoadProductList 方法。然后，它使用 switch 语句来确定产品的排序方式。为此，包含排序表达式的参数 sortOrder 用作 switch 表达式。然后，case 标签实现六种可能的排序序列：三个排序列各自的升序和降序。

每个 case 标签使用 LINQ 扩展方法对产品进行排序并返回请求页面的产品。例如，当首次显示网页且用户单击 GridView 控件中的 ID 标题时，将执行第二个 case 标签中的语句。该语句使用 OrderBy 方法按 ProductID 列对产品进行排序。然后，它使用 Skip 方法跳转到 startIndex 参数指定的产品，并使用 Take 方法检索最多 maxRows 参数指定数量的产品。最后，它使用 ToList 方法将生成的 IEnumerable 对象转换为 List<Product> 对象，并将列表返回给对象数据源。

请注意，第一次调用选择方法时，不会向 sortOrder 参数传递任何值。因此，将执行 default 标签中的语句，该语句按名称对产品进行升序排列。

现在，请查看第四个和第五个 case 标签的语句，当用户单击 GridView 控件中的 Category 标题时将执行这些语句。第一次单击此标题时，第四个标签中的语句按类别 ID 对产品进行升序排序，然后按产品名称进行升序排序。第二次单击时，第五个标签中的语句按类别 ID 对产品进行升序排序，然后按产品名称进行降序排序。

请注意，如果应用程序不提供排序，则不需要 switch 语句。相反，你可以使用类似下面的单个语句来提供分页，该语句返回请求页面的行：

```
return productList.Skip(startIndex).Take(maxRows).ToList();
```

## 对象数据源使用的数据访问类

```
using System;
using System.Configuration;
using System.Data;
using System.Linq;
using System.Data.SqlClient;
using System.ComponentModel;
using System.Collections.Generic;

[DataObject(true)]
public static class ProductDB
{
    public const string DefaultSortColumn = "Name";
    private static List<Product> productList;

    [DataObjectMethodAttribute(DataObjectMethodType.Select)]
    public static List<Product> GetProducts(int startIndex, int maxRows,
        string sortOrder)
    {
        LoadProductList();
        switch (sortOrder)
        {
            case "Name DESC":
                return productList.OrderByDescending(p => p.Name)
                    .Skip(startIndex).Take(maxRows).ToList();
            case "ProductID":
                return productList.OrderBy(p => p.ProductID)
                    .Skip(startIndex).Take(maxRows).ToList();
            case "ProductID DESC":
                return productList.OrderByDescending(p => p.ProductID)
                    .Skip(startIndex).Take(maxRows).ToList();
            case "CategoryID, Name":
                return productList.OrderBy(p => p.CategoryID)
                    .ThenBy(p => p.Name).Take(maxRows).ToList();
            case "CategoryID, Name DESC":
                return productList.OrderBy(p => p.CategoryID)
                    .ThenByDescending(p => p.Name)
                    .Skip(startIndex).Take(maxRows).ToList();
            default:
                return productList.OrderBy(p => p.Name)
                    .Skip(startIndex).Take(maxRows).ToList();
        }
    }

    public static int SelectCount()
    {
        return productList.Count;
    }
    .
    .
    .
}
```

图 17-19 支持分页和排序的数据访问类

## 透视

在本章中，你学习了如何使用对象数据源构建 3 层 Web 应用程序。正如你所见，对象数据源利用 ASP.NET 的数据绑定功能，但仍将表示代码与数据访问代码分开。因此，你可能希望使用对象数据源而不是 SQL 数据源，从而构建 3 层应用程序。

如果你决定在应用程序中使用对象数据源，则需要了解更多有关使用 ADO.NET 代码的信息。为此，我们推荐我们面向 C# 程序员的 ADO.NET 图书，它提供了完整的 ADO.NET 数据库编程课程。读完后，你将能够在有或没有数据源的情况下使用 ADO.NET。

## 术语

| 3 层架构 | 数据对象类 |
| 表示层 | 数据访问类 |
| 中间层 | 业务对象 |
| 业务规则 | 数据对象 |
| 数据库层 | 数据组件 |
| 对象数据源 | 反射 |
| ADO.NET (Active Data Objects) | C# 特性 |
| 业务对象类 | |

## 摘要

- 在 3 层架构中，表示层由定义用户界面的网页组成。中间层由实现应用程序业务规则并管理网页数据访问的类组成。数据库层由数据库本身组成。
- 构建 3 层应用程序的一种方法是使用对象数据源。采用这种方法，你使用 ADO.NET 的类和成员来开发强制执行业务规则并与数据库协同工作的数据访问类。
- 可与对象数据源一起使用的三个 ADO.NET 类是 SqlConnection、SqlCommand 和 SqlDataReader 类。
- ObjectDataSource 控件指定数据访问类的名称以及类中用于选择、更新、删除和插入数据的方法名称。此控件还确定传递给方法的参数。
- 反射是 .NET 功能，可在运行时提供有关已编译类和方法的信息。
- 你可以在数据访问类的 C# 代码中使用 DataObject 和 DataObjectMethod 特性来标识类和方法。这些特性确定配置数据源向导中的下拉列表的内容。

