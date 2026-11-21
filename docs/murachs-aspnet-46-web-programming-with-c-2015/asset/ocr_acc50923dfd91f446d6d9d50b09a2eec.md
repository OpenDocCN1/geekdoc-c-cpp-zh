# The main objects used by ASP.NET Identity

| Object | Description |
| :--- | :--- |
| OwinContext | The OWIN context for the current request. |
| IdentityDbContext | An Entity Framework DbContext object for working with the Users, Roles, Claims, and Logins of the ASP.NET Identity system. |
| IdentityUser | Represents an authenticated user. |
| UserStore | Works with users at the database level. |
| UserManager | Accepts a UserStore and works with users at the application level. |
| IdentityRole | Represents a role. |
| RoleStore | Works with roles at the database level. |
| RoleManager | Accepts a RoleStore and works with roles at the application level. |
| IdentityUserRole | Represents a user that belongs to a role. |
| SignInManager | Manages sign in operations for users. |
| SignInStatus | An enumeration whose values represent the results of a sign in attempt. |
| IdentityResult | Represents the result of an identity operation. |
| ClaimsIdentity | Represents a claims-based identity. |

# Some of the benefits of the new ASP.NET Identity system

+   - It can be used with all ASP.NET frameworks, including Web Forms, MVC, Web API, and SignalR to build web, phone, Windows Store, or hybrid applications.
+   - You have more control over the schema of the data store that holds user information, and it’s easier to change the storage system from the default of SQL Server.
+   - It’s modular, so it’s easier to unit test.
+   - It supports claims-based authentication, which can be more flexible than using simple roles.
+   - It supports third party login providers like Microsoft, Google, Facebook, and Twitter.
+   - It’s based on OWIN (Open Web Interface for .NET) middleware, which is an open source project that defines a standard interface between .NET web servers and web applications.
+   - It’s distributed as a NuGet package, so Microsoft can deliver new features and bug fixes faster than before.

# How to get the OwinContext object for the current request

# In a code-behind file

```
var ctx = Context.GetOwinContext();
```

# In a non-page file

```
var ctx = HttpContext.Current.GetOwinContext();
```

# Description

+   - The ASP.NET Identity system replaces the Membership system and is used with all ASP.NET frameworks.