

实现 IIdentity 接口的类。通过此接口，您可以访问用户的名称、有关用户是否经过身份验证的信息以及身份验证类型。

主体是一个包含用户身份及用户所属角色的对象。接口 IPrincipal 定义了属性 Identity（返回一个 IIdentity 对象）和方法 IsInRole，用于验证用户是否是特定角色的成员。角色是拥有相同安全权限的用户集合，也是用户管理的单位。角色可以是 Windows 组，也可以是您定义的字符串集合。

.NET 提供的主体类有 WindowsPrincipal 和 GenericPrincipal。您也可以创建实现 IPrincipal 接口的自定义主体类。

在以下示例中，您将创建一个控制台应用程序，用于访问应用程序中的主体，进而使您能够访问底层 Windows 帐户。您需要导入 System.Security.Principal 和 System.Threading 命名空间。首先，必须指定 .NET 应自动使用底层 Windows 帐户对主体进行身份验证。出于安全原因，.NET 不会自动填充线程的 CurrentPrincipal 属性，因此必须执行此操作。您可以这样做：

```
using System;
using System.Security.Principal;
using System.Threading;

namespace Wrox.ProCSharp.Security
{
    class Program
    {
        static void Main()
        {
            AppDomain.CurrentDomain.SetPrincipalPolicy(PrincipalPolicy.WindowsPrincipal);
        }
    }
}
```

代码片段 WindowsPrincipalProgram.cs

可以使用 WindowsIdentity.GetCurrent() 访问 Windows 帐户详细信息；但是，当您只打算查看一次主体时，该方法最为合适。如果您要多次访问主体，则设置策略以让当前线程为您提供主体访问权限会更高效。如果使用 SetPrincipalPolicy 方法，则指定当前线程中的主体应持有 WindowsIdentity 对象。所有身份类（例如 WindowsIdentity）都实现 IIdentity 接口。该接口包含三个属性（AuthenticationType、IsAuthenticated 和 Name），供所有派生的身份类实现。

添加代码以从 Thread 对象访问主体的属性：

```
WindowsPrincipal principal =
    (WindowsPrincipal)Thread.CurrentPrincipal;
WindowsIdentity identity = (WindowsIdentity)principal.Identity;
Console.WriteLine("Identity: {0}", identity.Name.ToString());
Console.WriteLine("IsAuthenticated: {0}", identity.IsAuthenticated);
Console.WriteLine("Users: {0}", identity.Users);
Console.WriteLine("principal.IsInRole(WindowsBuiltInRole.User): {0}",
    principal.IsInRole(WindowsBuiltInRole.User));
Console.WriteLine("Administrators? {0}",
    principal.IsInRole(WindowsBuiltInRole.Administrator));
Console.WriteLine("IsAuthenticated: {0}",
    identity.AuthenticationType);
Console.WriteLine("IsAuthenticated: {0}", identity.IsAuthenticated);
Console.WriteLine("Anonymous? {0}", identity.IsAnonymous);
Console.WriteLine("Token: {0}", identity.Token);
}
}
```

此控制台应用程序的输出类似于以下行；输出将根据您的计算机配置以及您登录所用帐户关联的角色而有所不同：

```
IdentityType:System.Security.Principal.WindowsIdentity
Name: faroaquechristian.Principal.WindowsIdentity
'Users': True
'Administrators': False
Authenticated: True
AuthType: NTLM
Anonymous? False
Token: 416
```

能够轻松访问当前用户及其角色的详细信息，这大有裨益。有了这些信息，您可以决定允许或拒绝哪些操作。能够使用角色和 Windows 用户组还带来了额外的好处：可以使用标准用户管理工具进行管理，并且在用户角色发生变化时，通常无需修改代码。以下部分将更详细地介绍角色。

## 角色

基于角色的安全性在涉及资源访问问题的场景中尤其有用。一个主要示例是金融行业，其中员工的角色定义了他们可以访问的信息以及可以执行的操作。

基于角色的安全性也非常适合与 Windows 帐户或自定义用户目录配合使用，以管理对 Web 资源的访问。例如，网站可以在用户注册之前限制对其内容的访问，并且仅在用户是付费订阅者时才提供对特殊内容的访问。从许多方面来看，ASP.NET 使基于角色的安全性更加容易，因为大部分代码都基于服务器。

