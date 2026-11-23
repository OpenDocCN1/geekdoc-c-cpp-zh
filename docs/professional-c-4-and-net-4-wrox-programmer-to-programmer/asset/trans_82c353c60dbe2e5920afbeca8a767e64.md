

## 应用程序服务

要使用客户端应用程序服务，可以创建一个提供应用程序服务的 ASP.NET Web 服务项目。

使用该项目时需要成员提供程序。可以使用现有的提供程序，也可以轻松创建自定义提供程序。此处的示例代码定义了类 SampleMembershipProvider，它派生自基类 MembershipProvider。MembershipProvider 在程序集 System.Web.dll 的命名空间 System.Web.Security 中定义。必须重写 MembershipProvider 中定义的所有抽象方法，例如 ValidateUser。所有其他方法可以抛出 NotSupportedException，如属性 ApplicationName 所示。此处的示例代码使用包含用户名和密码的 Dictionary<string, string>。当然，可以将其更改为自己的实现，例如从数据库读取用户名和密码。

```csharp
using System;
using System.Collections.Generic;
using System.Collections.Specialized;
using System.Web.Security;

namespace Wrox.ProCSharp.Security
{
    public class SampleMembershipProvider: MembershipProvider
    {
        private Dictionary<string, string> users = new Dictionary<string, string>();
        internal static string ManagerUserName = "Manager".ToLowerInvariant();
        internal static string EmployeeUserName = "Employee".ToLowerInvariant();

        public override void Initialize(string name, NameValueCollection config)
        {
            users = new Dictionary<string, string>();
            users.Add("ManagerUserName", "secretPa$sWord");
            users.Add("EmployeeUserName", "s0m3Secret");
            base.Initialize(name, config);
        }

        public override string ApplicationName
        {
            get
            {
                throw new NotImplementedException();
            }
            set
            {
                throw new NotImplementedException();
            }
        }

        // override abstract Membership members
        // ...

        public override bool ValidateUser(string username, string password)
        {
            if (users.ContainsKey(username.ToLowerInvariant()))
            {
                return password.Equals(users[username.ToLowerInvariant()]);
            }
            return false;
        }
    }
}
```

要使用角色，还需要实现角色提供程序。类 `SampleRoleProvider` 派生自基类 `RoleProvider` 并实现方法 `GetRolesForUser()` 和 `IsUserInRole()`：

```csharp
using System;
using System.Collections.Specialized;
using System.Web.Security;

namespace Wrox.ProCSharp.Security
{
    public class SampleRoleProvider : RoleProvider
    {
        internal static string ManagerRoleName = "Manager".ToLowerInvariant();
        internal static string EmployeeRoleName = "Employee".ToLowerInvariant();

        public override void Initialize(string name, NameValueCollection config)
        {
            base.Initialize(name, config);
        }

        public override void AddUsersToRoles(string[] usernames,
            string[] roleNames)
        {
            throw new NotImplementedException();
        }

        // override abstract RoleProvider members
        // ...

        public override string[] GetRolesForUser(string username)
        {
            if (string.Compare(username,
                SampleMembershipProvider.ManagerUserName, true) == 0)
            {
                return new string[] { ManagerRoleName };
            }
            else if (string.Compare(username,
                SampleMembershipProvider.EmployeeUserName, true) == 0)
            {
                return new string[] { EmployeeRoleName };
            }
            else
            {
                return new string[0];
            }
        }

        public override bool IsUserInRole(string username, string roleName)
        {
            string[] roles = GetRolesForUser(username);
            foreach (var role in roles)
            {
                if (string.Compare(role, roleName, true) == 0)
                {
                    return true;
                }
            }
            return false;
        }
    }
}
```

必须在 Web.config 文件中配置身份验证服务。在生产系统中，从安全角度来看，为托管应用程序服务的服务器配置 SSL 会很有用。

```xml
<system.web.extensions>
    <scripting>
        <webServices>
            <authenticationService enabled="true" requireSSL="false" />
            <roleService enabled="true" />
        </webServices>
    </scripting>
</system.web.extensions>
```

在 <system.web> 节中，必须配置 membership 和 roleManager 元素以引用实现成员和角色提供程序的类：

