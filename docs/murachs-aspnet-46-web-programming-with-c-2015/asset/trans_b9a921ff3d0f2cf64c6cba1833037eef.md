

## aspx 文件

图 18-12 展示了产品列表应用程序的关键 aspx 代码。它以一个 Bootstrap 行开始，该行包含名为 ddlCategory 的 DropDownList 控件。该控件的 ItemType 属性指示它绑定到 Category 实体类型，而其 SelectMethod 属性指示其显示的数据是从代码隐藏文件中名为 ddlCategory_GetData 的方法检索的。请注意，IntelliSense 不一定总是为下拉列表的 SelectMethod 属性提供完成列表。在这种情况下，您需要手动输入此属性的值。

第二个 Bootstrap 行包含名为 grdProducts 的 GridView 控件。该控件的 ItemType 属性指示它绑定到 Product 实体类型，而其 SelectMethod 属性指示其显示的数据是从名为 grdProducts_GetData 的方法检索的。除了这些属性外，AllowSorting 和 AllowPaging 属性设置为 True，PageSize 属性设置为 4。

在 Columns 元素中，您可以看到三个绑定字段具有 SortExpression 属性。此外，还添加了一个模板字段。由于 GridView 控件是强类型的，该字段可以使用 Item 关键字来访问行绑定到的底层 Product 对象。在此示例中，Item 关键字用于获取 Product 对象的 UnitPrice 和 OnHand 属性，然后将它们相乘以获取库存总成本。然后在结果上调用 ToString 方法将其格式化为货币值。

## Default.aspx 文件的关键代码

```html
<div class="row">
    <div class="col-xs-12">
        <h1>Product List</h1>
        <div class="form-group">
            <label class="col-sm-3 text-left">Choose a category:</label>
            <div class="col-sm-4">
                <asp:DropDownList ID="ddlCategory" runat="server"
                    ItemType="Ch18ProductList.Models.Category"
                    SelectMethod="ddlCategory_GetData" AutoPostBack="True"
                    DataValueField="CategoryID" DataTextField="LongName"
                    CssClass="form-control"></asp:DropDownList>
            </div>
        </div>
    </div>
</div>
<div class="row">
    <div class="col-xs-12 table-responsive">
        <asp:GridView ID="grdProducts" runat="server"
            AutoGenerateColumns="False" DataKeyNames="ProductID"
            CssClass="table table-bordered table-striped table-condensed"
            OnPreRender="grdProducts_PreRender"
            AllowSorting="True" AllowPaging="True" PageSize="4"
            ItemType="Ch18ProductList.Models.Product"
            SelectMethod="grdProducts_GetData">
            <Columns>
                <asp:BoundField DataField="ProductID" HeaderText="ID"
                    ItemStyle CssClass="col-xs-2" />
                <asp:BoundField HeaderText="Name" DataField="Name"
                    SortExpression="Name">
                    <ItemStyle CssClass="col-xs-3" />
                </asp:BoundField>
                <asp:BoundField HeaderText="Unit Price" DataField="UnitPrice"
                    SortExpression="UnitPrice" DataFormatString="{0:C}">
                    <ItemStyle CssClass="col-xs-2 text-right" />
                    <HeaderStyle CssClass="text-right" />
                </asp:BoundField>
                <asp:BoundField HeaderText="On Hand" DataField="OnHand"
                    SortExpression="OnHand">
                    <ItemStyle CssClass="col-xs-2 text-right" />
                    <HeaderStyle CssClass="text-right" />
                </asp:BoundField>
                <asp:TemplateField HeaderText="Total Inventory">
                    <ItemTemplate>
                        <asp:Label ID="Label2" runat="server"
                            Text='<%# (Item.UnitPrice * Item.OnHand)
                            .ToString("c") %>'></asp:Label>
                    </ItemTemplate>
                    <ItemStyle CssClass="col-xs-3 text-right" />
                    <HeaderStyle CssClass="text-right" />
                </asp:TemplateField>
            </Columns>
            <PagerStyle CssClass="pagerStyle" />
        </asp:GridView>
    </div>
</div>
```

