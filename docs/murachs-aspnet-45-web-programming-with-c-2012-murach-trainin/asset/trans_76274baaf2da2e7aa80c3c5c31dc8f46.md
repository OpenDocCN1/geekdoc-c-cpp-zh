

## The Order.aspx 文件

```
<div id="order">
    <p id="quantity">
        <asp:Label ID="Label2" runat="server" Text="Quantity:"></asp:Label>
        <asp:TextBox ID="txtQuantity" runat="server"></asp:TextBox>
        <asp:RequiredFieldValidator
            ID="RequiredFieldValidator1" runat="server"
            ControlToValidate="txtQuantity" Display="Dynamic"
            ErrorMessage="Quantity is a required field."
            CssClass="validation"></asp:RequiredFieldValidator>
        <asp:RangeValidator ID="RangeValidator1" runat="server"
            ControlToValidate="txtQuantity" Display="Dynamic"
            ErrorMessage="Quantity must range from 1 to 500."
            MaximumValue="500" MinimumValue="1" Type="Integer"
            CssClass="validation"></asp:RangeValidator>
    </p>
    <asp:Button ID="btnAdd" runat="server" Text="Add to Cart"
        OnClick="btnAdd_Click" />
    <asp:Button ID="Button1" runat="server" Text="Go to Cart"
        CausesValidation="False" PostBackUrl="~/Cart.aspx" />
</div>
</asp:Content>
```

## The Order.aspx.cs 文件

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Data;

public partial class Order : System.Web.UI.Page
{
    protected void btnAdd_Click(object sender, EventArgs e)
    {
        if (Page.IsValid)
        {
            Product selectedProduct = this.GetSelectedProduct();
            CartItemList cart = CartItemList.GetCart();
            CartItem cartItem = cart[selectedProduct.ProductID];
            if (cartItem == null)
            {
                cart.AddItem(selectedProduct, Convert.ToInt32(txtQuantity.Text));
            }
            else
            {
                cartItem.AddQuantity(Convert.ToInt32(txtQuantity.Text));
            }
            Response.Redirect("Cart.aspx");
        }
    }

