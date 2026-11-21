

## 四个常见的应用程序事件

| 事件 | 说明 |
| --- | --- |
| Application_Start | 当任何用户请求应用程序的第一个页面时，会引发此事件。它通常用于初始化应用程序状态项的值。 |
| Application_End | 当应用程序即将终止时，会引发此事件。它可以用于将应用程序状态项的值写入数据库或文件。 |
| Session_Start | 当用户会话开始时，会引发此事件。它可以用于初始化会话状态项、更新应用程序状态项或授权用户访问。 |
| Session_End | 当用户会话即将终止时，会引发此事件。它可以用于释放用户持有的资源或将用户从应用程序注销。仅在使用进程内模式时才会引发。 |

## 在应用程序状态中创建对象的 Global.asax 文件

```
<%@ Application Language="C#" %>
<script runat="server">
    void Application_Start(object sender, EventArgs e)
    {
        // Code that runs on application startup
        Application.Add("HitCount", HalloweenDB.GetHitCount());
    }
    void Application_End(object sender, EventArgs e)
    {
        // Code that runs on application shutdown
        HalloweenDB.UpdateHitCount(Application["HitCount"]);
    }
    void Application_Error(object sender, EventArgs e)
    {
        // Code that runs when an unhandled error occurs
    }
    void Session_Start(object sender, EventArgs e)
    {
        // Code that runs when a new session is started
        Application.Lock();
        int hitCount = Convert.ToInt32(Application["HitCount"]) + 1;
        Application["HitCount"] = hitCount;
        Application.UnLock();
    }
    void Session_End(object sender, EventArgs e)
    {
        // Code that runs when a session ends.
    }
</script>
```

## 说明

- 若要创建 Global.asax 文件，请右键单击应用程序并选择“添加” => “添加新项”。或者，选择“网站” => “添加新项”命令。然后，选择“全局应用程序类”模板。
- Global.asax 文件为应用程序事件提供事件处理程序。事件处理程序在定义代码声明块的 Script 元素中编写。

## 如何使用 Cookie 和 URL 编码

本章前面，您了解到视图状态数据存储在发送到浏览器并从浏览器返回的页面的隐藏字段中。这是在往返之间维护数据的一种方法。另外两种方法是使用 Cookie 和 URL 编码。

## 如何创建 Cookie

Cookie 是存储在客户端计算机上的名称/值对。例如，图 8-9 中第一个 Cookie 的名称为 ASP.NET_SessionId，其值为

```
jaswpu5530hcyx2w3jfa5u55
```

这是 ASP.NET 生成的用于跟踪会话的 Cookie 的典型会话 ID。其他 Cookie 示例是您自己创建的 Cookie 的典型示例。

若要创建 Cookie，请从 HttpCookie 类实例化一个对象。然后，将其包含在服务器发送回浏览器的 HTTP 响应中，用户的浏览器会将 Cookie 存储在其自身内存中，或存储在客户端计算机磁盘上的文本文件中。

存储在浏览器内存中的 Cookie 称为会话 Cookie，因为它仅在该会话期间存在。当浏览器会话结束时，任何会话 Cookie 的内容都会丢失。会话 Cookie 是 ASP.NET 用于跟踪会话 ID 的内容。相比之下，持久性 Cookie 会写入磁盘，因此在浏览器会话结束后仍会保留。不过，无论是会话 Cookie 还是持久性 Cookie，一旦发送到浏览器，就会随每个 HTTP 请求自动返回到服务器。

除了使用 Cookie 存储会话 ID 外，您还可以使用 Cookie 保存标识每个用户的信息，以便用户每次访问您的网站时都不必重新输入该信息。您还可以使用 Cookie 存储信息，以便为用户个性化显示的网页。

使用 Cookie 存储此类信息时，应牢记一些用户可能已在其浏览器中禁用 Cookie。在这种情况下，您无法在用户的计算机上保存 Cookie。不幸的是，ASP.NET 不提供确定用户是否已禁用 Cookie 的方法。因此，如果您在应用程序中使用 Cookie，可能需要通知用户必须启用 Cookie 才能使用该应用程序。