## 代码隐藏文件

图 18-13 展示了产品列表应用程序的代码隐藏文件。它以两个 using 指令开始。这些指令允许您在不使用完全限定名称的情况下使用 Models 文件夹中的实体类和模型绑定属性。

页面类中的第一条语句声明了一个存储 HalloweenEntities 对象上下文新实例的变量。该变量在类级别声明，以便下拉列表和 GridView 控件的选择方法都可以使用它。

第一个选择方法用于 Category 下拉列表。它从 Halloween 数据库中选择所有类别，并按长名称对其进行排序。该方法的返回类型是 IQueryable。请注意，您可以将返回类型更改为 IEnumerable，因为下拉列表不使用分页或排序。但是，在这种情况下，您需要在查询上调用 ToList 方法以执行它，从而返回查询结果。

第二个选择方法用于 Products GridView 控件。该方法也具有 IQueryable 返回类型，以便轻松提供分页和排序。该方法接受一个字符串参数，该参数从下拉列表 (ddlCategory) 获取。然后，该方法检查参数的值，如果参数的值为 null，则将 Categories 表中第一个类别的 ID 分配给它。之后，该方法选择与类别 ID 匹配的所有产品，并按名称对它们进行排序。

请注意，在此方法中，如果下拉列表的值为 null，则类别将按长名称排序，这与下拉列表的选择方法中的排序方式相同。这样，您可以确保 FirstOrDefault 方法检索到的类别与页面首次加载时在下拉列表中显示的类别相同。

还要注意，由于 GridView 控件中不显示任何类别数据，因此此方法中的查询表达式不使用 Include 方法来检索相关类别。但是，如果 GridView 控件确实显示类别数据，则您会希望使用 Include 方法，以便在加载产品数据的同时加载类别数据。否则，您需要为每个产品使用单独的查询来加载类别数据。这将导致多次数据库调用，并可能导致性能下降。

代码隐藏文件中的最后一个方法是 GridView 控件 PreRender 事件的事件处理程序。您在前面的章节中见过类似的代码。它会导致 ASP.NET 在为 GridView 控件呈现的表中包含 thead 和 tbody 元素。这样，Bootstrap 表格类将产生预期的结果。

## Default.aspx.cs 文件

```csharp
using Ch18ProductList.Models;
using System.Web.ModelBinding;

public partial class Default : System.Web.UI.Page
{
    HalloweenEntities db = new HalloweenEntities();

    public IQueryable<Category> ddlCategory_GetData()
    {
        return from c in db.Categories
            orderby c.LongName
            select c;
    }

    public IQueryable<Product> grdProducts_GetData(
        [Control] string ddlCategory)
    {
        // get first category ID from database if nothing is passed in
        if (ddlCategory == null)
            ddlCategory = (from c in db.Categories
                orderby c.LongName
                select c).FirstOrDefault().CategoryID;

        // get the products for the selected category
        return from p in db.Products
            where p.CategoryID == ddlCategory
            orderby p.Name
            select p;
    }

    protected void grdProducts_PreRender(object sender, EventArgs e)
    {
        // to format the generated Bootstrap table
        grdProducts.HeaderRow.TableSection = TableRowSection.TableHeader;
    }
}
```

## 描述

- using 指令允许您使用对象而无需使用完全限定名称。第一个指令提供对 Models 文件夹中的对象上下文和实体类的访问，第二个指令包含模型绑定属性。
- 由于不止一个方法将使用 HalloweenEntities 对象上下文，因此持有它的变量在类级别声明。
- 两个选择方法都具有 IQueryable 返回类型，这是 Visual Studio 默认生成的类型。在大多数情况下，这是您想要的，并且它允许您使用标准技术实现分页和排序。
- 如果您打算在数据控件中使用与另一个对象相关的对象，则应使用急加载。否则，将为每一行使用单独的查询从数据库中检索相关对象。

