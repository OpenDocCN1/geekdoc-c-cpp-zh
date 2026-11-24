

## 成员类

围绕 Membership 静态类，成员 API 屏蔽了凭据和其他用户信息的检索和比较细节。Membership 类包含一些方法，可用于为每个已连接用户获取唯一标识。这些信息也可用于其他 ASP.NET 服务，包括基于角色的功能启用和个性化。

该类的成员中包括用于创建、更新和删除用户的方法，但不包括用于管理角色和以编程方式设置用户可执行和禁止操作的方法。为此，您需要参考 Roles 类，我们将在后面介绍。

Membership 类默认使用一个提供程序，该提供程序以预定义格式将用户信息存储在 SQL Express 数据库中。如果您想使用自定义数据存储（例如个人数据库），可以创建自己的提供程序并直接接入。

## 成员类的编程接口

表 19-8 列出了 Membership 类公开的属性。

| Property | Description |
|---|---|
| ApplicationName | 用于标识应用程序的字符串。默认为应用程序的根路径。 |
| EnablePasswordReset | 如果提供程序支持密码重置，则返回 true。 |
| EnablePasswordRetrieval | 如果提供程序支持密码检索，则返回 true。 |
| MaxInvalidPasswordAttempts | 返回在用户被锁定之前允许的最大无效密码尝试次数。 |
| MinRequiredNonAlphanumericCharacters | 返回密码中所需的标点字符的最小数量。 |
| MinRequiredPasswordLength | 返回密码所需的最小长度。 |
| PasswordAttemptWindow | 返回在用户被锁定之前允许最大数量的无效密码尝试的分钟数。 |
| PasswordStrengthRegularExpression | 返回密码必须符合的正则表达式。 |
| Provider | 返回当前使用的提供程序的实例。 |
| Providers | 返回所有已注册提供程序的集合。 |
| RequiresQuestionAndAnswer | 如果提供程序在检索或重置密码时需要密码问题/答案，则返回 true。 |
| UsersOnlineTimeWindow | 用户被视为在线的最后活动后的分钟数。 |

Provider 属性返回当前正在使用的成员提供程序的引用。如您稍后将看到，提供程序在配置文件中选择。ASP.NET 自带几个预定义提供程序，用于针对 SQL Server Express 中的 MDF 文件和 Active Directory。然而，来自 Microsoft 和第三方供应商的更多成员提供程序正在开发中，或者您甚至可以派生出自己的提供程序。您可以通过 Providers 集合获取给定应用程序的已安装提供程序列表。

所有属性都是静态且只读的。它们都共享一个相当简单的实现。每个属性只是访问当前提供程序上的相应成员，如下所示：

```
public static int PasswordAttemptWindow
{
    get
    {
        Membership.Initialize();
        return Membership.Provider.PasswordAttemptWindow;
    }
}
```

顾名思义，Initialize 方法确保 Membership 类的内部结构已正确初始化，并且存在对提供程序的引用。

该类支持相当高级的功能，例如估计当前正在使用该应用程序的用户数量。它使用分配给 UsersOnlineTimeWindow 属性的值来确定此数量。如果用户在之前的时间窗口内与应用程序进行过交互，则被视为在线。UsersOnlineTimeWindow 属性的默认值为 15 分钟。15 分钟无活动后，用户被视为离线。

表 19-9 详细介绍了 Membership 类支持的方法。此列表澄清了该类完成的任务。

表 19-9 成员类的方法

| Member | Description |
| :--- | :--- |
| CreateUser | 创建新用户，如果用户已存在则失败。该方法返回一个 MembershipUser 对象，表示有关用户的任何可用信息。 |
| DeleteUser | 删除指定名称对应的用户。 |
| FindUsersByEmail | 返回电子邮件地址与指定电子邮件对应的 MembershipUser 对象集合。 |
| FindUsersByName | 返回用户名与指定用户名匹配的 MembershipUser 对象集合。 |
| GeneratePassword | 生成指定长度的随机密码。 |
| GetAllUsers | 返回所有用户的集合。 |
| GetNumberOfUsersOnline | 返回当前在线的用户总数。 |
| GetUser | 检索与当前用户或指定用户关联的 MembershipUser 对象。 |
| GetUserNameByEmail | 获取与指定电子邮件对应的用户名。如果多个用户共享相同的电子邮件，则检索第一个。 |
| UpdateUser | 接受一个 MembershipUser 对象并更新存储的用户信息。 |
| ValidateUser | 使用提供的凭据对用户进行身份验证。 |

## 设置成员支持

要基于成员 API 构建身份验证层，首先需要选择默认提供程序并建立数据存储。在最简单的情况下，您可以继续使用默认预定义提供程序，该提供程序将用户信息保存在 SQL Server Express 的本地 MDF 文件中。

Microsoft Visual Studio 中的 Web 站点管理工具 (WSAT) 为创建和管理应用程序的注册用户提供了用户界面。图 19-4 展示了用户界面的概览。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_831_0.png)

图 19-4 配置成员数据模型。

要添加新用户或编辑现有用户的属性，请使用图中显示的链接。编辑新用户属性时，请使用图 19-5 中的页面。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_832_0.png)

图 19-5 通过 WSAT 工具选择要编辑或删除的用户。

## 验证用户

到此，我们已准备好编写使用成员 API 的一些代码。让我们从最常见的操作开始——身份验证凭据。使用成员子系统的功能，您可以重写之前看到的登录页中的代码，以如下方式对用户进行身份验证：

```
void LogonUser(Object sender, EventArgs e)
{
    var user = userName.Text;
    var pswd = password.Text;

    if (Membership.ValidateUser(user, pswd))
        FormsAuthentication.RedirectFromLoginPage(user, false);
    else
        errorMsg.Text = "Sorry, yours seems not to be a valid account.";
}
```

此代码与不使用提供程序时编写的代码差别不大，但有一个重大区别：即使用内置的 ValidateUser 函数。以下是此方法在 system.web 程序集中的实现伪代码：

```
public static Boolean ValidateUser(String username, String password)
{
    return Membership.Provider.ValidateUser(username, password);
}
```

如您所见，执行身份验证的所有核心功能都位于提供程序中。不错的是，提供程序的名称写在 web.config 文件中，可以在不触及应用程序源代码的情况下进行更改。总体架构如图 19-6 所示。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_833_0.png)

图 19-6 使用提供程序模型的成员。

## 管理用户和密码

Membership 类提供易于使用的方法来创建和管理用户数据。例如，要以编程方式创建新用户，只需调用 CreateUser 方法：

```
Membership.CreateUser(userName, pwd);
```

要删除用户，请调用 DeleteUser 方法：

```
Membership.DeleteUser(userName);
```

您也可以同样轻松地使用 GetUser 方法获取特定用户的信息。该方法接受用户名并返回一个 MembershipUser 对象：

```
var user = Membership.GetUser("Dino");
```