```xml
<system.web>
    <membership defaultProvider="SampleMembershipProvider">
        <providers>
            <add name="SampleMembershipProvider"
                 type="Wrox.ProCSharp.Security.SampleMembershipProvider" />
        </providers>
    </membership>
    <roleManager enabled="true" defaultProvider="SampleRoleProvider">
        <providers>
            <add name="SampleRoleProvider"
                 type="Wrox.ProCSharp.Security.SampleRoleProvider" />
        </providers>
    </roleManager>
</system.web>
```

为了调试，可以使用项目属性的 Web 选项卡分配端口号和虚拟路径。示例应用程序使用端口 55555 和虚拟路径 /AppServices。如果使用不同的值，需要相应更改客户端应用程序的配置。

现在可以从客户端应用程序使用应用程序服务了。

## 客户端应用程序

客户端应用程序使用 WPF。Visual Studio 有一个名为 Services 的项目设置，允许使用客户端应用程序服务。在此，可以将窗体身份验证以及身份验证和角色服务的位置设置为先前定义的地址：http://localhost:55555/AppServices。此项目配置所做的全部操作是引用程序集 System.Web 和 System.Web.Extensions，并更改应用程序的配置文件，以配置使用类 ClientAuthenticationMembershipProvider 和 ClientRoleProvider 以及这些提供程序所使用的 Web 服务地址的成员和角色提供程序。

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <system.web>
        <membership defaultProvider="ClientAuthenticationMembershipProvider">
            <providers>
                <add name="ClientAuthenticationMembershipProvider"
                     type="System.Web.ClientServices.Providers.ClientFormsAuthenticationMembershipProvider,
                     System.Web.Extensions, Version=4.0.0.0, Culture=neutral,
                     PublicKeyToken=31bf3856ad364e35"
                     serviceUri="http://localhost:55555/AppServices/Authentication_JSON_AppService.axd" />
            </providers>
        </membership>
        <roleManager defaultProvider="ClientRoleProvider" enabled="true">
            <providers>
                <add name="ClientRoleProvider"
                     type="System.Web.ClientServices.Providers.ClientRoleProvider,
                     System.Web.Extensions, Version=4.0.0.0, Culture=neutral,
                     PublicKeyToken=31bf3856ad364e35"
                     serviceUri="http://localhost:55555/AppServices/Role_JSON_AppService.axd"
                     cacheTimeout="86400" />
            </providers>
        </roleManager>
    </system.web>
</configuration>
```

代码片段 AuthenticationServices/app.config

Windows 应用程序仅使用 Label、TextBox、PasswordBox 和 Button 控件，如图 21-1 所示。内容为“用户已验证”的 Label 仅在登录成功时显示。

![](img/70ec1e507fa16a933b9a183760a019c9_613_0.png)

图 21-1

Button.Click 事件的处理程序调用 Membership 类的 ValidateUser() 方法。由于配置了提供程序 ClientAuthenticationMembershipProvider，该提供程序反过来调用 Web 服务并调用 SampleMembershipProvider 类的 ValidateUser() 方法以验证登录是否成功。如果成功，则使 Label LabelValidatedInfo 可见；否则，会弹出一个消息框：

```csharp
private void OnLogin(object sender, RoutedEventArgs e)
{
    try
    {
        if (Membership.ValidateUser(textUsername.Text,
            textPassword.Password))
        {
            // user validated!
            labelValidatedInfo.Visibility = Visibility.Visible;
        }
        else
        {
            MessageBox.Show("Username or password not valid",
                "Client Authentication Services", MessageBoxButton.OK,
                MessageBoxImage.Warning);
        }
    }
    catch (WebException ex)
    {
        MessageBox.Show(ex.Message, "Client Application Services",
            MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

代码片段 AuthenticationServices/MainWindow.xaml.cs

## 加密

机密数据应受到保护，以便无特权用户无法读取。这既适用于通过网络发送的数据，也适用于存储的数据。可以使用对称或非对称加密密钥加密此类数据。

使用对称密钥时，同一密钥可用于加密和解密。使用非对称加密时，加密和解密使用不同的密钥：一个公钥和一个私钥。Something

