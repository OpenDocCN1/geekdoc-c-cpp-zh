# Some of the code in the ConfigAuth method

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

# The ApplicationRoleManager class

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

# Code that gets the ApplicationRoleManager object

```
ApplicationRoleManager roleMgr =
    Context.GetOwinContext().Get<ApplicationRoleManager>();
```

# Description

+   - The Web Forms template creates ApplicationDbContext, ApplicationUserManager, and ApplicationSignInManager objects by default and adds a single instance of them to the OwinContext object of the current request. You can also add code to create an object for working with roles.
+   - To use roles with the Web Forms template, you create a new ApplicationRoleManager class in the IdentityConfig.cs file that extends the RoleManager class. Then, you add a statement to the ConfigureAuth method in the Startup.Auth.cs file that adds an instance of the ApplicationRoleManager class to the OwinContext object.