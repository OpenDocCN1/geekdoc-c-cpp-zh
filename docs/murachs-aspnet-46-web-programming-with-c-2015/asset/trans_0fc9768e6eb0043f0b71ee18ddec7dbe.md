

## RoleManager 类的一些属性和方法

| 属性/方法 | 描述 |
|---|---|
| Roles | 返回应用程序角色的 IQueryable。 |
| Create(role) | 创建角色并返回 IdentityResult 对象。 |
| Update(role) | 更新角色并返回 IdentityResult 对象。 |
| Delete(role) | 删除角色并返回 IdentityResult 对象。 |

## UserManager 类的一些属性和方法

| 属性/方法 | 描述 |
|---|---|
| Users | 返回应用程序用户的 IQueryable。 |
| Create(user) | 创建用户并返回 IdentityResult 对象。 |
| Update(user) | 更新用户并返回 IdentityResult 对象。 |
| Delete(user) | 删除用户并返回 IdentityResult 对象。 |
| IsInRole(userID, role) | 返回一个布尔值，指示用户是否在指定角色中。 |
| AddToRole(userID, role) | 将用户添加到指定角色并返回 IdentityResult 对象。 |
| RemoveFromRole(userID, role) | 将用户从指定角色中移除并返回 IdentityResult 对象。 |

## IdentityResult 类的两个属性

| 属性 | 描述 |
|---|---|
| Succeeded | 指示操作是否成功的布尔值。 |
| Errors | 包含错误消息的字符串 IEnumerable 集合。 |

## 创建新角色的代码

```csharp
ApplicationRoleManager roleMgr =
    Context.GetOwinContext().Get<ApplicationRoleManager>();
IdentityRole role = new IdentityRole();
role.Name = "Admin";
IdentityResult result = roleMgr.Create(role);
if (result.Succeeded) { ... }
```

## 创建新用户的代码

```csharp
ApplicationUserManager userMgr =
    Context.GetOwinContext().GetUserManager<ApplicationUserManager>();
ApplicationUser user = new ApplicationUser();
user.UserName = "anne@murach.com";
IdentityResult result = userMgr.Create(user);
if (result.Succeeded) { ... }
```

## 将新用户与新角色关联的代码

```csharp
if (!userMgr.IsInRole(user.Id, role.Name))
    userMgr.AddToRole(user.Id, role.Name);
```

## 用户维护应用程序

本主题介绍了我们将称之为用户维护应用程序的万圣节商店应用程序的一部分。该应用程序使用 Web Forms 模板的默认身份验证系统，但对其进行了自定义，以便可以使用角色。它还将某些页面的访问权限限制为已创建帐户并登录的用户，并将其他页面的访问权限限制为与管理员角色关联的经过身份验证的用户。

## 用户界面

图 20-13 展示了用户维护应用程序的两个页面。启动用户维护应用程序时，将显示主页。该页面上的三个链接允许用户订购产品、编辑其帐户或维护应用程序的用户和角色。所有用户无需身份验证即可访问订购页面。

相比之下，用户必须经过身份验证才能访问单击“编辑我的帐户”链接时显示的 ManageAccount 页面。当用户单击此链接时，系统会通过检查浏览器是否有有效的身份验证 Cookie 来尝试对用户进行身份验证。如果找到 Cookie，则用户将自动通过身份验证并允许访问 ManageAccount 页面。如果没有，用户将被重定向到登录页面。一旦用户提供有效的用户名和密码，浏览器将被重定向到 ManageAccount 页面。

用户还必须经过身份验证才能访问单击“维护用户和角色”链接时显示的维护页面。此外，用户必须与管理员角色关联。如果用户单击此链接时未找到身份验证 Cookie，则将显示登录页面，用户必须输入具有管理员权限的用户的用户名和密码。然后，浏览器将被重定向到维护页面。

从维护页面，用户可以编辑和删除现有用户和角色，并插入新用户和角色。要处理现有用户，用户单击第一个 GridView 控件中的“选择”按钮，以在第一个 DetailsView 控件中显示该用户的电子邮件地址。然后，用户可以使用 DetailsView 控件编辑或删除所选用户。或者，用户可以单击 DetailsView 控件中的“新建”按钮以插入新用户。

