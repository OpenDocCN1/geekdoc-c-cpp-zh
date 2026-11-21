

## 购物车应用程序的订单页面

![](img/5cb033197cf93d63092d2de16fc45438_580_0.png)

### 描述

- 这是第 9 章中最初介绍的购物车应用程序，但这次它使用 FormView 控件实现，该控件显示所选产品的数据。它还使用了你在第 10 章中学习过的一些 Bootstrap 类和组件。
- FormView 控件的 Item 模板包括绑定到数据源列的标签。它还包括一个 Image 控件，其 ImageUrl 属性绑定到数据源中的 ImageFile 列。
- FormView 控件 Item 模板中控件的对齐是使用 Bootstrap 列类完成的。

### 订单页面的 aspx 文件

图 15-16 显示了购物车应用程序订单页面的 aspx 文件。在这里，FormView 控件包含一个包含两个 div 元素的 Item 模板。第一个包含显示所选产品名称、简短描述、详细描述和价格的四个标签控件。第二个包含显示产品图像的图像控件。这些 div 元素使用 Bootstrap 列类，因此产品图像显示在标签的右侧。

请注意，虽然 Web 窗体设计器生成了 EditItem 和 InsertItem 模板，但此应用程序不使用它们。因此，删除了这些模板，以免它们使列表显得杂乱。

关于此页面绑定表达式中使用的格式字符串，有两点值得注意。首先，用于绑定图像控件的格式字符串是：“Images/Products/{0}”。由于 Products 表中的 ImageFile 列仅包含每个产品的图像文件名，而不包含其完整路径，因此此格式表达式在文件名前加上路径 Images/Products/，以便可以找到图像文件。

其次，用于显示单价的绑定表达式中使用的格式字符串是：“{0:c} each”。结果，价格以货币格式显示，后跟单词“each。”

### 订单页面的代码隐藏文件

图 15-17 显示了订单页面的代码隐藏文件。此代码与第 9 章中介绍的此程序原始版本的代码类似。但是，有两点重大区别。首先，Page_Load 事件处理程序中唯一的代码是在首次加载页面时设置面包屑的代码。此事件处理程序不需要执行任何数据绑定，因为 FormView 控件会自动完成此操作。

其次，此版本中的 GetSelectedProduct 方法比原始版本中的方法更简单。这是因为 DetailsView 控件的数据源根据下拉列表中选定的项目检索单行。这意味着不需要筛选从数据源检索的 DataView 对象。相反，使用索引值 0 从数据源的第一行也是唯一一行中检索数据。

### Order.aspx 文件

