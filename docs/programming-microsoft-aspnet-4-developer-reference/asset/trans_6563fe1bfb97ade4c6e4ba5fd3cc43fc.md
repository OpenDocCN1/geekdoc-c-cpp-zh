

## 用于对用户进行身份验证的外部应用程序

表单身份验证还支持在同一网站的另一个应用程序中指定登录页面：

```
<forms loginUrl="/anotherApp/login1.aspx" />
```

要使此功能正常工作，两个应用程序必须配置相同的机器密钥。如果应用程序使用的是基于 Cookie 的身份验证票据，则无需进行任何额外工作。身份验证票据将存储在 Cookie 中并发送回原始应用程序。

如果使用无 Cookie 身份验证，则需要进行一些额外工作，以便外部应用程序可以代表我们进行身份验证。您需要在两个应用程序的 web.config 文件中的 <forms> 元素中设置 enableCrossAppRedirects 属性。

```
<forms ... enableCrossAppRedirects="true" />
```

身份验证成功后，将生成票据并将其附加到查询字符串参数中，以便将其封送回原始应用程序。

如果缺少 enableCrossAppRedirects 属性且使用无 Cookie 身份验证，则外部应用程序将引发异常。

> 注意 要在实际中测试此功能，请确保两个应用程序的 web.config 文件中的 <machineKey> 部分包含相同的值。它们需要是显式密钥，而不仅仅是 AutoGenerate 命令。

## 表单身份验证和安全套接字

设法窃取有效身份验证票据的黑客可以在票据有效期内发起重放攻击。为降低重放攻击的风险，您可以通过安全套接字进行身份验证。使用安全套接字还可以消除 Firesheep（http://en.wikipedia.org/wiki/Firesheep）等应用程序所带来的威胁，这些应用程序可以嗅探未加密的 Cookie。

这意味着，首先，您必须将登录页面部署在支持 HTTPS 的服务器上；其次，需要在 <forms> 节中将 requireSSL 属性设置为 true。此设置会导致 ASP.NET 应用程序在正在创建的 HTTP Cookie 上启用 Secure 属性。设置 Secure 属性后，合规的浏览器仅会在受 SSL 保护的资源上发送包含票据的 Cookie。这样一来，您仍然可以使用广泛的 Cookie 范围（例如整个应用程序 /），同时为传输中的票据提供合理的安全级别。

如果您不想使用 SSL 来保护票据，为缓解重放攻击风险所能做的最好事情是，将身份验证票据的最短生存期设置为对应用程序而言合理的值。即使票据被截获，攻击者能够利用它做坏事的时间也所剩无几。

关于 SSL 的最后一点说明，请考虑以下情况。如果设置了 requireSSL 且用户尝试通过非 SSL 请求登录，则会引发异常。如果设置了 requireSSL 且通过非 SSL 请求提供身份验证 Cookie（可能是被盗的 Cookie），则不会引发异常；但是，Cookie 会被清除，并通过浏览器显示常规登录页面。

请注意，如果无 Cookie 身份验证中发生同样的情况，则不会进行协议检查，请求将被提供给用户……或者攻击者。

## 一般安全问题

从功能角度来看，表单身份验证是 Web 和 ASP.NET 应用程序最合适的身份验证方法。但是，有几个一般性安全问题不容忽视。

首先，表单身份验证凭据以明文形式从客户端发送。可以使用 SSL 保护通信，但归根结底，表单身份验证与 IIS 基本身份验证一样脆弱。

如前所述，只要身份验证 Cookie 仍然有效，被盗的身份验证 Cookie 就可用于策划重放攻击。可以通过缩短票据的生存期来部分降低此风险。如果使用 Cookie 身份验证，则要求对 Cookie 传输使用 SSL 连接可以解决此问题；但如果采用无 Cookie 方案，则无法解决。

最后，表单身份验证基于应用程序代码，这既是好消息也是坏消息。好消息在于，您可以完全控制一切。坏消息在于，代码中留下的任何漏洞都会打开安全漏洞。降低因代码不正确而导致的漏洞风险的一种方法是使用成员资格 API。

## 创建自定义主体

HttpContext 对象上的 User 属性为 IPrincipal 类型——这是所有主体对象必须满足的公共协定。大多数情况下，User 属性背后的实际类型是 GenericPrincipal。如果在应用程序级别启用了角色管理，则类型为 RolePrincipal。（我们稍后将介绍角色管理。）