用户可以以同样的方式使用第二个 GridView 和 DetailsView 控件来处理角色。用户还可以使用下拉列表、列表框和按钮将一个或多个角色与用户关联。为此，用户从下拉列表中选择一个用户，从列表框中选择一个或多个角色，然后单击“添加角色”按钮。然后，用户将被添加到任何选定的角色中，并从任何未选定的角色中移除。

## 用户维护应用程序的主页和维护页面

![](img/5cb033197cf93d63092d2de16fc45438_760_0.png)

## 描述

- 用户维护应用程序使用 Web.config 文件将网站的某些部分限制为经过身份验证的用户或与管理员角色关联的用户。
- 主页包含三个链接。第一个链接允许所有用户访问订购页面。第二个链接允许经过身份验证的用户访问“管理帐户”页面。第三个链接允许管理员角色中的经过身份验证的用户访问维护页面。
- 如果用户单击第二个或第三个链接，且浏览器不包含对用户进行身份验证的 Cookie，则将显示登录页面。
- 维护页面允许管理员角色中的用户插入、编辑和删除用户和角色。它还允许管理员用户选择一个用户，并将其与一个或多个角色关联。

图 20-13 用户维护应用程序的用户界面

## Web.config 文件

用户维护应用程序有三个 Web.config 文件，其中两个由 Web Forms 模板默认添加。图 20-14 在目录结构中显示了这些 Web.config 文件，以及每个文件的内容。

根目录和 Account 目录中的 Web.config 文件是默认添加的文件。虽然根目录中的文件不包含授权元素，但它确实包含身份验证元素。该元素由旧的成员资格系统使用，其 mode 属性默认设置为“None”。这意味着该应用程序不会使用旧成员资格系统的基于表单的身份验证。

Account 目录中的 Web.config 文件包含一个 location 元素，该元素指示随后的访问规则适用于此目录中的 Manage.aspx 文件。然后，location 元素内的 authorization 元素包含一条拒绝未经身份验证的用户访问的访问规则。这意味着只有登录的用户才能访问您在图 20-8 中看到的 Manage.aspx 页面。请注意，如果删除了 location 元素，则此访问规则将适用于 Account 目录中的所有页面，而不仅仅是 Manage.aspx 页面。

此图中的第三个 Web.config 文件位于 Maintenance 目录中。此目录和 Web.config 文件是在从 Web Forms 模板启动应用程序后添加的。Web.config 文件包含带有两个访问规则的 authorization 元素。第一条规则允许管理员角色中的用户访问 Maintenance 目录中的所有文件，第二条规则拒绝所有用户访问这些文件。由于访问规则按顺序应用，只有管理员角色中的用户才能访问 Maintenance 目录中的页面。Maintenance 文件夹中的 Default.aspx 页面是您在上一张图中看到的维护页面。

此应用程序的一个有趣问题是，使用 Web Forms 模板时默认不会添加任何角色。因此，要将 Maintenance 目录中文件的访问权限限制为与管理员角色关联的用户，您需要使用维护页面添加管理员角色并将用户与其关联。但是，除非您在管理员角色中，否则无法访问维护页面！

解决此问题的一种方法是一开始不要将 Web.config 文件添加到 Maintenance 文件夹。然后，您可以运行应用程序，注册用户，导航到维护页面，创建管理员角色，并将刚刚添加的用户与管理员角色关联。之后，您可以停止应用程序，然后添加 Web.config 文件。

如果您已将 Web.config 文件添加到 Maintenance 文件夹，可以暂时将该文件中的访问规则从拒绝所有用户（deny users="*"）更改为拒绝未经身份验证的用户（deny users="?"）。然后，您可以注册用户，创建管理员角色，并将用户与管理员角色关联，如上所述。完成后，您可以将 Web.config 文件更改回拒绝所有用户。

解决此问题的另一种方法是使用您将在本章后面了解的 Seed 方法。您可以使用此方法添加用户和角色，并将用户与角色关联。但是目前，此处描述的解决方案已足够。

