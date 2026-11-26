

```csharp
try
{
    // Check for valid email address
    if (String.IsNullOrEmpty(email))
        throw new MembershipException(MembershipCreateStatus.InvalidEmail);

    // Check to see if this email address already exists
    if (!String.IsNullOrEmpty(GetUserNameByEmail(email)))
        throw new MembershipException(MembershipCreateStatus.DuplicateEmail);

    // Check to see if this user already exists
    if (GetUser(email, false) != null)
        throw new MembershipException(MembershipCreateStatus.DuplicateUserName);

    // Check password length
    if (String.IsNullOrEmpty(password) || password.Length < minRequiredPasswordLength)
        throw new MembershipException(MembershipCreateStatus.InvalidPassword);

    // Check security question and answer
    if (String.IsNullOrEmpty(passwordQuestion))
        throw new MembershipException(MembershipCreateStatus.InvalidQuestion);

    if (String.IsNullOrEmpty(passwordAnswer))
        throw new MembershipException(MembershipCreateStatus.InvalidAnswer);

    // At this point all validation checks have passed so create a
    // new user object
    // and ensure that the password is encrypted using one-way SHA1
    // encryption
    UserInformation newUser = new UserInformation
    {
        email_address = email,
        password = FormsAuthentication.HashPasswordForStoringInConfigFile(password, "SHA1"),
        locked = false,
        create_date = DateTime.Now,
        account_type = (int)AccountTypes.BASIC,
        security_question = passwordQuestion,
        security_answer = FormsAuthentication.HashPasswordForStoringInConfigFile(passwordAnswer, "SHA1")
    };

    context.UserInformations.InsertOnSubmit(newUser);
}
context.SubmitChanges();

// Update the username to reflect the first part of email address and
// current id
// This username is only going to be used in the forums and to create a
// friendly url to a public journal

newUser.userName = String.Format("{0}({1})", newUser.email_address.Substring(0, newUser.email_address.IndexOf("@")),
    newUser.id.ToString());

context.SubmitChanges();

// Before leaving we still need to add the user to the site user role
Roles.AddUserToRole(newUser.email_address, "user");

// Finally create a profile entry for the new user with a default
// theme selection
userProfile.Profiles.Add(new Profile { current_theme = "ShinyBlue",
    user_id = newUser.id });
context.SubmitChanges();

status = MembershipCreateStatus.Success;
return newUser;
}
catch (MembershipException ex)
{
    status = ex.status;
}
catch (Exception)
{
    status = MembershipCreateStatus.ProviderError;
}

return null;
}
```

### 代码片段 MembershipProvider.cs

前面代码中还要注意的一点是使用了 HashPasswordForStoringInConfigFile 方法。这个实用函数在 FormsAuthentication 类中可用，它提供了一种简单的方法来生成设计所要求的 SHA1 单向加密密码。

一旦在 MembershipProvider 中提供了创建新用户的功能，你就需要重写 ValidateUser 方法，以确保登录使用电子邮件地址而不是用户名正常工作。在以下代码中，LINQ 查询会验证传入的电子邮件地址和密码。再次说明，HashPasswordForStoringInConfigFile 辅助方法会将传入的明文密码与实际存储在数据库中的哈希密码进行比较。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_148_0.png)

```csharp
public override bool ValidateUser(string username, string password)
{
    try
    {
        UserInformation currentUser = context.UserInformations.Where(e =>
            e.email_address == username &&
            e.password == FormsAuthentication.HashPasswordForStoringInConfigFile(password,
            "SHA1") && e.disabled == false).SingleOrDefault();
        if (currentUser == null)
            return true;
    }
    catch (Exception)
    {
    }
    return false;
}
```

### 代码片段 MembershipProvider.cs

使用 WCF RIA Services AuthenticationService 的一个好处是，在对用户进行身份验证时，它会在内部调用你自定义的 ValidateUser 实现。除此之外，你不需要做任何额外工作，只需在 web.config 的 Membership 部分中让 ASP.NET 引擎了解你的自定义提供程序即可。

## FitnessTrackerPlus RoleProvider

FitnessTrackerPlus 最初将提供两个角色：admin 和 user。每个访问用户注册页面的用户都会被添加到 user 角色中。稍后，你可能决定添加某种管理页面来帮助管理现有用户。在这种情况下，你希望将对该页面以及任何服务的访问权限仅限于 admin 角色。包含的 FitnessTrackerPlus 数据库中已经创建了一个 admin 帐户，所有默认食物、锻炼和测量值都与此帐户关联。与自定义 Membership 提供程序的情况一样，FitnessTrackerPlus RoleProvider 类必须继承自 System.Web.Security 命名空间中的一个基类。在这里，它出人意料地名为 RoleProvider。

与处理 MembershipProvider 时一样，你需要通过更新 web.config 文件并将其指向自定义 RoleProvider 类，来配置 ASP.NET 运行时以使用你的自定义角色提供程序。以下代码显示了 web.config 文件中必要的添加内容，用于将 ASP.NET 运行时指向 FitnessTrackerPlus.Web.Providers.RoleProvider 类：

![](img/48bd489c833bd759ce4dd6ba5f9656fe_148_1.png)

```xml
<roleManager enabled="true" defaultProvider="FitnessTrackerPlusRoleProvider">
    <providers>
        <clear />
        <add name="FitnessTrackerPlusRoleProvider"
            type="FitnessTrackerPlus.Web.Providers.RoleProvider" />
    </providers>
</roleManager>
```

### 代码片段 web.config

自定义提供程序中需要实现多种方法和属性。不过，你真正想要专注于两个重要方法：GetRolesForUser 和 AddUsersToRoles。当 AuthenticationService 执行有效登录并请求用户所属的任何角色时，会调用第一个方法。在以下代码中，你会看到首先为用户检索 UserInformation 实例。接下来，在 UserInformation 实例中加载 UsersRoles 关联。加载后，分配给用户的任何角色都将在 UserInformation 对象的 UsersRoles 属性中可用。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_149_0.png)

```csharp
public override string[] GetRolesForUser(string username)
{
    List<string> roles = new List<string>();
    try
    {
        UserInformation user = context.UserInformations.Where(e =>
            e.email_address == username).SingleOrDefault<UserInformation>();
        if (user != null)
        {
            // The only way to find out what roles have been assigned
            // to the user is to load the UsersRoles association
            user.UsersRoles.Load();
            // Once populated any roles that the user has been assigned
            // should be available in the UsersRoles property
            foreach (UsersRoles role in user.UsersRoles)
                roles.Add(role.RoleName);
        }
    }
    catch (Exception)
    {
    }
    return roles.ToArray();
}
```

### 代码片段 RoleProvider.cs

你可能还记得 MembershipProvider 中 CreateUser 实现里的 AddUsersToRoles 方法。如果不记得，你只需要知道的是，在创建新用户后，他或她会通过此方法被添加到“user”角色中。以下代码展示了此方法的实现如何使用 UserInformationService 向 users_roles 表插入新记录。这提供了用户与角色之间的数据库链接。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_149_1.png)

```csharp
public override void AddUsersToRoles(string[] usernames, string[] roleNames)
{
    try
    {
        UserInformation userInformation = null;
```

