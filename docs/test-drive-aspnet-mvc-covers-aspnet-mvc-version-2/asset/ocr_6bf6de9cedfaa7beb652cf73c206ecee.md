```
[ValidateAntiForgeryToken]
public ActionResult Wire(decimal money)
{
    //transfer money
}
```

We apply the action filter ValidateAntiForgeryToken to the Wire() action to check for the presence of the cookie and hidden field. Without knowing this additional token, the wire transfer attack will not work, because MVC will throw an error if it is not there.

It seems like a pain to add this logic to all of your views and actions, but for now it is the only way to ensure key transactions are protected. In the future, the MVC team is looking at ways to incorporate this into every request, but for now you should think about applying it to every command that attackers might target.

On a last note for security, we'll also want to know how to customize authentication and authorization by touching on the ASP.NET Membership API.

# Customizing the ASPNET Membership Provider

Back in Section 5.2, Logging In, on page 100, we worked through how to use the default ASP.NET Membership provider. That provider used stored procedures to achieve all its functionality. Because this is different from how the rest of our architecture works using NHibernate, it makes sense to replace it with our own provider.

Another advantage to customizing the Membership API is it gives you more control to integrate with third-party authentication services like Google and Microsoft (see the sidebar on the next page).

Implementing a custom membership provider means inheriting the System.Web.MembershipProvider class and overriding its methods and properties. We'll also need to implement a role provider from System.Web.RoleProvider. The role provider handles creating, deleting, and adding user to roles, while the Membership provider creates and manages user accounts.

See Section 8.4, Creating and Reading Records, on page 179 to refresh your memory on how to build a UserRepository class and a UserMap class. When you've done so, you can jump right into your own NHibernateMembershipProvider, which will delegate to the UserRepository for any database work.