

## 常用 HTML 辅助程序

| HTML 辅助程序 | 对应的 HTML |
| :--- | :--- |
| Html.ActionLink | <a href="">Text</a> |
| Html.BeginForm | <form action="" method=""></form> |
| Html.Checkbox[For] | <input type="checkbox" /> |
| Html.DropDownList[For] | <select></select> |
| Html.Hidden[For] | <input type="hidden" /> |
| Html.Label[For] | <label for="" /> |
| Html.Password[For] | <input type="password" /> |
| Html.RadioButton[For] | <input type="radio" /> |
| Html.TextArea[For] | <textarea></textarea> |
| Html.TextBox[For] | <input type="text" /> |

## 使用传统 HTML 和 Razor 的带下拉列表的表单元素

```
<form id="frmDropDown" action="/Order/Index" method="post">
    <select id="ddlProducts" name="ddlProducts" class="autoPostBack">
        @foreach (var item in @Model.ProductsList){
            <option value="@item.Value" selected="@item.Selected">
                @item.Text
            </option>
        }
    </select>
</form>
```

## 使用 HTML 辅助程序的相同表单元素和下拉列表

```
@using (Html.BeginForm("Order", "Index", FormMethod.Post,
    new { id = "frmDropDown" }))
{
    @Html.DropDownList("ddlProducts", Model.ProductsList,
        new { @class = "autoPostBack" })
}
```

## 使用传统 HTML 和 Razor 的文本框和隐藏字段

```
<input id="txtQuantity" name="txtQuantity" type="text"
    value="@product.Quantity" class="form-control" />
<input type="hidden" name="hdnId" value="@product.ProductID" />
```

## 使用 HTML 辅助程序的相同文本框和隐藏字段

```
@Html.TextBox("txtQuantity", @product.Quantity,
    new { @class = "form-control" })
@Html.Hidden("hdnId", @product.ProductID)
```

## 说明

- MVC HTML 辅助程序类似于 Web 表单中的服务器控件。
- 大多数 HTML 辅助程序都有一个带 For 的第二个版本。此版本用于模型绑定，您将在本章末尾看到。

## 如何使用重定向

如果您的 Web 应用程序有多个页面，则需要在页面中添加导航链接。您还需要在代码中进行重定向，例如在处理回发后。

要提供导航链接，可以使用传统的 HTML 锚元素或图 25-13 中所示的 Html.ActionLink 辅助程序。使用辅助程序的好处是，您不需要担心相对 URL 是否正确。相反，您提供控制器名称和操作方法名称，MVC 路由框架会处理其余部分。使用上一幅图中所示的 Html.BeginForm 辅助程序也是同样的好处。

此图展示了如何使用 Html.ActionLink 方法创建导航链接，并提供了注释，解释发送到该方法的每个参数。路由参数是您包含任何 URL 参数的地方。此图中的参数正在为默认路由模式的 id 部分添加一个值。

htmlArguments 参数是您可以向 Html.ActionLink 辅助程序生成的锚元素添加属性的方式。此图中的参数正在添加 class="link" 属性。

要在代码中重定向，您使用此图中表格所示的 Redirect 方法之一。这类似于在 Web 表单应用程序中使用 Response.Redirect 方法，事实上，MVC 方法在底层使用 Response.Redirect 方法。每个 MVC 方法都有两个版本。Redirect 版本向浏览器返回 302 Found 响应状态码，而 RedirectPermanent 版本返回 301 Moved Permanently 状态码。

在控制器之间重定向时，您大多数情况下会使用 RedirectToAction 方法。如果您重定向到同一控制器中的操作方法，控制器名称参数是可选的，但通常最好包含它，以便清楚代码在做什么。

当表单提交时，ASP.NET MVC 应用程序通常使用 PRG（Post-Redirect-Get）模式。这是为了避免第 21 章中描述的后退按钮和刷新问题，并将将数据发送到服务器的 POST 责任与从服务器检索数据的 GET 责任分开。

此图展示了 Cart 控制器中的 PRG 模式示例。在这里，POST List 操作方法将项目添加到购物车，然后重定向到 GET List 操作方法以显示购物车。由于 POST 方法在其处理过程中检索购物车对象，它会通过 TempData 对象将其发送到 GET 方法。这类似于使用会话状态，TempData 对象实际上在底层使用会话状态。区别在于 TempData 对象中的数据仅在接收到下一个请求之前存储。

