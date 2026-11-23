

```csharp
private DataView AttendeeData
{
    get
    {
        return MRBData.Tables["Attendees"].DefaultView;
    }
}
```

```csharp
private DataView EventDetailData
{
    get
    {
        if (EventList != null && EventList.SelectedValue != null)
        {
            return new DataView(MRDataBase.Tables["Events"], "*=" +
            EventList.SelectedValue.ToString(), "", DataViewRowState.CurrentRows);
        }
        else
        {
            return null;
        }
    }
}
```

您还可以删除现有的 EventData 字段和 EventData 属性。

这些属性大多很简单；只有最后一个属性做了一些新的事情。在此示例中，您正在过滤 Events 表中的数据，以获取单个事件——准备在详细信息视图 FormView 控件中显示。

既然您不再使用数据源控件，就需要自己绑定数据。调用页面的 DataBind() 方法可以实现这一点，但您还需要为页面上的各个数据绑定控件设置数据源 DataView 属性。一种好的方法是在 OnDataBinding() 事件处理程序的重写中执行此操作，如下所示：

```csharp
protected override void OnDataBinding(EventArgs e)
{
    roomList.DataSource = RoomData;
    attendeeList.DataSource = AttendeeData;
    EventList.DataSource = EventData;
    FormView1.DataSource = EventDetailData;
    base.OnDataBinding(e);
}
```

在这里，您将 roomList、attendeeList、EventList 和 FormView1 的 DataSource 属性设置为先前定义的属性。接下来，您可以将 DataBind() 调用添加到 Page_Load() 中：

```csharp
void Page_Load(object sender, EventArgs e)
{
    if (this.IsPostBack)
    {
    nameTxt.Text = Context.User.Identity.Name;
    DateTime TrialDate = DateTime.Now;
    calendar1.SelectedDate = GetFreeDate(TrialDate);
    DataBind();
    }
}
```

此外，您必须修改 submitButton_Click() 以使用 Web 服务 AddData() 方法。同样，大部分代码可以保持不变；只需更改数据添加代码：

```csharp
void submitButton_Click(object sender, EventArgs e)
{
    if (Page.IsValid)
    {
    try
    {
        MRBSService.MRBSservice service = new MRBSService.MRBSservice();
        if (service.AddEvent(eventBox.Text, int.Parse(roomList.SelectedValue),
        attendees, calendar.SelectedDate) == 1)
        {
        MRBSData = mail;
        DataBind();
        calendar.SelectedDate =
        GetFreeDate(calendar.SelectedDate.AddDays(1));
        }
    }
    catch
    {
    }
    }
}
```

事实上，您在这里所做的只是大大简化了事情。使用设计良好的 Web 服务时，情况通常如此——您可以忘记大部分内部工作原理，而是专注于用户体验。

这段代码没有太多需要评论的地方。继续使用 queryResult 是一个加分项，锁定应用程序是必不可少的，如前所述。

还需要进行两项最终修改。第一项是 EventList_SelectedIndexChanged()：

```csharp
protected void EventList_SelectedIndexChanged(object sender, EventArgs e)
{
    FormView1.DataSource = EventDetailData;
    EventList.DataSource = EventData;
    EventList.DataBind();
    FormView1.DataBind();
}
```

这只是为了确保事件列表和详细信息视图的数据源得到正确刷新。

您还需要添加一个 EventList_SelectedIndexChanging() 处理程序，该处理程序必须附加到 EventList 控件的 SelectedIndexChanging 事件：

```csharp
protected void EventList_SelectedIndexChanging(object sender,
ListViewSelectEventArgs e)
{
    EventList.SelectedIndex = e.NewSelectedIndex;
}
```

如果不添加此处理程序，代码将失败，因为您所做的更改需要为此事件提供处理程序。

PCSDemoSite2 网站中的会议室预订系统应与 PCSDemoSite 中的系统外观和功能完全相同，但性能要好得多。您也可以非常轻松地将同一 Web 服务用于其他应用程序——例如，仅在页面上显示事件，或者如果添加更多方法，甚至可以编辑事件、与会者姓名和房间。这样做不会破坏 PCSDemoSite2，因为它只是简单地忽略任何新创建的方法。但是，您需要引入某种触发机制来更新事件列表中缓存的数据，因为在其他地方修改这些数据会导致数据过时。

## 使用 SOAP 标头交换数据

本章最后要探讨的一个主题是使用 SOAP 标头交换信息，而不是将信息包含在方法参数中。涵盖此主题的原因是，这是一个非常适合用于维护用户登录的系统。本节不会详细介绍如何为 SSL 连接设置服务器，或可以使用 IIS 配置的各种身份验证方法，因为这些不影响您需要实现此行为的 Web 服务代码。

假设您有一个包含简单身份验证方法的服务，其签名如下：

```
AuthenticationToken AuthenticateUser(string userName, string password);
```

其中 AuthenticationToken 是您定义的一种类型，用户可以在后续方法调用中使用它，例如：

