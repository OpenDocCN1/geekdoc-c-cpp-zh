

## 使用 Cookie、应用程序状态和缓存的应用程序

为了向你展示如何在应用程序中使用 Cookie、应用程序状态和缓存，本章最后展示了购物车应用程序的两个页面，并添加了一些功能。

### Order 和 CheckOut 页面

图 8-13 显示了你在第 1 节中学习过的购物车应用程序的 Order 页面和第一个 CheckOut 页面。但现在，Order 页面包含带有用户名的欢迎消息。当用户完成图中所示的第一个 CheckOut 页面时，此名称会存储在 Cookie 中。之后，每当请求 Order 页面时，都会从 Cookie 中检索该名称。

此外，Order 页面的页脚现在包含两行数据。第一行显示此项目在缓存中最后一次更新的日期和时间。此值保存在应用程序的缓存对象中。第二行显示此页面在应用程序生命周期内被访问的次数。此值保存在应用程序状态对象中。

此图还显示了 Order 页面上新项目的 aspx 代码。在这里，你可以看到所有项目都在标签控件中显示。虽然本章没有显示 CheckOut 页面的 aspx 代码，但其三个控件的 ID 分别为 txtFirstName、txtLastName 和 btnContinue。

### 使用 Cookie 和应用程序状态的 Order 页面

![](img/5851b0288f4f8850a77a096ee3768af3_310_0.png)

### 第一个 CheckOut 页面

![](img/5851b0288f4f8850a77a096ee3768af3_310_1.png)

### Order 页面上欢迎消息和页脚的 aspx 代码

```
<section>
    <asp:Label Id="lblWelcome" runat="server"></asp:Label>
    <form id="form1" runat="server">
        ...
    </form>
    ...
    <footer>
        Last Updated: <asp:Label Id="lblUpdateTime" runat="server"></asp:Label><br />
        Number of Page Hits: <asp:Label Id="lblPageHits" runat="server"></asp:Label>
    </footer>
</section>
```

### Order 和 CheckOut 页面的关键 C# 代码

图 8-14 展示了 Order 和 CheckOut 窗体代码隐藏文件中的关键 C# 代码。首先查看 CheckOut 页面的代码。在那里，Continue 按钮的 Click 事件处理程序首先将名为“expiry”的 DateTime 对象设置为当前时间后 5 分钟。然后，接下来的两条语句调用 SetResponseCookie 方法，将 FirstName 和 LastName Cookie 添加到此应用程序的 HTTP 响应中。但是请注意，这两个 Cookie 都只持续五分钟。此事件处理程序中的最后一条语句重定向到 Order 页面。

现在，查看 Order 页面 Load 事件处理程序的代码。在 SQL 数据源绑定到下拉列表后，名为“HitCount”的项目从应用程序状态对象中检索并存储在名为 hitCount 的整数变量中。然后，该变量加一，应用程序状态中的 HitCount 项目设置为该变量的值。最后，hitCount 变量的值转换为字符串并存储在页面页脚的标签中。

Order 页面 Load 事件处理程序中的下一段代码从请求对象中获取 FirstName Cookie。如果它不为 null，则此 Cookie 的值会连接到欢迎消息的字符串中，并将消息放入 section 元素开头的标签中。这会在 Order 页面的标题下方显示该消息。

第三段代码使用缓存从缓存对象中获取 LastUpdateTime 项目的值。如果该项目为 null，则将名为“lastUpdateTime”的对象设置为当前日期和时间。然后，它使用 Cache 对象的 Insert 方法将该项目添加到缓存中，过期时间为 10 分钟后。请注意，此文件开头包含了 System.Web.Caching 命名空间的 using 语句，因此不需要限定此方法最后一个参数所使用的 Cache 枚举。最后，此段代码将该项目的值放入页面页脚的标签控件中。

### Order 页面代码隐藏中的关键代码

```
protected void Page_Load(object sender, EventArgs e)
{
    //bind drop-down list and update page hit count on first load
    if (!IsPostBack)
    {
        ddlProducts.DataBind();
        Application.Lock();
        int hitCount = Convert.ToInt32(Application["HitCount"]);
        hitCount++;
        Application["HitCount"] = hitCount;
        Application.UnLock();
        lblPageHits.Text = hitCount.ToString();
    }
    //get and show product data on every load
    ...
    //get firstname from cookie and set welcome message if it exists
    HttpCookie cookie = Request.Cookies["FirstName"];
    if (cookie != null)
    {
        lblWelcome.Text = "Welcome back, " + cookie.Value + "!";
    }
    //get last update from cache, then display it
    //or set last update in cache to now plus 10, then display
    object lastUpdateTime = Cache.Get("LastUpdateTime");
    if (lastUpdateTime == null)
    {
        lastUpdateTime = DateTime.Now;
        Cache.Insert("LastUpdateTime", lastUpdateTime, null,
        DateTime.Now.AddMinutes(10), Cache.NoSlidingExpiration);
    }
    lblUpdateTime.Text = lastUpdateTime.ToString();
    ...
}
```