例如，要实现需要身份验证的 Web 服务，可以使用 Windows 的帐户子系统，并以这种方式编写 Web 方法：在允许访问方法功能之前，确保用户是特定 Windows 用户组的成员。

设想一个依赖于 Windows 帐户的内部网应用程序场景。系统中有一个名为 Manager 的组和一个名为 Assistant 的组；用户根据其在组织中的角色被分配到这些组。假设应用程序包含一个显示员工信息的功能，该信息应仅由 Managers 组中的用户访问。您可以轻松使用代码来检查当前用户是否是 Managers 组的成员，以及是否允许或拒绝其访问。

但是，如果您后来决定重新排列帐户组并引入一个名为 Personnel 的组（该组也可以访问员工详细信息），您将会遇到问题。您需要浏览所有代码并对其进行更新，以包含针对该新组的规则。

更好的解决方案是创建一个名为 ReadEmployeeDetails 之类的权限，并在必要时将其分配给组。如果代码对 ReadEmployeeDetails 权限进行检查，那么更新应用程序以允许 Personnel 组中的用户访问员工详细信息，只需创建该组、将用户放入其中，并分配 ReadEmployeeDetails 权限即可。

## 声明性基于角色的安全性

与代码访问安全性一样，您可以通过调用 IPrincipal 类的 IsInRole() 方法来使用命令式请求实现基于角色的安全性请求（“用户必须在 Administrators 组中”），或者使用特性。您可以使用 [PrincipalPermission] 特性在类或方法级别声明性地指定权限要求：

```
using System;
using System.Security;
using System.Security.Principal;
using System.Security.Permissions;

namespace Wrox.ProCSharp.Security
{
    class Program
    {
        static void Main()
        {
            AppDomain.CurrentDomain.SetPrincipalPolicy(
                PrincipalPolicy.WindowsPrincipal);
            try
            {
                ShowMessage();
            }
            catch (SecurityException exception)
            {
                Console.WriteLine("Security exception caught ({0})", exception.Message);
                Console.WriteLine("*The current principal must be in the local*"
                    + "Users group");
            }
        }

        [PrincipalPermission(SecurityAction.Demand, Role = "BUILTIN\\Users")]
        static void ShowMessage()
        {
            Console.WriteLine("*The current principal is logged in locally *");
            Console.WriteLine("*member of the local Users group*");
        }
    }
}
```

除非在 Windows 本地 Users 组中的用户上下文中执行应用程序，否则 ShowMessage() 方法将引发异常。对于 Web 应用程序，运行 ASP.NET 代码的帐户必须在该组中，尽管在“现实世界”的示例中，您肯定会避免将此帐户添加到 administrators 组！

如果使用本地 Users 组中的帐户运行前面的代码，输出将如下所示：

> 当前主体已在本地登录
> （本地 Users 组的成员）

## 客户端应用程序服务

Visual Studio 使使用以前为 ASP.NET Web 应用程序构建的身份验证服务变得容易。借助此服务，可以将相同的身份验证机制用于 Windows 应用程序和 Web 应用程序。这是一种提供程序模型，主要基于 System.Web.Security 命名空间中的 Membership 和 Roles 类。使用 Membership 类，您可以验证、创建、删除和查找用户；更改密码；以及执行其他与用户相关的操作。使用 Roles 类，您可以创建、删除、查找、获取角色中的用户，以及从角色中添加或删除用户。数据的存储方式取决于提供程序。ActiveDirectoryMembershipProvider 访问 Active Directory 中的用户和角色；SqlMembershipProvider 使用 SQL Server 数据库。在 .NET 4 中，这些提供程序适用于客户端应用程序服务 ClientFormsAuthenticationMembershipProvider 和 ClientWindowsAuthenticationMembershipProvider。

接下来，您将使用客户端应用程序服务配合表单身份验证。为此，首先需要启动应用程序服务器，然后即可从 Windows Forms 或 Windows Presentation Foundation (WPF) 使用此服务。

