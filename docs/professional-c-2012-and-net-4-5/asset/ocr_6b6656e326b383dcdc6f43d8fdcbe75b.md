# Reading Profile Data

Reading profile data can be done in a similar way to access the Profile property from the HttpContext. The following example code accesses the Color profile property as well as the profile property that is defined within the group UserInfo, and the custom type ShoppingCart (code file StateSample/ProfileRead.aspx.cs):

```
dynamic profile = Context.Profile;
Response.Write(string.Format("Color: {0}", profile.Color));
Response.Write("<br />");
Response.Write(string.Format("Name: {0}", profile.UserInfo.Name));
Response.Write("<br />");
ShoppingCart shoppingCart = profile.ShoppingCart;
foreach (var item in shoppingCart.Items)
{
    Response.Write(string.Format("{0} {1}", item.Description, item.Cost));
    Response.Write("<br />");
}
Response.Write(shoppingCart.TotalCost);
Response.Write("<br />");
```

# Profile Manager

When profile state is used with anonymous users, over time “debris” accumulates. If an anonymous user deletes his cookies, next time another user with a new anonymous user ID is created. The old one cannot be mapped to the original user anymore.

There’s an API available that can manage all the profiles. The ProfileManager from the System.Web.Profile namespace offers simple methods to retrieve all the profiles (GetAllProfiles), including the inactive profiles (GetAllInactiveProfiles). The following code snippet returns all profiles from anonymous users that have been inactive over the last year:

```
var inactiveProfiles = ProfileManager.GetAllInactiveProfiles(
    ProfileAuthenticationOption.Anonymous, DateTime.Now.AddYears(-1));
```

Inactive profiles can also be directly deleted with the method DeleteInactiveProfiles.

# MEMBERSHIP AND ROLES

Authentication and authorization are important aspects of web applications. If a website or parts of it should not be public, users must be authorized. For authentication of users, the .NET Framework offers the Membership API. For the mapping of users to roles, the Roles API is available.

The Membership API can use the same database as the Profiles API used earlier. The Membership API is based on a provider that derives from the base class MembershipProvider (from the namespace System.Web.Security). Two membership providers are part of ASP.NET: SqlMembershipProvider and ActiveDirectoryMembershipProvider. The SqlMembershipProvider uses the SQL Server database to store username, password, and other security-related user information. The ActiveDirectoryMembershipProvider makes use of the Active Directory.

For mapping users to roles, the Roles API can be used. The Roles API uses the abstract RoleProvider. Existing concrete types are SqlRoleProvider and WindowsTokenRoleProvider. SqlRoleProvider accesses roles from the database; WindowsTokenRoleProvider uses Windows groups.

It’s also possible to mix different membership and role providers. For example, the users could be taken from the Active Directory with the activeDirectoryMembershipProvider, and roles from the SQL Server database with SqlRoleProvider.

# Configuring Membership

To configure membership for user authentication, the authentication element within system.web needs to be set to Forms authentication. The default setting is Windows Authentication, and then IIS authenticates