```
<%@ Page Title="" Language="C#" MasterPageFile="~/Site.Master"
    AutoEventWireup="true" CodeBehind="Order.aspx.cs" Inherits="Ch15Cart.Order" %>
<%@ MasterType VirtualPath="~/Site.Master" %>

<asp:Content ID="mainContent" ContentPlaceHolderID="mainPlaceholder"
    runat="server">

<div class="row"><%-- row 1: drop-down list --%>
    <div class="form-group">
        <div class="col-sm-8">
            <label class="col-sm-5">Please select a product:</label>
            <div class="col-sm-6">
                <asp:DropDownList ID="ddlProducts" runat="server"
                    AutoPostBack="True" DataSourceID="SqlDataSource1"
                    DataTextField="Name" DataValueField="ProductID"
                    CssClass="form-control">
                </asp:DropDownList>
                <asp:SqlDataSource ID="SqlDataSource1" runat="server"
                    ConnectionString='<%$ ConnectionStrings:HalloweenConnection %>'
                    SelectCommand="SELECT [ProductID], [Name], [ShortDescription],
                    [LongDescription], [ImageFile], [UnitPrice]
                    FROM [Products] ORDER BY [Name]">
                </asp:SqlDataSource>
            </div>
        </div>
    </div>
</div><%-- end of row 1 --%>

<div class="row"><%-- row 2: FormView control --%>
    <asp:FormView ID="FormView1" runat="server"
        DataSourceID="SqlDataSource2">
        <ItemTemplate>
            <div class="col-sm-8">
                <div class="form-group">
                    <div class="col-sm-12">
                        <h4><asp:Label Text='<%# Eval("Name") %>'
                            runat="server" /></h4></div></div>
                <div class="form-group">
                    <div class="col-sm-12">
                        <asp:Label Text='<%# Eval("ShortDescription") %>'
                            runat="server" /></div></div>
                <div class="form-group">
                    <div class="col-sm-12">
                        <asp:Label Text='<%# Eval("LongDescription") %>'
                            runat="server" /></div></div>
                <div class="form-group">
                    <div class="col-sm-12">
                        <asp:Label ID="lblUnitPrice" ClientIDMode="Static"
                            Text='<%# Eval("UnitPrice", "{0:c} each") %>'
                            runat="server" /></div></div>
            </div>
            <div class="col-sm-4">
                <asp:Image ID="imgProduct" runat="server"
                    ImageUrl='<%# Eval("ImageFile", "Images/Products/{0}") %>' />
            </div>
        </ItemTemplate>
    </asp:FormView>
</div><%-- end of row 2 --%>

<asp:SqlDataSource runat="server" ID="SqlDataSource2"
    ConnectionString='<%$ ConnectionStrings:HalloweenConnection %>'
    SelectCommand="SELECT [ProductID], [Name], [ShortDescription],
    [LongDescription], [ImageFile], [UnitPrice]
    FROM [Products]
    WHERE ([ProductID] = @ProductID)">
    <SelectParameters>
        <asp:ControlParameter ControlID="ddlProducts" Name="ProductID"
            PropertyName="SelectedValue" Type="String" />
    </SelectParameters>
</asp:SqlDataSource>
</div><%-- end of row 2 --%>

<div class="row"><%-- row 3: quantity, buttons --%>
    <div class="col-sm-12">
        <div class="form-group">
            <label class="col-sm-1">Quantity:</label>
            <div class="col-sm-3">
                <asp:TextBox ID="txtQuantity" runat="server"
                    CssClass="form-control"></asp:TextBox></div>
            <div class="col-sm-8">
                <asp:RequiredFieldValidator ID="RequiredFieldValidator1"
                    CssClass="text-danger" runat="server"
                    ControlToValidate="txtQuantity" Display="Dynamic"
                    ErrorMessage="Quantity is a required field.">
                </asp:RequiredFieldValidator>
                <asp:RangeValidator ID="RangeValidator1" runat="server"
                    CssClass="text-danger"
                    ControlToValidate="txtQuantity" Display="Dynamic"
                    ErrorMessage="Quantity must range from 1 to 500."
                    MaximumValue="500" MinimumValue="1" Type="Integer">
                </asp:RangeValidator></div>
        </div>
        <div class="form-group">
            <div class="col-sm-12">
                <asp:Button ID="btnAdd" runat="server" Text="Add to Cart"
                    onclick="btnAdd_Click" CssClass="btn btn-default" />
                <asp:Button ID="btnCart" runat="server" Text="Go to Cart"
                    PostBackUrl="~/Cart.aspx" CausesValidation="False"
                    CssClass="btn btn-default" />
            </div>
        </div>
    </div>
</div><%-- end of row 3 --%>
</asp:Content>
```

### Order.aspx.cs 文件

```
public partial class Order : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        // set breadcrumb on first load;
        if (!IsPostBack)
        {
            Master.AddCurrentPage("Home");
        }
    }

    protected void btnAdd_Click(object sender, EventArgs e)
    {
        if (IsValid)
        {
            Product selectedProduct = GetSelectedProduct();
            CartItemList cart = CartItemList.GetCart();
            CartItem cartItem = cart[selectedProduct.ProductID];

            if (cartItem == null)
            {
                cart.AddItem(selectedProduct,
                    Convert.ToInt32(txtQuantity.Text));
            }
            else
            {
                cartItem.AddQuantity(Convert.ToInt32(txtQuantity.Text));
            }
            Response.Redirect("Cart.aspx", false);
        }
    }

    private Product GetSelectedProduct()
    {
        DataView productsTable = (DataView)
            SqlDataSource2.Select(DataSourceSelectArguments.Empty);
        DataRowView row = productsTable[0];

        Product p = new Product();
        p.ProductID = row["ProductID"].ToString();
        p.Name = row["Name"].ToString();
        p.ShortDescription = row["ShortDescription"].ToString();
        p.LongDescription = row["LongDescription"].ToString();
        p.UnitPrice = (decimal)row["UnitPrice"];
        p.ImageFile = row["ImageFile"].ToString();
        return p;
    }
}
```

