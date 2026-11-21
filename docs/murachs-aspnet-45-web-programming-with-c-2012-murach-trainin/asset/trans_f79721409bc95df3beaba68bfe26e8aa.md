

## HttpCookieCollection 类的常见成员

| 索引器 | 说明 |
|---|---|
| [名称] | 指定名称的 Cookie。 |
| 属性 | 说明 |
| Count | 集合中的 Cookie 数量。 |
| 方法 | 说明 |
| Add(cookie) | 向集合中添加一个 Cookie。 |
| Clear() | 从集合中移除所有 Cookie。 |
| Remove(name) | 从集合中移除指定名称的 Cookie。 |

## 创建新 Cookie 并将其添加到 HttpResponse 对象的方法

```csharp
private void AddCookie()
{
    HttpCookie nameCookie = new HttpCookie("UserName", txtUserName.Text);
    nameCookie.Expires = DateTime.Now.AddYears(1);
    Response.Cookies.Add(nameCookie);
}
```

## 从 HttpRequest 对象中检索 Cookie 值的方法

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    if ((Request.Cookies["UserName"] == null))
    lblUserName.Text = "Welcome back, "
    + Request.Cookies["UserName"].Value + ".";
}
```

## 删除持久性 Cookie 的方法

```csharp
private void deleteCookie()
{
    HttpCookie nameCookie = new HttpCookie("UserName");
    nameCookie.Expires = DateTime.Now.AddSeconds(-1);
    Response.Cookies.Add(nameCookie);
}
```

## 说明

- Cookie 由 HttpCookieCollection 类定义的集合进行管理。
- 要访问请求或响应的 Cookie 集合，请使用 HttpRequest 或 HttpResponse 对象的 Cookies 属性。要引用这些对象，请使用页面的 Request 和 Response 属性。
- 要删除持久性 Cookie，请创建一个与要删除的 Cookie 同名的 Cookie，并将其 Expires 属性设置为已过去的时间。然后，当客户端系统检测到 Cookie 已过期时，它会将其删除。

## 如何启用或禁用 Cookie

如果应用程序依赖于 Cookie 的使用，则在测试应用程序时，您需要确保浏览器中已启用 Cookie。反之，要测试即使禁用了 Cookie 也能正常工作的应用程序，则需要在浏览器中禁用 Cookie。为此，您可以使用图 8-11 中介绍的技术。

如果您使用的是 Internet Explorer，则使用滑块控件来确定允许哪些 Cookie。默认设置为“中”，它同时启用会话 Cookie 和持久性 Cookie。要禁用这两种类型的 Cookie，可以选择阻止所有 Cookie 的隐私设置。或者，您可以使用单击“高级”按钮时显示的对话框来替代默认设置，使浏览器接受会话 Cookie 但禁用持久性 Cookie。

此图还描述了如果您使用 Google Chrome 或 Mozilla Firefox 如何启用或禁用 Cookie。虽然这些技术因浏览器而异，并且在以后的浏览器版本中可能会更改，但您应该能够找出对所使用的任何浏览器需要执行的操作。

## 禁用 Cookie 的 Internet Explorer 对话框

![](img/5851b0288f4f8850a77a096ee3768af3_306_0.png)

## 如何为 Internet Explorer 启用或禁用 Cookie

- 1. 选择“工具”>“Internet 选项”命令。
- 2. 选择“隐私”选项卡，然后使用滑块控件设置安全级别以接受或阻止 Cookie。
- 3. 要分别启用或禁用持久性 Cookie 和会话 Cookie，请单击“高级”按钮，并从高级隐私设置中进行选择。

## 如何为 Google Chrome 启用或禁用 Cookie

- 1. 单击地址栏右侧的菜单图标，然后选择“设置”。
- 2. 滚动到页面底部，然后单击“显示高级设置”链接。
- 3. 选择“隐私”，然后选择“内容设置”，再选择“阻止网站设置任何数据”按钮。

## 如何为 Mozilla Firefox 启用或禁用 Cookie

- 1. 从菜单栏选择“工具”>“选项”命令。
- 2. 单击“隐私”图标，然后从 Firefox 将下拉列表中选择“为历史记录使用自定义设置”选项。
- 3. 选中或取消选中“接受网站 Cookie”选项，并从“保留至”下拉列表中选择一项。

## 如何使用 URL 编码

URL 编码提供了另一种通过在客户端页面中存储信息来维护状态的方法。此信息存储在添加到 URL 末尾的查询字符串中，如图 8-12 所示。由于使用查询字符串是一种常见技术，您可能已经在 Google 等搜索网站以及 Ebay 和 Amazon 等购物网站上见过它们的使用。

在此图的顶部，您可以看到两个包含查询字符串的 URL。第一个包含名为 cat（表示类别）的单个属性，第二个包含名为 cat 和 prod 的两个属性。如您所见，要添加查询字符串，请在 URL 后编码一个问号。然后，编码第一个属性的名称、一个等号以及要分配给该属性的值。要包含另一个属性，请编码一个和号（&），后跟属性的名称和值。

在大多数情况下，您将在超链接或锚（<a>）元素中使用查询字符串，以将信息从应用程序的一个页面传递到另一个页面。此图中的第二个示例演示了如何将查询字符串与超链接一起使用。在此处，超链接的 NavigateUrl 属性指示它将链接到名为 Product.aspx 的页面。此外，URL 包含一个查询字符串，其中包含 Category 和 product 值。Product 页面随后可以使用这些值来显示指定产品的信息。

您将查询字符串与锚元素一起使用的方式大致相同。此图中的第三个示例对此进行了说明。在此处，href 属性指定带有查询字符串的 URL。

要检索查询字符串中包含的值，请使用 Request 对象的 QueryString 属性，如第四个示例所示。此示例中的两条语句检索第二个和第三个示例中查询字符串传递的两个值。

第五个示例显示，您还可以在为 Redirect、RedirectPermanent 或 Transfer 方法编码的 URL 中使用查询字符串。在此处，URL 包含一个带有单个属性的查询字符串，该属性包含类别 ID。您还应意识到，您可以在按钮控件的 PostBackUrl 属性中编码查询字符串，尽管您不太可能这样做。

最后一个示例显示了一种相对较新的在 URL 中存储信息的方法。这种类型的 URL 通常称为 SEO 友好 URL，或者简称为友好 URL，因为搜索引擎不会存档普通 URL 中的查询字符串。但是，对于友好 URL，搜索引擎会存档整个 URL。它们也被称为友好 URL，因为它们更易于用户阅读和记忆。

虽然 SEO 友好 URL 需要一些额外的编码，但 ASP.NET 具有一个路由框架，使它们易于使用。您将在第 11 章中了解更多相关内容。

## 两个带有查询字符串的 URL

```
~/Order.aspx?cat=costumes
~/Order.aspx?cat=props&prod=rat01
```

## 一个带有包含查询字符串的 URL 的超链接

```
<asp:Hyperlink ID="Hyperlink1" runat="server"
NavigateUrl="~/Product.aspx?cat=fx&amp;prod=fog01">Fog machine
</asp:HyperLink>
```

## 一个带有包含查询字符串的 URL 的锚元素

```
<a href="product.aspx?cat=fx&prod=fog01">Fog machine</a>
```

## 检索查询字符串属性值的语句

```
string categoryID = Request.QueryString["cat"];
string productID = Request.QueryString["prod"];
```

## 在 Redirect 方法中使用带有查询字符串的 URL 的代码

```
Response.Redirect("~/Order.aspx?cat=" + categoryID);
```

## 一个 SEO 友好 URL

```
~/Order.aspx/props/rat01
```

## 说明

- 使用 URL 编码时，由属性/值对组成的查询字符串会添加到 URL 末尾。查询字符串经常用于超链接和锚 <> 元素中，以将信息从应用程序的一个页面传递到另一个页面，或在同一页面上显示不同的信息。

- 查询字符串也可用于为 Response.Redirect、Response.RedirectPermanent 或 Server.Transfer 调用指定的 URL，并且可以用于按钮控件的 PostBackUrl 属性。

- 当您使用超链接、锚元素或为当前页面指定 URL 的 Redirect 或 Transfer 方法时，该页面将被处理，就好像它是第一次被请求一样。

- 要编码查询字符串，请在 URL 后跟一个问号、属性名称、一个等号和一个值。要编码两个或多个属性，请使用和号（&）将它们分隔开，并且不要在查询字符串中包含任何空格。

- 要检索查询字符串属性的值，请使用 HttpRequest 对象的 QueryString 属性并指定属性名称。要引用 HttpRequest 对象，请使用页面的 Request 属性。

- 不同的浏览器对 URL 的查询字符串中的字符数施加了不同的限制。但是，大多数浏览器都支持至少 2000 个字符的 URL。

- URL 编码的一项最新发展是 SEO 友好 URL，它可以改善搜索引擎优化。您将在第 11 章中了解更多有关它们的内容。