### 第一个 CheckOut 页面代码隐藏文件中的关键代码

```
public partial class CheckOut : System.Web.UI.Page
{
    protected void btnContinue_Click(object sender, EventArgs e)
    {
        if (Page.IsValid)
        {
            DateTime expiry = DateTime.Now.AddMinutes(5);
            this.SetResponseCookie("FirstName", txtFirstName.Text, expiry);
            this.SetResponseCookie("LastName", txtLastName.Text, expiry);
            Response.Redirect("~/Order.aspx");
        }
    }
    private void SetResponseCookie(string name, string value,
    DateTime expiry)
    {
        HttpCookie cookie = new HttpCookie(name, value);
        cookie.Expires = expiry;
        Response.Cookies.Add(cookie);
    }
}
```

## 展望

如果本章达到了目的，你现在应该能够在适合你的应用程序时使用视图状态、会话状态、应用程序状态、缓存、Cookie 和 URL 编码。在使用这些技术时，你通常会发现需要在单个应用程序中使用其中两种或更多。例如，大多数 Web 应用程序同时使用视图状态和会话状态。许多应用程序还使用缓存、Cookie 和 URL 编码。

## 术语

- 视图状态
- 视图状态对象
- 会话状态
- 会话状态对象
- 会话 ID
- 进程内模式
- 会话状态存储提供程序
- 基于 Cookie 的会话跟踪
- 无 Cookie 会话跟踪
- 可序列化
- 应用程序
- 应用程序对象
- 应用程序状态
- 应用程序状态对象
- 缓存
- 缓存对象
- 缓存回收
- Cookie
- 会话 Cookie
- 持久 Cookie
- URL 编码
- 查询字符串
- SEO 友好 URL
- 友好 URL

## 摘要

- 视图状态由视图状态对象实现，该对象保留页面和控件属性在一次页面执行到另一次页面执行之间发生变化的值。这些值被编码在一个字符串中，该字符串分配给一个隐藏输入字段，并在浏览器之间传递。
- 为页面或控件禁用视图状态的两个原因是：(1) 因为视图状态会恢复你不希望恢复的数据，以及 (2) 因为视图状态存储非常大，以至于影响页面性能。
- ASP.NET 使用会话状态来跟踪每个用户的会话。为此，它创建一个包含会话 ID 的会话状态对象，并将此 ID 在浏览器之间传递。服务器使用此 ID 获取用户的会话状态对象。
- 要处理视图状态对象或会话状态对象中的项目，可以使用它们类的索引器、属性和方法：视图状态使用 StateBag 类，会话状态使用 HttpSessionState 类。
- 要从会话状态对象获取数据，通常使用页面的 Load 事件处理程序。要获取或更新对象中的数据，可以使用任何事件处理程序。要更新基于值的数据，可以使用 PreRender 事件处理程序，尽管对于基于引用的数据不需要这样做。
- 虽然 Cookie 通常用于在浏览器之间传递会话状态对象的会话 ID，但你也可以设置无 Cookie 会话跟踪。然后，会话 ID 会编码在页面的 URL 中。第三种选项是：如果浏览器支持 Cookie，则使用 Cookie；如果不支持，则使用 URL。
- 当应用程序启动时，ASP.NET 会创建一个应用程序对象、一个应用程序状态对象和一个缓存对象。这些对象在应用程序在 IIS 上运行期间始终存在，存储在应用程序状态对象和缓存对象中的项目可供应用程序的所有用户使用。
- 应用程序状态对象最适合用于小数据项，但缓存可用于较大的数据项，因为它们不必一直留在服务器内存中直到应用程序结束。相反，缓存项目可以设置过期日期，如果需要内存，服务器可以回收它们。
- 你可以为应用程序创建一个 Global.asax 文件，以便为应用程序和会话事件（如应用程序或会话的启动或结束）创建事件处理程序。
- Cookie 是存储在用户浏览器或用户磁盘上的名称/值对。Web 应用程序可以在 HTTP 响应中向浏览器发送 Cookie。然后，浏览器在其 HTTP 请求中返回 Cookie。
- 会话 Cookie 仅在浏览器会话期间存在。持久 Cookie 保存在用户的磁盘上，并保留到 Cookie 过期。
- URL 编码允许通过在 URL 末尾的查询字符串中附加名称/值对，将数据从应用程序的一个页面传递到另一个页面。

