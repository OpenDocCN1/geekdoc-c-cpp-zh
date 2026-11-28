# What Is the Difference Between Authentication and Authorization?

Authentication is the process of identifying that someone is who they say they are. For example, is jonathan19 really Jonathan McCracken? Authentication takes the form of a login screen or a token, often a browser cookie, that is passed back in every request.

Authorization means who can see or do what. Does jonathan19 belong to the group Administrators that is allowed to edit the main page of the site? Authorization takes the form of groups or roles that control what operations and data are exposed to their members.

# Adding the (Authorize) Attribute

Let's secure our pages by adding the (Authorize) action filter to the TodoController. We apply the (Authorize) attribute to the controller or its actions. Here we are applying it to the entire controller:

```
[Authorize]
public class TodoController : Controller
{
    //rest of class goes here
}
```

When we try to access any URL starting with todo, such as /todo/Create, we are redirected to the login screen. Registering the site is done through the site itself or through the ASP.NET Web Site Administration Tool. The AccountController, generated with every new MVC application, is set up to handle registration, login, “remember me” functionality, and password reset. Back in Section 3.2, “Our First Test,” on page 47, we talked about generating unit tests for these features.

# Testing Authorization

Although it is tempting to just apply the attribute [Authorize] on controllers we want to protect, it is still a best practice to have unit tests cover this. Better yet, we are going to drive it from our unit tests. Testing C# attributes requires the use of the System.Reflection namespace.