```
void DoSomething(AuthenticationToken token, OtherParamType param);
```

登录后，用户可以使用从 AuthenticateUser() 接收的令牌访问其他方法。这种技术在安全 Web 系统中很典型，尽管它通常以更复杂的方式实现。

您可以通过使用 SOAP 标头交换令牌（或任何其他数据）来进一步简化此过程。您可以限制方法，使其仅在方法调用中包含指定的 SOAP 标头时才被调用。这将它们的结构简化为如下所示：

```
void doSomething(OtherParamType param);
```

这里的优势在于，在客户端上设置标头后，它会持续存在。经过初始设置后，您可以在所有后续 Web 方法调用中忽略身份验证令牌。

要查看此操作，请在目录 C:\ProCSharp\Chapter55 中创建一个名为 PCSWebService3 的新 Web 服务项目，并在 App_Code 目录中添加一个名为 AuthenticationToken 的新类，如下所示：

```csharp
using System;
using System.Web.Services.Protocols;
public class AuthenticationToken : SoapHeader
{
    public Guid InnerToken;
}
```

代码片段 PCSWebService3\App_Code\AuthenticationToken.cs

您将使用 GUID 来标识令牌，这是一种常见的做法，因为您可以确保它是唯一的。

要声明 Web 服务可以具有自定义 SOAP 标头，只需将新类型的公共成员添加到服务类中：

```csharp
public class Service : System.Web.Services.WebService
{
    public AuthenticationToken AuthenticationTokenHeader;
}
```

代码片段 PCSWebService3\App_Code\Service.cs

您还需要使用 System.Web.Services.Protocols.SoapHeaderAttribute 特性来标记那些需要额外 SOAP 标头才能工作的 Web 方法。但是，在添加此类方法之前，您可以添加一个非常简单的 Login() 方法，客户端可以使用它来获取身份验证令牌：

```csharp
[WebMethod(true)]
public Guid Login(string userName, string password)
{
    if ((userName == "Karl") && (password == "Cheese"))
    {
        Guid currentUser = Guid.NewGuid();
        Session["currentUser"] = currentUser;
        return currentUser;
    }
    else
    {
        Session["currentUser"] = null;
        return Guid.Empty;
    }
}
```

如果使用了正确的用户名和密码，则会生成一个新的 Guid 对象，将其存储在会话级变量中，并返回给用户。如果身份验证失败，则会返回并存储在会话级别的空 Guid 实例。true 参数为此 Web 方法启用会话状态，因为 Web 服务中默认禁用会话状态，并且此功能需要会话状态。

接下来，您有一个接受标头的方法，如 SoapHeaderAttribute 特性所指定：

```csharp
[WebMethod(true)]
[SoapHeaderAttribute("AuthenticationTokenHeader",
Direction = SoapHeaderDirection.In)]
public string DoSomething()
{
    if (Session["currentUser"] != null &&
    AuthenticationTokenHeader != null &&
    AuthenticationTokenHeader.InnerToken
    == (Guid)Session["currentUser"])
    {
    return "Authentication OK.";
    }
    else
    return "Authentication failed.";
}
```

这将返回两个字符串之一，具体取决于 AuthenticationTokenHeader 标头是否存在、是否不是空 Guid，以及是否与存储在 Session["currentUser"] 中的令牌匹配（如果此会话变量存在）。

接下来，您必须创建一个快速客户端来测试此服务。向解决方案中添加一个名为 PCSWebClient2 的新空 Web 站点，其中包含带有以下简单用户界面代码的 Default.aspx 页面：

```
<form id="form1" runat="server">
<div>
 User Name:
 <asp:TextBox Runat="server" ID="UserNameBox" /><br />
 Password:
 <asp:TextBox Runat="server" ID="passwordBox" /><br />
 <asp:Button Runat="server" ID="loginButton" Text="Log In" /><br />
 <asp:Label Runat="server" ID="tokenLabel" /><br />
 <asp:Button Runat="server" ID="invokeButton"
 Text="Invoke DoSomething()" /><br />
 <asp:Label Runat="server" ID="resultLabel" /><br />
</div>
</form>
```

将 PCSWebServices3 服务添加为 Web 引用（因为 Web 服务是解决方案的本地服务，您可以单击“此解决方案中的 Web 服务”链接快速获取引用），名称为 authenticateService，并将以下 using 语句添加到 Default.aspx.cs：

```csharp
using System.Net;
using authenticateService;
```

您需要使用 System.Net 命名空间，因为它包含 CookieContainer 类。这用于存储对 Cookie 的引用，如果您使用的是使用会话状态的 Web 服务，则需要它。这是因为您需要某种方式，让 Web 服务能够在客户端的多次调用中检索正确的会话状态，而服务的代理在每次回发时都会重新创建。通过检索 Web 服务用于存储会话状态的 Cookie，在 Web 服务调用之间存储它，然后使用

