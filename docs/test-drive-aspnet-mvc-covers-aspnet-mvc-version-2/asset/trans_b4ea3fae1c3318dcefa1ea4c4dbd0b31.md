
## Facebook、Google 和 Microsoft Live 身份验证

要求访问您网站的用户创建新用户名和密码，是您常常强迫初次访问者经历的那些烦人步骤之一。幸运的是，一家名为 RPXNow 的软件公司正在为您简化这一过程。它允许您使用用户在 Google、Facebook 和 Microsoft Live 等主要提供商处已有的账户，在您的网站上注册新用户。最棒的是，RPXNow 免费提供此服务，如果您需要，还可获得商业支持。

要开始使用，请从 Google Code 下载开源的 rpxlib 项目。向您的 IoC 容器添加自定义提供程序只需几个简单步骤。很快，您就能让人们使用其 Facebook 账户进行注册。RPXNow 还支持 Google、Microsoft Live、Twitter、Yahoo、MySpaceID、OpenID、AOL、VeriSign 和 myOpenID。

- http://code.google.com/p/rpxlib/wiki/GettingStartedWithMVC

下载 security/ErrorHandlingAndLogging/NHibernateMembershipProvider.cs

```csharp
public class NHibernateMembershipProvider : MembershipProvider
{
    private UserRepository userRepository;

    public NHibernateMembershipProvider()
    {
        userRepository = new UserRepository();
    }

    public NHibernateMembershipProvider(UserRepository userRepository)
    {
        this.userRepository = userRepository;
    }

    public override MembershipUser CreateUser(
        string username, string password,
        string email, string passwordQuestion,
        string passwordAnswer, bool isApproved,
        Object providerUserKey,
        out MembershipCreateStatus status)
    {
        userRepository.Create(username, password, email);
        status = MembershipCreateStatus.Success;
    }
}
//omit rest of the implementation of the class
}
```

由于提供程序在 ASP.NET 生命周期中创建的时间远早于 Castle Windsor 容器存在的时间（第 9.2 节，在 Castle Windsor 中将您的对象视如皇室，第 193 页），我们需要自行添加 UserRepository。这意味着在编写 UserRepository 时，我们无法注入 NHibernate ISession，而是需要为每个方法调用手动从 HttpContext 中获取它。

出于测试目的，我们还支持一个带有 UserRepository 依赖注入的构造函数。提供程序中重写方法的实现委托给 UserRepository。

在实现 CreateUser() 等方法并处理密码等参数时，至关重要的是不要以明文存储此信息。存储密码的最佳方式是使用单向哈希。具体来说，我们将使用 System.Security.Cryptography 中的 SHA-256 算法。如果管理员或潜在入侵者访问您的数据库，该算法可防止他们获知密码。此外，添加所谓的盐值可进一步模糊加密后的密码。盐值是随机信息位，有助于进一步改进加密。例如，如果您对密码 foo 进行哈希处理，将得到 32 字节的数据。通过向密码添加盐值（如 salty），您现在将两个字符串一起哈希，从而得到完全不同的结果。加盐可通过进一步模糊数据库中密码来提高安全性，防止他人窥探。

如果您的应用程序不需要所有提供程序方法，则无需全部实现。但是，必须重写 ValidateUser(string userName, string password)，否则登录将无法工作。

对于 NHibernateRoleProvider，我们将遵循相同的模式，将操作委托给 RoleRepository。

```csharp
public class NHibernateRoleProvider : RoleProvider
{
    private RoleRepository roleRepository;

    public NHibernateRoleProvider()
    {
        roleRepository = new RoleRepository();
    }

    public NHibernateRoleProvider(RoleRepository roleRepository)
    {
        this.roleRepository = roleRepository;
    }

    public override void AddUsersToRoles(
        string[] usernames, string[] roleNames)
    {
        roleRepository.AddUsersToRoles(usernames, roleNames);
    }

    //omit rest of class implementation
}
```

该提供程序管理用户的角色。我们已实现 AddUsersToRoles()，它接受用户和角色列表作为参数。您还需要确保实现 GetRolesForUser(string userName)，以便填充用户的角色。

