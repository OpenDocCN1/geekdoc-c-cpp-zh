

### Order 页面的一些 C# 代码

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        ddlProducts.DataBind();

        string id = "";
        if (RouteData.Values.ContainsKey("productID"))
        {
            id = RouteData.Values["productID"].ToString();
        }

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
    Response.Redirect("~/Shop/Order/" + id);
}

protected void btnAdd_Click(object sender, EventArgs e)
{
    if (Page.IsValid)
    {
        .
        .
        Response.Redirect("~/Shop/Cart");
    }
}
```

### 描述

- 如果 Order 页面不是回发且找到了产品 ID 的路由参数，则从页面的路由数据中检索该参数并在页面上显示产品。否则，将调用 Reload 方法。如果用户从下拉列表中选择了不同的产品，也会调用 Reload 方法。
- Reload 方法使用下拉列表中选定产品的 ID 创建友好 URL。然后，它重定向到该 URL。
- 当用户单击 Order 页面上的 Add to Cart 按钮时，Response 对象的 Redirect 方法中会使用自定义路由重定向到 Cart 页面。

图 11-11 实现 ASP.NET 路由的 C# 代码

## 如何将 ASP.NET 路由与 FriendlyUrls 结合使用

在某些情况下，您会将 ASP.NET 路由与 FriendlyUrls 结合使用。例如，假设您想要使用类似于在购物车应用程序的 ASP.NET 路由版本中看到的 Shop 菜单，但您不想手动映射非自定义路由，例如您在图 11-8 中看到的 ContactUs 页面的路由。然后，您可以对与网站物理结构匹配的路由使用 FriendlyUrls，并对不匹配的路由使用 ASP.NET 路由。在接下来的主题中，您将学习在将 FriendlyUrls 与 ASP.NET 路由结合使用时，处理路由集合和 URL 参数的一些其他技术。

### 如何创建路由集合

当您将 ASP.NET 路由与 FriendlyUrls 结合使用时，可以在安装 FriendlyUrls 时创建的 RouteConfig 类的 RegisterRoutes 方法中，仅映射 ASP.NET 路由的自定义路由。图 11-12 中的第一个示例对此进行了说明。在这里，您可以看到 RegisterRoutes 方法既包含使用 FriendlyUrls 的代码，也包含使用 ASP.NET 路由的自定义路由。请注意，FriendlyUrls 的代码位于前面，如果同时使用 ASP.NET 路由和 FriendlyUrls，这是一个要求。

当您映射自定义路由时，与这些路由对应的 URL 将由 ASP.NET 路由处理。相比之下，不与这些路由对应的 URL 将由 FriendlyUrls 功能处理。例如，由于 ContactUs 页面没有包含自定义路由，因此对该页面的请求将由 FriendlyUrls 处理。此外，任何与目录结构匹配的 Cart、Products 和 Order 页面的请求都将由 FriendlyUrls 处理。您将在片刻后了解更多相关内容以及如何更改此工作方式。

### 如何检索 URL 参数

图 11-12 中的第二个示例展示了在同时使用 ASP.NET 路由和 FriendlyUrls 时如何检索 URL 参数。为此，您将结合本章前面学习的两种技术。首先，您检查 RouteData 对象的 Values 集合是否包含要检索的参数。如果包含，这意味着正在使用 ASP.NET 路由，您可以从 Values 集合中检索参数值。否则，这意味着正在使用 FriendlyUrls，您可以检索包含参数的 URL 段。

### 适用于 FriendlyUrls 和 ASP.NET 路由的 RegisterRoutes 方法

```csharp
public static void RegisterRoutes(RouteCollection routes)
{
    // set up basic FriendlyUrls functionality
    var settings = new FriendlyUrlSettings();
    settings.AutoRedirectMode = RedirectMode.Temporary;
    routes.EnableFriendlyUrls(settings, new MyUrlResolver());

    // map custom static routes
    routes.MapPageRoute("ShopCart", "Shop/Cart", "~/Cart.aspx");
    routes.MapPageRoute("ShopProducts", "Shop/Products", "~/Products.aspx");

    // map a custom dynamic route with a default value for the parameter
    routes.MapPageRoute("ShopOrder", "Shop/Order/{productID}",
        "~/Order.aspx", false,
        new RouteValueDictionary { { "productID", "" } });
}
```

### 检索 URL 参数的代码隐藏文件中的代码

```csharp
string id = "";
if (RouteData.Values.ContainsKey("productID")) {
    // handled by ASP.NET routing - get the named parameter
    id = RouteData.Values["productID"].ToString();
}
else {
    // handled by FriendlyUrls - get the URL segment
    var segments = Request.GetFriendlyUrlSegments();
    if (segments.Count > 0) id = segments[0];
}
```

### 描述

- 当您将 ASP.NET 路由与 FriendlyUrls 结合使用时，需要确保在映射任何 ASP.NET 路由之前，在 RegisterRoutes 方法中调用 EnableFriendlyUrls 方法。
- 您为 ASP.NET 路由映射的路由是与 FriendlyUrls 默认映射不同的路由。
- 要检索 URL 参数，首先检查页面是否包含给定 ID 的参数。如果包含，则知道该参数来自 ASP.NET 路由。在这种情况下，您从页面的 RouteData 属性的 Values 集合中获取参数。
- 如果页面不包含给定 ID 的参数，则使用 Request 对象的 GetFriendlyUrlSegments 方法获取 URL 的段，然后从该集合中检索参数。

## 如何让 ASP.NET 路由处理某些或所有 URL

当为应用程序请求页面时，请求的 URL 决定是使用 ASP.NET 路由还是 FriendlyUrls。例如，图 11-13 中的表格显示了可用于导航到 Order.aspx 页面的三个不同 URL。如果假设包含此页面的应用程序包括图 11-12 中显示的自定义路由，则第一个 URL 将由 ASP.NET 路由处理，第二个和第三个 URL 将由 FriendlyUrls 处理。

无论使用哪个 URL 访问页面，这都能正确工作，但浏览器中显示的 URL 会有所不同。这可能会让用户感到困惑，并可能影响搜索引擎对您网站的索引。因此，您可能希望创建一个自定义解析器类，使页面的大部分或所有 URL 都由 ASP.NET 路由处理。

本图中的第一个代码示例展示了如何创建一个自定义解析器，将传统 URL 转换为友好 URL。为此，它重写了 WebFormsFriendlyUrlResolver 类的 ConvertToFriendlyUrl 方法。此方法的代码检查 path 参数，以查看 URL 是否针对 Order 页面。如果是，它会在路径开头添加 /Shop，从路径中删除 .aspx，然后返回新 URL。否则，它返回基类方法的值。使用此自定义解析器后，表格中的第三个 URL 现在由 ASP.NET 路由处理，但第二个 URL 仍由 FriendlyUrls 处理。

第二个代码示例展示了一个自定义解析器，它使所有 URL 都由 ASP.NET 路由处理。它通过重写 PreprocessRequest 方法和 ConvertToFriendlyUrl 方法来实现这一点。PreprocessRequest 方法使用 HTTP 上下文对象获取 URL，然后检查 URL 是否针对 Order 页面。如果是，它会在路径开头添加 ~/Shop，然后使用 ASP.NET 路由重定向到页面。否则，它会调用基类方法。

您应该知道，此技术需要一些额外的开销，因为重定向会导致与服务器的额外往返。因此，只有在有充分理由时才应重写 PreprocessRequest 方法。这种理由之一是当您将路由参数与数据源一起使用时，如图 11-9 所述。在这种情况下，如果页面由 FriendlyUrls 处理，则页面将无法正常工作，因此您需要确保它始终由 ASP.NET 路由处理。