此图还介绍了 HttpCookie 类的一些属性。然后，第一个示例展示了如何创建会话 Cookie。在此示例中，Cookie 的名称和值均在构造函数中指定。由于未设置 Expires 属性，因此将其设置为默认值 0001 年 1 月 1 日凌晨 12:00。由于此值已过期，因此会话结束时会删除该 Cookie。

如果创建 Cookie 时未设置其值，可以使用 Value 属性稍后设置。此外，可以使用 Expires 属性设置持久性 Cookie 的过期日期。此图中的第二个示例对此进行了说明。

## Cookie 示例

```
ASP.NET_SessionId=jswspvu5530hcyx2w3jfa5u55
EMAIL=mary@gtechnknowlsolve.com
user_ID=4993
```

## 创建 Cookie 的两种方式

```
New HttpCookie(name)
New HttpCookie(name, value)
```

## HttpCookie 类的常用属性

| 属性 | 说明 |
| --- | --- |
| Expires | 指示 Cookie 应何时过期的 DateTime 值。 |
| Name | Cookie 的名称。 |
| Secure | 一个布尔值，指示是否仅在使用安全连接时才发送 Cookie。有关安全连接的信息，请参见第 18 章。 |
| Value | 分配给 Cookie 的字符串值。 |

## 创建会话 Cookie 的代码

```
HttpCookie nameCookie = new HttpCookie("UserName", userName);
```

## 创建持久性 Cookie 的代码

```
HttpCookie nameCookie = new HttpCookie("UserName");
nameCookie.Value = userName;
nameCookie.Expires = DateTime.Now.AddDays(1);
```

## 说明

- Cookie 是存储在用户浏览器或用户磁盘上的名称/值对。
- Web 应用程序通过 HTTP 响应将 Cookie 发送到浏览器。然后，每次浏览器向服务器发送 HTTP 请求时，都会附加与该服务器关联的任何 Cookie。
- 默认情况下，ASP.NET 使用 Cookie 存储会话的会话 ID，但您也可以修改并将自己的 Cookie 发送到用户的浏览器。
- 会话 Cookie 保存在浏览器内存中，仅在浏览器会话期间存在。持久性 Cookie 保存在用户的磁盘上，并保留到 Cookie 的过期日期。
- 若要创建 Cookie，请指定其名称或名称和值。若要创建持久性 Cookie，还必须将 Expires 属性设置为希望 Cookie 过期的时间。

## 如何使用 Cookie

创建 Cookie 后，您将使用图 8-10 中显示的 HttpCookieCollection 类的成员来处理它。此类定义了 HttpCookie 对象的集合。例如，要引用 Cookie 集合中的 Cookie，请使用集合的索引器。要将 Cookie 添加到集合中，请使用集合的 Add 方法。

使用 Cookie 的关键是意识到必须处理 HttpCookieCollection 类的两个实例。第一个包含从客户端发送到服务器的 Cookie 集合。您使用 HttpRequest 对象的 Cookies 属性访问此集合。第二个包含将发送回浏览器的 Cookie 集合。您使用 HttpResponse 对象的 Cookies 属性访问此集合。

若要向客户端发送新 Cookie，请创建 Cookie，然后将其添加到 HttpResponse 对象的 Cookie 集合中。此图中的第一个示例对此进行了说明。在此示例中，创建了一个名为 UserName 的 Cookie 并将其添加到 HttpResponse 对象。

第二个示例展示了如何检索从浏览器发送的 Cookie 的值。在此示例中，使用页面的 Request 属性引用 HttpRequest 对象。然后，使用请求对象的 Cookies 集合的索引器获取 Cookie，并使用 Cookie 的 Value 属性获取 Cookie 的值。

此图中的最后一个示例展示了如何删除持久性 Cookie。为此，请创建一个与要删除的 Cookie 同名的 Cookie，并将其 Expires 属性设置为过去的时间。在此示例中，日期设置为当前时间之前的一秒。然后，将 Cookie 添加到 HttpResponse 对象，以便将其发送回浏览器。当浏览器接收到 Cookie 时，它会用新 Cookie 替换现有 Cookie。当客户端系统检测到 Cookie 已过期时，它会将其删除。

