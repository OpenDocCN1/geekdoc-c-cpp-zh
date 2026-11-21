

## 用户特性中的通配符规范

| 通配符 | 说明 |
| :--- | :--- |
| * | 所有用户，无论是否经过身份验证。 |
| ? | 所有未经过身份验证的用户。 |

## 允许所有用户访问的访问规则

```
<allow users="*" />
```

## 仅允许特定角色中的用户访问的访问规则

```
<allow roles="Employees" />
<deny users="*" />
```

## 仅允许经过身份验证的用户访问特定目录中资源的两种方式

## 在根目录中

```
<configuration>
<location path="Maintenance">
<system.web>
<authorization>
<deny users="?" />
</authorization>
</system.web>
</location>
</configuration>
```

## 在 Maintenance 目录中

```
<configuration>
<system.web>
<authorization>
<deny users="?" />
</authorization>
</system.web>
</configuration>
```

## 如何允许特定角色中的用户访问特定页面

```
<configuration>
<location path="Admin.aspx">
<system.web>
<authorization>
<allow roles="admin" />
<deny users="*" />
</authorization>
</system.web>
</location>
</configuration>
```

## 说明

- Web.config 文件中的 authorization 元素允许你编写 allow 和 deny 元素，以控制哪些用户或角色可以访问应用程序。你可以允许用户访问整个应用程序、特定目录中的文件或单个文件。

- 当像 aspx 页面这样的资源加载时，应用程序会遍历应用程序中 Web.config 文件的授权规则，从最接近资源的文件开始，到根目录中的文件结束。一旦找到适用于当前用户的规则，就会应用该规则并停止遍历。

- 要添加新的 Web.config 文件，请显示“添加新项”对话框，选择 Web 配置文件模板，接受默认名称，然后单击“添加”按钮。

## 应用程序如何将对象添加到 OwinContext 对象

App_Start 文件夹中的 Startup.Auth.cs 文件包含一个名为 Startup 的类，该类包含 ConfigureAuth 方法。启动时，根目录中的 Startup.cs 文件会调用此方法，以确保每个请求中某些对象只有一个实例。

图 20-11 显示了 ConfigureAuth 方法中的一些代码，以便你了解其工作原理。在此，前三条语句调用 CreatePerOwinContext 方法，并向其传递静态 Create 方法（如你在图 20-9 中看到的那样）。这些语句由 Web 窗体模板默认生成，用于创建 ApplicationDbContext、ApplicationUserManager 和 ApplicationSignInManager 对象。

需要注意的是，这些 Create 方法在此处并未执行。相反，它们作为回调被发送，以便在构建请求的 OwinContext 对象时稍后执行。然后，这些对象在请求的整个生命周期中存储在 OwinContext 对象中。这就是为什么你可以使用 OwinContext 对象的 Get 方法来获取这些对象，而无需自己实例化它们。请注意，你尚未看到 ApplicationDbContext 类，但它在 Models 文件夹的 IdentityModels.cs 文件中定义，并且扩展了 IdentityDbContext 类。

## 如何修改应用程序以使用角色

要修改应用程序以使用角色，你必须定义一个扩展 RoleManager 类的 ApplicationRoleManager 类。最好在 App_Start 目录的 IdentityConfig.cs 类中编写此类，与 ApplicationUserManager 和 ApplicationSignInManager 类一起。

图 20-11 显示了 ApplicationRoleManager 类的代码。此类包含一个构造函数，该构造函数接受 RoleStore 对象并将其传递给基类构造函数。它还包含一个静态 Create 方法，该方法接受 IdentityFactoryOptions 对象和 OwinContext 对象。在 Create 方法中，该类使用 OwinContext 对象创建一个新的 RoleStore 对象，并将此 RoleStore 对象传递给它返回的新 ApplicationRoleManager 类的构造函数。

编写 ApplicationRoleManager 类后，你需要向 Startup 类的 ConfigureAuth 方法添加一条语句，该语句传递 ApplicationRoleManager 类的 Create 方法。这样，在构建 OwinContext 对象时，也会调用此 Create 方法。

添加此代码后，你可以使用 OwinContext 对象的 Get 方法来检索 ApplicationRoleManager 对象。你可以在本图的最后一个示例中看到其工作原理。