最后，您需要使用以下代码更改 Web.config 以包含提供程序：

```xml
<system.web>
    <membership defaultProvider="NHibernateMembershipProvider" >
    <providers>
    <clear/>
    <add
        name="NHibernateMembershipProvider"
        type="GetOrganized.Membership.NHibernateMembershipProvider"
        enablePasswordRetrieval="false"
        enablePasswordReset="false" />
    </providers>
</membership>
    <roleManager defaultProvider="NHibernateRoleProvider">
  <providers>
    <clear />
    <add
      name="NHibernateRoleProvider"
      type="GetOrganized.Membership.NHibernateRoleProvider"/>
  </providers>
</roleManager>
</system.web>
```

在第 2 行，我们指定成员身份的默认提供程序为 NHibernateMembershipProvider。定义该提供程序需要添加类的名称和完全限定命名空间。您也可以在此处打开或关闭提供程序的功能。由于我们只实现了最基本的功能，目前将关闭密码重置和检索功能。

在第 12 行，我们以类似方式定义角色提供程序。在两种情况下，我们都从 clear 元素开始，它会移除任何已安装的默认提供程序。

您的应用程序现在摆脱了存储过程，您可以随时开始添加第三方身份验证方案。

因此，您的应用程序现在非常安全。但是，仅仅实现了安全性并不意味着您就不会遇到生产问题。未处理的异常可能会破坏即使是最安全的网站。

## 11.2 使用操作筛选器处理错误

大多数时候，我们会尝试通过用 `try` 和 `catch` 块包围代码来捕获代码中发生的异常。并非所有代码都被这些块包围，因此未处理的异常会传递下去。MVC 提供了一个名为 HandleErrorAttribute 的实用操作筛选器，帮助我们捕获这些未处理的异常。通过捕获未处理的异常，您本质上是在 *处理* 它们，而不让系统用户以原始形式看到它们。当与有效的日志记录技术结合使用时，处理异常可让您在用户报告之前了解生产问题。

以下是将其应用于整个控制器的简单示例：

```csharp
[HandleError]
public class ErrorHandlingController : Controller
{
}
```

应用此操作筛选器将捕获此控制器中抛出的所有未处理异常。当控制器的某个操作抛出未处理异常时，此筛选器会将用户重定向到 /View/Shared/Error.aspx 视图。但是，如果您在控制器的视图文件夹中创建自己的 Error.aspx，则它将使用该文件。这样，您在需要时可以为控制器编写自定义错误页面。

## 使用 MVC 处理自定义 HTTP 错误代码

还有其他错误是 *在 Web 应用程序之外* 生成的。例如，当您尝试访问不存在的页面或资源时，Web 服务器会生成 404 页面未找到错误。默认情况下，IIS 会将您发送到通用的页面未找到页面，但这可能会让用户感到困惑，因为它不符合您网站的样式。自定义处理此类 HTTP 错误的方式与设置有关，我们将使用 [HandleError] 操作筛选器，现在来逐步讲解。

要处理这些错误代码并启用 [HandleError] 操作筛选器，您需要在 Web.config 文件中启用一个设置：

下载 securityHandlingAndLogging/Web.Config

```xml
<system.web>
    <customErrors mode="On" />
</system.web>
```

通过启用自定义日志记录，HandleError 筛选器将开始工作。在修改 Web.config 文件的这一部分时，我们还可以根据 HTTP 状态错误代码将用户定向到特定的网页。

下载 securityHandlingAndLogging/Web.Config

```xml
<customErrors mode="On" defaultRedirect="DefaultErrorPage.html">
    <error statusCode="404" redirect="PageNotFound.html" />
    <error statusCode="500" redirect="InternalError.html" />
</customErrors>
```

例如，此处我们将所有 404 页面未找到错误发送到 Page-NotFound.html 页面。同样，如果请求出现内部服务器错误（即 500 错误），我们将浏览器重定向到 InternalError.html 页面。否则，将显示的默认页面是 DefaultErrorPage.html。有关 HTTP 状态代码的完整列表，请查看 Wikipedia。5

5. http://en.wikipedia.org/wiki/List_of_HTTP_status_codes