常见的主体类当然很有用，但在大多数应用程序中可能过于通用。在实际场景中，您有时需要向安全上下文添加一些自定义信息，以便在对用户进行身份验证后，您了解的关于他的信息远不止用户名和角色。让我们看看如何调整身份验证过程来创建自定义 Cookie，然后如何检索该信息并将其打包到自定义主体对象中。

在负责验证凭据的事件处理程序中，添加以下代码：

```
var customInfo = "some=value";
var ticket = new FormsAuthenticationTicket(
    4, // Version number
    userName, // Username
    DateTime.Now, // Issue date
    DateTime.Now.AddMinutes(30), // Expiration date
    createPersistentCookie, // Is it persistent?
    customInfo // User data
);
var encTicket = FormsAuthentication.Encrypt(ticket);
// Store the ticket into a cookie
var cookie = FormsAuthentication.GetAuthCookie(
    FormsAuthentication.FormsCookieName,
    createPersistentCookie);
cookie.Value = encTicket;
// Append the cookie to the response and redirect
HttpContext.Current.Response.Cookies.Add(cookie);
HttpContext.Current.Response.Redirect(FormsAuthentication.DefaultUrl);
```

您会创建自己的票据并在其中填充一些自定义数据。为此，您必须获取 FormsAuthenticationTicket 类的自己的实例。接下来，您会加密票据并将其写入名为身份验证 Cookie 的默认名称的 Cookie 中。前面的代码替换了以下调用，这是默认情况下会发生的情况：

```
FormsAuthentication.SetAuthCookie(userName, createPersistentCookie);
```

下一步是检索存储在身份验证 Cookie 中的自定义信息。您可以在 global.asax 的身份验证步骤中执行此操作，如下所示：

```
protected void Application_PostAuthenticateRequest()
{
    // Collect current security information
    var principal = HttpContext.Current.User as GenericPrincipal;
    if (principal == null)
        return;
    var identity = principal.Identity as FormsIdentity;
    if (identity == null)
        return;

    // Extract user data in the authentication ticket
    var customInfo = identity.Ticket.UserData;
    var tokens = customInfo.Split('|');

    // Build a richer principal object
    var myPrincipal = new MyPrincipal(identity, roles)
    {
        CurrentTime = tokens[0],
        Number = tokens[1]
    };
    // Store the new principal in the HttpContext
    HttpContext.Current.User = myPrincipal;
}
```

完成所有这些操作后，您现在可以将 `HttpContext.User` 对象转换为您的主体类型（示例中的 `MyPrincipal`），并在任何页面中使用其他属性。`MyPrincipal` 是一个继承自 `GenericPrincipal` 的普通类：

```
public class MyPrincipal : GenericPrincipal
{
    public MyPrincipal(IIdentity identity, String[] roles) :
        base(identity, roles)
    {
    }

    // Extra properties
    public String CurrentTime { get; set; }
    public String Number { get; set; }
}
```

## 成员资格和角色管理 API

成员资格 API 提供了一组类，用于管理用户和角色。与 FormsAuthentication 类配合使用，Membership 和 Roles 类为 ASP.NET 开发者构成了一套完整的安全工具包。Membership 类提供用于管理用户帐户的方法——例如添加或删除新用户以及编辑任何关联的用户信息（如电子邮件地址和密码）。Roles 类创建并管理用户与角色之间的关联。

“管理用户帐户”这一表达式究竟是什么意思？简单来说，它表明 Membership 类知道如何创建新用户或更改其密码。如何创建用户？通常，您会向某种数据存储中添加一条新记录。如果是这样，谁负责决定使用哪个数据存储以及如何实际写入新用户信息？这些任务代表了成员资格 API 旨在提供的核心功能。

成员资格 API 不会将您绑定到固定的数据存储和数据方案。恰恰相反，我认为。它让您可以自由选择任何想要的数据存储和方案，但它会将您绑定到一个固定的 API，通过该 API 来管理用户和角色。成员资格 API 基于提供程序模型，并将 API 本身定义的所有功能的实现委托给所选的提供程序。提供程序组件仅受约束，需要实现一个协定的接口。

