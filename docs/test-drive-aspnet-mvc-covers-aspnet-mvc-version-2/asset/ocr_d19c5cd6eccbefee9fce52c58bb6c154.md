```
```xml
<roleManager defaultProvider="NhibernateRoleProvider">
  <providers>
    <clear />
    <add
      name="NhibernateRoleProvider"
      type="GetOrganized.Membership.NHibernateRoleProvider"/>
  </providers>
</roleManager>
</system.web>
```
```

On line 2, we specify the default provider for membership to be NHibernateMembershipProvider. Defining that provider follows by adding the name and fully qualified namespace of the class. You can also turn on or off features of the provider here. Since we've implemented the bare minimum, we'll turn off the password reset and retrieval features for now.

On line 12, we define the role provider in a similar fashion. In both cases, we start with a clear element that removes any of the default providers that are installed.

Your application is now free from stored procedures, and you can begin to add third-party authentication schemes as you want.

So, your application is now super secure. But just because you've implemented security doesn't mean that you'll be free of production problems. Unhandled exceptions can mar even the most secure site.

# ## 11.2 Using an Action Filter to Handle Errors

Most of the time, we'll try to catch exceptions that happen in our code by surrounding them with a `try` and `catch` block. Not all of our code is surrounded by these blocks, so unhandled exceptions pass through. MVC provides a handy action filter to help us catch these unhandled exceptions called HandleErrorAttribute. By capturing unhandled exceptions, you are in essence *handling* them and not letting them be seen in their raw form by users of the system. When combined with effective logging techniques, handling exceptions gives you insight into production issues before your users can report it.

Here is a simple demonstration of applying it to an entire controller:

```
```csharp
[HandleError]
public class ErrorHandlingController : Controller
{
}
```
```