

## WebFormsFriendlyUrlResolver 类的一些方法

| 方法 | 说明 |
| :--- | :--- |
| TrySetMobileMasterPage | 尝试将页面的 MasterPageFile 属性设置为移动设备专用母版页。返回布尔值。 |
| ConvertToFriendlyUrl | 将带有文件扩展名的 URL 转换为友好 URL。 |
| PreprocessRequest | 在确定应处理友好 URL 的处理程序后，但在调用该处理程序之前调用。 |

## 用于使用 WebFormsFriendlyUrlResolver 类的 using 指令

```csharp
using Microsoft.AspNet.FriendlyUrls.Resolvers;
```

## 阻止应用程序更改为移动母版页的代码

```csharp
public class MyUrlResolver : WebFormsFriendlyUrlResolver
{
    protected override bool TrySetMobileMasterPage(HttpContextBase ctx,
    System.Web.UI.Page page, string mobileSuffix)
    {
        return false;
    }
}
```

## 使用自定义解析器的 RegisterRoutes 方法

```csharp
public static void RegisterRoutes(RouteCollection routes)
{
    var settings = new FriendlyUrlSettings();
    settings.AutoRedirectMode = RedirectMode.Permanent;
    routes.EnableFriendlyUrls(settings, new MyUrlResolver());
}
```

## 说明

- FriendlyUrls 功能使用名为 WebFormsFriendlyUrlResolver 的解析器对象来确定如何处理 URL。
- 您可以通过创建继承 WebFormsFriendlyUrlResolver 类并重写其一个或多个方法的新类来更改解析器对象的默认行为。然后，可以在 RegisterRoutes 方法中将自定义类的实例作为 EnableFriendlyUrls 方法的第二个参数传递。
- 使用自定义解析器的一个原因是重写解析器针对移动设备切换到移动母版页的默认行为。此移动母版页随 FriendlyUrls 的 NuGet 包一起下载，但如果您使用 Bootstrap，可能不想使用它。

## 购物车应用程序中 FriendlyUrls 的 aspx 代码

使用 FriendlyUrls 功能时，每当页面的 aspx 代码引用另一个页面时，都应使用友好 URL。例如，在图 11-5 中，您可以看到购物车应用程序中包含友好 URL 的 aspx 代码。在此，母版页导航栏中每个链接的 NavigateUrl 属性包含友好 URL。此外，Order 页面上 Go to Cart 按钮和 Cart 页面上 Continue Shopping 按钮的 PostBackUrl 属性包含友好 URL。

Products 页面上的 Repeater 控件也使用友好 URL。在此，每个产品的 img 元素编码在链接到 Order 页面的 <a> 元素中。如您所见，此链接的 href 属性编码为包含产品 ID 的友好 URL，以便单击链接时显示该产品。

此图中的最后一个示例是 Order 页面上的 Products 下拉列表。如您所见，已为 SelectedIndexChanged 事件添加了一个事件属性。当用户从下拉列表中选择产品时，此事件触发。您将在下一张图中看到处理此事件的事件处理程序代码。

## 母版页导航栏的一些 aspx 代码

```html
<div class="collapse navbar-collapse" id="mainMenu">
    <ul class="nav navbar-nav">
        <li><asp:HyperLink NavigateUrl="~/Order" runat="server">
            Home</asp:HyperLink></li>
        <li><asp:HyperLink NavigateUrl="~/Cart" runat="server">
            Cart</asp:HyperLink></li>
        <li><asp:HyperLink NavigateUrl="~/Products" runat="server">
            Products</asp:HyperLink></li>
        <li><asp:HyperLink NavigateUrl="~/ContactUs" runat="server">
            Contact Us</asp:HyperLink></li>
    </ul>
</div>
```

## Order 页面上 Go to Cart 按钮的 aspx 代码

```html
<asp:Button ID="btnCart" runat="server" Text="Go to Cart"
    PostBackUrl="~/Cart" CausesValidation="False" CssClass="btn" />
```

## Cart 页面上 Continue Shopping 按钮的 aspx 代码

```html
<asp:Button ID="btnContinue" runat="server"
    PostBackUrl="~/Order" Text="Continue Shopping" CssClass="btn" />
```

## Products 页面上 Repeater 控件的 aspx 代码

