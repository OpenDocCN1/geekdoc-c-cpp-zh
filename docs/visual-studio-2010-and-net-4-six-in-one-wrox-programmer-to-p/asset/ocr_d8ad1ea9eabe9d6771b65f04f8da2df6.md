# Authorization

Before executing any action, the controller check attributes implementing the IAuthorizationFilter interface:

```
public interface IAuthorizationFilter
{
    void OnAuthorization(AuthorizationContext filterContext);
}
```

If the invocation of OnAuthorization signals that authorization fails, an HttpUnauthorizedResult is set for the current context, and the further execution is interrupted. There are a few attributes implementing IAuthorizationFilter. Let's take a look at a few of them. Of course, you can create your own IAuthorizationFilter attributes.

# AuthorizationAttribute

By default, any user can execute an action. However, you can restrict the scope of authorized users by decorating the action with the AuthorizeAttribute:

```
[Authorize(Users="Joe, Zana", Roles="Admins, Managers")]
public ActionResult CheckAccount ()
{
}
```

This example shows how easy it is to use this attribute. You can define the users allowed to execute this action by their user name or the names of roles they are in. CheckAccount can be executed by all users that are named Joe or Zana, or all users having at least one of the Admins and Managers roles.

AuthorizeAttribute allows authentication based on the logged-in user's name or role membership. This attribute can be applied at class or method level; multiple definitions are allowed at one place.

# ChildActionOnlyAttribute

You can create an action whose sole purpose is to be invoked from other actions as a child action. In this case, it doesn't make sense for anyone to invoke that action directly through an HTTP request. The ChildActionOnlyAttribute blocks an action's execution if it is not a child action of another action. This means that, from a URL, this action is not callable, but it's callable during the rendering of a view through the HtmlHelper class's Action methods.

```
[ChildActionOnly]
public ActionResult RenderSiteStatistics ()
{
}
```

If someone does navigate to a URL that maps to RenderSiteStatistics, the filter will block the request by throwing an InvalidOperationException, saying, “The action 'RenderSiteStatistics' is accessible only by a child request.”