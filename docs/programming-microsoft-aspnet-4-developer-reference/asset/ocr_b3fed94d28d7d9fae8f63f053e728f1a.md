# Extending the Provider's Interface

The provider can also store additional information with each user. For example, you can derive a custom class from MembershipUser, add any extra members, and return an instance of that class via the standard GetUser method of the membership API.

To use the new class, you cast the object returned by GetUser to the proper type, as shown here:

```
var user = Membership.GetUser(name) as MyCompanyUser;
```

In addition to the members listed in Table 19-10 and Table 19-11, a custom membership provider can add new methods and properties. These are defined outside the official schema of the provider base class and are therefore available only to applications aware of this custom provider.

```
var provider = Membership.Provider as MyCompanyProvider;
```

> > **Note** The Providers collection property allows you to use a dynamically selected provider:
> > var prov = Membership.Providers["ProviderName"];
> >
> > This feature allows applications to support multiple providers simultaneously. For example, you can design your application to support a legacy database of users through a custom provider, while storing new users in a standard SQL Server table. In this case, you use different membership providers for different users.

# A Custom Provider for Legacy Code

Unless you're building an ASP.NET application entirely from scratch with total freedom to decide where and how to store settings and data, you have some legacy code or schema to deal with. A savvy strategy, then, is creating a custom membership provider to provide access to legacy data via a canonical programming interface. I would even say that almost any ASP.NET application needs its own membership provider. Here's some sample code:

```
public class MyMembershipProvider : MembershipProvider
{
    public MyMembershipProvider()
    {
    public override bool ChangePassword(string username,
    string oldPassword, string newPassword)
    {
    // If you don't intend to support a given method
    // just throw an exception
    throw new NotSupportedException();
    }
    ...
```