```html
<asp:Repeater ID="Repeater1" runat="server" DataSourceID="SqlDataSource1">
    <ItemTemplate>
        <div class="col-sm-6 col-md-3">
            <div class="thumbnail">
                <a href='/Order/<%# Eval("ProductID") %>'><img src='/Images/Products/<%# Eval("ImageFile") %>' alt='<%# Eval("Name") %>' /></a>
                <div class="caption">
                    <h3><%# Eval("Name") %></h3>
                    <p><b>Price: <%# Eval("UnitPrice", "{0:c}") %></b><br><br><%# Eval("LongDescription") %></p>
                </div>
            </div>
        </div>
    </ItemTemplate>
</asp:Repeater>
```

## Order 页面上下拉列表的 aspx 代码

```html
<asp:DropDownList ID="ddlProducts" runat="server" AutoPostBack="True"
    DataSourceID="SqlDataSource1" DataTextField="Name"
    DataValueField="ProductID" CssClass="form-control"
    OnSelectedIndexChanged="ddlProducts_SelectedIndexChanged">
</asp:DropDownList>
```

## 说明

- 每当在 aspx 代码中引用页面的 URL 时，都应使用友好 URL。
- 除了上面显示的代码之外，所有页面标题中的链接和脚本标记都已编码，使其文件路径相对于根目录。

## 购物车应用程序中 FriendlyUrls 的 C# 代码

图 11-6 展示了使用 FriendlyUrls 的购物车应用程序此版本的 C# 代码。首先，当页面加载且未回发时，将使用类似于本章前面所见的代码从 URL 中检索产品 ID。然后，如果找到参数，其值将传递给名为 ShowSelectedProduct 的方法，该方法在页面上显示产品。如果未找到参数，则调用名为 Reload 的方法。

Reload 方法为 Order 页面创建一个友好 URL，其中包含页面下拉列表中当前选定产品的 ID。在此情况下，因为页面未回发，所以这是列表中第一个产品的产品 ID。然后，使用 Response 对象的 Redirect 方法重定向到 Order 页面，以便显示第一个产品。

当用户从 Products 下拉列表中选择另一个产品时，也会调用 Reload 方法。为实现此目的，已为下拉列表的 SelectedIndexChanged 事件编码了事件处理程序。请注意，由于触发此事件时页面会回发，因此 Page_Load 事件处理程序中的代码不会执行。相反，仅执行 Reload 方法。然后，此方法获取用户选择的产品 ID，创建包含该 ID 的 Order 页面友好 URL，并重定向到该 URL。

此图中显示的最后一个方法是当用户单击 Order 页面上的 Add to Cart 按钮时执行的事件处理程序。此事件处理程序中的最后一条语句调用 Response 对象的 Redirect 方法，使用友好 URL 重定向到 Cart 页面。

您应该知道，此处展示的代码实现了 Post-Redirect-Get (PRG) 模式，您将在第 21 章中了解该模式。此模式确保浏览器地址栏中的 URL 参数与页面上显示的产品匹配。

## 重定向到友好 URL 的 Order 页面的 C# 代码

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        ddlProducts.DataBind();

        string id = "";
        var segments = Request.GetFriendlyUrlSegments();
        if (segments.Count > 0) id = segments[0];

        if (id == "") Reload();
        else ShowSelectedProduct(id);
    }
}

protected void ddlProducts_SelectedIndexChanged(object sender, EventArgs e)
{
    Reload();
}

private void Reload()
{
    var id = ddlProducts.SelectedValue;
    var url = FriendlyUrl.Href("~/Order", id);
    Response.Redirect(url);
}

protected void btnAdd_Click(object sender, EventArgs e)
{
    if (Page.IsValid)
    {
        .
        .
        Response.Redirect("~/Cart");
    }
}
```

## 说明

- 如果 Order 页面未回发，则会从 URL 中检索产品 ID 参数（如果存在），并调用 ShowSelectedProduct 方法在页面上显示产品。如果参数不存在，则调用 Reload 方法。
- Reload 方法使用 FriendlyUrl 对象的 Href 方法创建包含下拉列表中当前选定产品 ID 的友好 URL。然后，它重定向到该 URL。
- 如果用户从下拉列表中选择不同的产品，也会调用 Reload 方法。为实现此目的，已将 SelectedIndexChanged 事件处理程序绑定到该控件。
- 当用户单击 Order 页面上的 Add to Cart 按钮时，Response 对象的 Redirect 方法中使用友好 URL 重定向到 Cart 页面。
- 此应用程序还使用自定义解析器，该解析器重写 TrySetMobileMasterPage 方法，因此移动设备上不使用移动母版页。