## ConfigureAuth 方法中的部分代码

```
public partial class Startup {
// For more information on configuring authentication, please
// visit http://go.microsoft.com/fwlink/?LinkId=301883
public void ConfigureAuth(IAppBuilder app)
{
    // Configure the db context, user manager and signin manager to
    // use a single instance per request
    app.CreatePerOwinContext(ApplicationDbContext.Create);
    app.CreatePerOwinContext<ApplicationUserManager>(
        ApplicationUserManager.Create);
    app.CreatePerOwinContext<ApplicationSignInManager>(
        ApplicationSignInManager.Create);

    // Configure the role manager to use a single instance per request
    app.CreatePerOwinContext<ApplicationRoleManager>(
        ApplicationRoleManager.Create);
    ...
}
```

## ApplicationRoleManager 类

```
public class ApplicationRoleManager : RoleManager<IdentityRole>
{
    public ApplicationRoleManager(IRoleStore<IdentityRole, string> store)
        : base(store) {}

    public static ApplicationRoleManager Create(
        IdentityFactoryOptions<ApplicationRoleManager> options,
        IOwinContext context)
    {
        var roleStore = new RoleStore<IdentityRole>(
            context.Get<ApplicationDbContext>());
        return new ApplicationRoleManager(roleStore);
    }
}
```

## 获取 ApplicationRoleManager 对象的代码

```
ApplicationRoleManager roleMgr =
    Context.GetOwinContext().Get<ApplicationRoleManager>();
```

## 说明

- Web 窗体模板默认创建 ApplicationDbContext、ApplicationUserManager 和 ApplicationSignInManager 对象，并将它们的单个实例添加到当前请求的 OwinContext 对象中。你也可以添加代码来创建用于处理角色的对象。

- 若要在 Web 窗体模板中使用角色，请在 IdentityConfig.cs 文件中创建扩展 RoleManager 类的新 ApplicationRoleManager 类。然后，在 Startup.Auth.cs 文件的 ConfigureAuth 方法中添加一条语句，将 ApplicationRoleManager 类的实例添加到 OwinContext 对象中。

## 如何处理用户和角色

Web 窗体模板生成的 ApplicationUserManager 类扩展了 UserManager 类。同样，你刚才看到的 ApplicationRoleManager 类扩展了 RoleManager 类。现在你将学习如何使用这些类的属性和方法来处理应用程序中的用户和角色。

图 20-12 介绍了 RoleManager 和 UserManager 类提供的一些属性和方法。此处介绍的所有属性和方法都将由你接下来看到的用户维护应用程序使用。请注意，此处和该应用程序中显示的代码假设你已按前一图所示修改应用程序以使用角色。

如你在此图的前两个表中所见，RoleManager 类包含用于创建、更新和删除角色的方法。同样，UserManager 类包含用于创建、更新和删除用户的方法。所有这些方法都返回 IdentityResult 对象，该对象具有本图第三个表中显示的两个属性。Succeeded 属性返回一个布尔值，指示操作是否成功，Errors 属性返回一组错误消息。虽然你在此处不会看到 Errors 属性的示例，但它是标准字符串集合，因此你可以使用标准集合和字符串方法来处理其包含的错误消息。

本图中的第一个代码示例演示了如何创建新角色。它首先从 OwinContext 对象获取 ApplicationRoleManager 对象。然后，它创建一个新的 IdentityRole 对象，为该对象的 Name 属性赋值，并将角色传递给角色管理器的 Create 方法。然后，它检查 IdentityResult 对象的 Succeeded 属性，并根据其值采取一些操作。第二个示例类似，只是它创建一个新用户。

你应该注意这些示例中的两点。首先，你可以轻松地向检查 Succeeded 属性的 else 语句中添加 if 块，以便它们显示 Errors 属性中的值。其次，你可以看到添加使用 ApplicationRoleManager 对象的代码，使检索和处理该对象变得同样容易。

本图中的最后一个示例演示了如何将用户与角色关联。此代码首先调用用户管理器的 IsInRole 方法，以查看用户是否已与指定角色关联。如果没有，代码会调用用户管理器的 AddToRole 方法，将用户添加到角色中。这两个方法都接受一个包含用户 ID 的字符串值和一个包含角色名称的字符串值。