    private Product GetSelectedProduct()
    {
        DataView productsTable = (DataView)
        SqlDataSource2.Select(DataSourceSelectArguments.Empty);
        DataRowView row = (DataRowView)productsTable[0];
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

## 观点

DetailsView 和 FormView 控件适用于任何一次显示绑定数据一行的应用程序。选择使用哪个控件主要取决于您希望对数据布局拥有多少控制权。如果您想以简单列表形式呈现行中的字段，DetailsView 控件会自动以该格式显示数据。但如果您需要更多对数据布局的控制，则应使用 FormView 控件。

## 术语

主/从页面

## 摘要

- DetailsView 控件显示数据源中单行的数据。虽然此控件支持分页，但通常与列表或 GridView 控件结合使用，后者允许用户选择要显示的项目。

- 主/从页面是显示数据库中项目列表以及列表中某一项目详细信息的页面。DetailsView 控件通常用于页面的详细信息部分。

- DetailsView 控件提供编辑、更新和插入行的功能，无需编写任何 C# 代码。要实现此功能，该控件提供六种不同的命令按钮。但如果您想控制按钮的外观，可以使用命令字段代替命令按钮。

- 为提供数据验证、数据库异常和并发错误处理，您可以为 DetailsView 控件的事件编写事件处理程序。

- 要控制 DetailsView 控件中字段的外观，可以使用模板字段。

- FormView 控件与 DetailsView 控件类似，但 FormView 控件的模板让您对数据的显示方式有更多控制权。

## 练习 15-1 开发使用 DetailsView 控件的应用程序

在本练习中，您将开发一个应用程序，允许用户从 GridView 控件中选择客户，并在 DetailsView 控件中维护该客户。为简化此过程，您将从一个应用程序开始，该应用程序包含一个列出客户的 GridView 控件的页面，以及将用于显示错误消息的验证摘要和标签控件。

## 审查应用程序的起始代码

- 1. 在 aspnet45_cs 目录中打开 Ex15CustMaintDetailsView 应用程序。
- 2. 审查 SQL 数据源的 aspx 代码，并注意它从 Customers 表中检索 Email、LastName 和 FirstName 列。
- 3. 在设计视图中显示页面，并注意 GridView 控件中仅显示 LastName 和 FirstName 列。这是因为 Email 列的 Visible 属性已设置为 False。不过，此列必须包含在数据源中，因为它是 Customers 表的主键，并将用于在 DetailsView 控件中显示所选客户。
- 4. 运行应用程序，查看您可以浏览客户，但无法选择客户。

## 向 GridView 控件添加选择功能

- 5. 向 GridView 控件添加命令字段，以允许用户选择客户。
- 6. 再次运行应用程序，并单击任意客户的 Select 按钮。注意所选行的格式如何变化。这是因为控件中包含 SelectedRowStyle 元素。

## 添加默认 DetailsView 控件

- 7. 在包含验证摘要控件的分区开头添加 DetailsView 控件，并将其宽度设置为 350 像素。
- 8. 为 DetailsView 控件创建数据源，以检索 Customers 表中 GridView 控件所选客户的每个列。确保生成 Insert、Update 和 Delete 语句，并使用乐观并发。
- 9. 使用“添加字段”对话框添加命令字段，以允许用户编辑、删除和添加行。
- 10. 运行应用程序，显示 GridView 控件中客户的最后一页，并选择客户“Barbara White”。该客户的数据应显示在 DetailsView 控件中。
- 11. 单击 Edit 按钮，查看用于编辑客户数据的文本框大小都相同，而地址文本框太小，无法显示该客户的完整地址。
- 12. 单击 Cancel 按钮退出编辑模式，并关闭浏览器窗口。

## 为 DetailsView 控件创建模板

- 13. 使用“字段”对话框将 DetailsView 控件中的每个绑定字段转换为模板字段。
- 14. 修改除 Email 和 State 字段外每个字段的 EditItem 模板，使文本框宽度适合数据，并且用户不能输入超过数据库允许的字符数。（LastName、FirstName 和 PhoneNumber：20 个字符；Address：40 个字符；City：30 个字符；ZipCode：9 个字符。）
- 15. 为您刚修改的每个文本框分配有意义的名称。然后，为这些字段中的每个添加必填字段验证器，在文本框右侧显示星号，如果字段中未输入值，则在验证摘要控件中显示错误消息。
- 16. 在 DetailsView 控件的数据源下方向页面添加另一个数据源。此数据源应从 States 表中检索 StateCode 和 StateName 列，并按 StateName 列对结果进行排序。
- 17. 将 State 字段 EditItem 模板中的文本框替换为下拉列表，并将列表绑定到您刚创建的数据源，以便在下拉列表中显示状态名称并在列表中存储状态代码。然后，使用“数据绑定”对话框（参见第 13 章）将下拉列表的 SelectedValue 属性绑定到 Customers 表的 State 字段。
- 18. 运行应用程序，并单击 DetailsView 控件中的 Edit 按钮，以确保 EditItem 模板中的控件格式正确。
- 19. 将您为 EditItem 模板创建的文本框、验证控件和下拉列表复制到相同字段的 InsertItem 模板中。此外，为 Email 字段的 InsertItem 模板添加必填字段验证器，并修改文本框使其更宽并最多容纳 25 个字符。
- 20. 再次运行应用程序并单击 New 按钮。InsertItem 模板应与 EditItem 模板完全相同，只是电子邮件字段可编辑。

## 添加代码以检查数据库和并发错误

- 21. 为 DetailsView 控件的 ItemUpdated、ItemDeleted 和 ItemInserted 事件添加事件处理程序。ItemUpdated 和 ItemDeleted 方法应检查数据库和并发错误，但 ItemInserted 方法应仅检查数据库错误。如果检测到错误，请在页面底部的标签中显示适当的错误消息。否则，绑定 GridView 控件以反映当前数据。如果需要帮助，请参阅图 15-11。
- 22. 运行应用程序并对其进行测试，以确保其正常工作。