## 使用 Html.ActionLink 辅助程序方法在视图中重定向

```
@Html.ActionLink(Model.Name,
"Index",
"Order",
new { id = Model.ProductID },
new { @class = "link" }
)
```

## 使用 Redirect 方法在控制器中重定向

| 方法 | 说明 |
|---|---|
| Redirect[Permanent]() | 需要完整 URL。最常用于外部 URL。 |
| RedirectToRoute[Permanent]() | 需要完整 RouteDictionary 对象。 |
| RedirectToAction[Permanent]() | 需要操作方法名称。有重载。 |

## 控制器中重定向的三个示例

```
[HttpGet]
public RedirectResult Index() {
    return Redirect("http://www.murach.com");
}

[HttpPost]
public RedirectToRouteResult Index(OrderViewModel order) {
    return RedirectToRoute(
    Url.RouteUrl(new { controller = "Order", action = "Index" }));
}

[HttpGet]
public ActionResult Index(string id) {
    if (id == null)
    return RedirectToAction("Index", "Order");
    else
    //code to get product by id goes here
    return View(product);
}
```

## 控制器中的 Post-Redirect-Get 模式

```
[HttpGet]
public ViewResult List() {
    CartViewModel cart = (CartViewModel)TempData["cart"];
    return View(cart);
}

[HttpPost]
public RedirectToRouteResult List(OrderViewModel order) {
    //code to add order and get cart goes here
    TempData["cart"] = cart;
    return RedirectToAction("List", "Cart");
}
```

## 说明

- 推荐在 ASP.NET MVC 中使用 PRG（Post-Redirect-Get）模式。您可以使用 TempData 对象将数据从 POST 操作传递到 GET 操作。

## 如何使用 jQuery 添加 AutoPostBack 功能

ASP.NET Web Forms 的一个实用功能是，您可以将下拉列表和复选框等控件的 AutoPostBack 属性设置为 True。这使得这些控件在值更改时发起回发。尽管 ASP.NET MVC 中没有此功能，但使用图 25-14 所示的 jQuery 可以轻松添加它。使用此代码后，要为控件添加 AutoPostBack 功能，您只需添加一个值设置为 "autoPostBack" 的 class 属性。此处显示了一个示例，您也在图 25-12 的 select 元素中看到了此功能。

## 如何使用 FormCollection 对象

为了帮助您处理发布回服务器的数据，ASP.NET MVC 将数据存储在 FormCollection 对象中。这是一个 NameValueCollection 对象，以键/值对形式存储值。每个键/值对的键是元素的名称。

为了说明如何使用 FormCollection 对象，图 25-14 显示了 Order 控制器。此控制器有两个 Index 操作方法，一个处理 POST 请求，一个处理 GET 请求。如前所述，相应的 Order 视图包含一个发布到 Order/Index 的表单。表单中有一个 name 属性为 "ddlProducts"、class 属性为 "autoPostBack" 的 select 元素。这意味着每次 select 元素的值更改时，表单都会发布到服务器，并且所选值包含在 FormCollection 对象中。

在此示例中，POST Index 操作方法从 FormCollection 对象检索所选值，该值作为字符串返回。然后，它通过重定向到 GET Index 操作来启动 PRG 模式。为此，它使用 RedirectToAction 方法，并传递操作方法名称、控制器名称以及作为 id URL 参数的 select 值。

尽管它不使用 FormCollection 对象，但花一分钟了解 GET Index 操作方法的工作原理也是值得的。首先，它检查 TempData 对象中是否有一个名为 products 的 SelectList 对象。如果不存在，它会从 Order 模型获取产品列表，并通过发送列表、值字段名称、显示字段名称和所选产品的 id 来创建一个新的 SelectList 对象。

然后，它检查 id URL 参数。如果没有，它会获取 SelectList 对象中第一个项目的 id，将 SelectList 对象保存在 TempData 对象中，以便不必再次构建它，然后使用 RedirectToAction 方法和第一个项目的 id 重定向到自身。

如果有 id 参数，它会创建一个新的 Order 视图模型，并将其和 id 传递给 Order 模型，该模型使用该 id 的产品数据加载视图模型。然后，它将产品列表添加到视图模型中，并将视图模型发送到视图。请注意，此操作方法的返回类型是基础 ActionResult。这样，该方法可以返回 ViewResult 或 RedirectToRouteResult 对象。

