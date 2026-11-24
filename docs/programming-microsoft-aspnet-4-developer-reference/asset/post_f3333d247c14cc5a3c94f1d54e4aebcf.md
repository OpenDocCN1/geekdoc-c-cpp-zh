
## External Applications to Authenticate Users

Forms authentication also supports having the login page specified in another application in the same Web site:

```
<forms loginUrl="/anotherApp/login1.aspx" />
```

The two applications must have identical machine keys configured for this to work. If the application is using cookie authentication tickets, no additional work is necessary. The authentication ticket will be stored in a cookie and sent back to the original application.

If cookieless authentication is used, some extra work is required to enable the external application to authenticate for us. You need to set the enableCrossAppRedirects attribute in <forms> in the web.config file of both applications.

```
<forms ... enableCrossAppRedirects="true" />
```

Upon successful authentication, the ticket is generated and attached to a query string parameter to be marshaled back to the original application.

If the enableCrossAppRedirects attribute is missing and cookieless authentication is used, the external application will throw an exception.

> Note To test this feature in practice, ensure that the <machineKey> section in the web.config file of both applications contains the same values. They need to be explicit keys, not just the AutoGenerate command.

## Forms Authentication and Secured Sockets

A hacker who manages to steal a valid authentication ticket is in a position to perpetrate a replay attack for the lifetime of the ticket. To mitigate the risk of replay attacks, you can perform authentication over a secured socket. Using secured sockets also removes the threat represented by applications such as Firesheep (http://en.wikipedia.org/wiki/Firesheep) that can sniff unencrypted cookies.

This means that first you must deploy your login page on an HTTPS-capable server, and second you need to set the requireSSL attribute to true in the <forms> section. This setting causes the ASP.NET application to enable the Secure attribute on the HTTP cookie being created. When the Secure attribute is set, compliant browsers send back only the cookie containing the ticket over a resource is protected with SSL. In this way, you can still use a broad cookie scope, such as the whole application (/) while providing a reasonable security level for the ticket in transit.

If you don't want to use SSL to protect the ticket, the best you can do to alleviate the risk of replay attacks is set the shortest lifetime for the authentication ticket to a value that is reasonable for the application. Even if the ticket is intercepted, there won't be much time remaining for the attacker to do his or her (bad) things.

As a final note regarding SSL, consider the following. If requireSSL is set and the user attempts to log in on a request not made over SSL, an exception is thrown. If requireSSL is set and an authentication cookie (a possibly stolen one at that) is provided over a non-SSL request, no exception is thrown; however, the cookie is wiped out and a regular login page is displayed through the browser.

Note that if the same happens with cookieless authentication, no protocol check is made and the request is served to the user...or the attacker.

## General Security Issues

Functionally speaking, Forms authentication is the most appropriate authentication method for Web and ASP.NET applications. However, a few general security issues shouldn't pass without comment.

To start with, Forms authentication credentials are sent out as clear text from the client. SSL can be used to protect the communication, but in the end Forms authentication is as weak as IIS Basic authentication.

As mentioned, a stolen authentication cookie can be used to plan replay attacks as long as it is valid. This risk can be partially mitigated by reducing the lifetime of the ticket. Requiring an SSL connection for the cookie transmission resolves the issue if cookie authentication is used, but not if a cookieless solution is employed.

Finally, Forms authentication is based on application code, which is good news and bad news at the same time. It is good because you can keep everything under control. It is bad because any bug you leave in your code opens a security hole. A way to mitigate the risk of vulnerabilities stemming from incorrect code is to resort to the membership API.

## Creating a Custom Principal

The User property on the HttpContext object is of type IPrincipal—the public contract that all principal objects must fulfill. Most of the time, the real type behind the User property is GenericPrincipal. If role management is enabled at the application level, instead, the type is RolePrincipal. (We'll cover role management in just a few moments.)

Common principal classes are certainly useful but may prove to be quite generic in most applications. In real-world scenarios, you sometimes need to add some custom information to the security context so that once you have authenticated a user you know much more about him than just the user name and roles. Let's see how to tweak the authentication process to create a custom cookie and then how to retrieve that information and pack it into a custom principal object.

In the event handler responsible for validating credentials, you add the following code:

```
var customInfo = "some=value";
var ticket = new FormsAuthenticationTicket(
    4, // Version number
    userName, // Username
    DateTime.Now, // Issue date
    DateTime.Now.AddMinutes(30), // Expiration date
    createPersistentCookie, // Is it persistent?
    customInfo // User data
);
var encTicket = FormsAuthentication.Encrypt(ticket);
// Store the ticket into a cookie
var cookie = FormsAuthentication.GetAuthCookie(
    FormsAuthentication.FormsCookieName,
    createPersistentCookie);
cookie.Value = encTicket;
// Append the cookie to the response and redirect
HttpContext.Current.Response.Cookies.Add(cookie);
HttpContext.Current.Response.Redirect(FormsAuthentication.DefaultUrl);
```

You create your own ticket and stuff some custom data in it. You must get your own instance of the FormsAuthenticationTicket class in order to do so. Next, you encrypt the ticket and write it to a cookie with the default name of authentication cookies. The preceding code replaces the following call, which is what would happen by default:

```
FormsAuthentication.SetAuthCookie(userName, createPersistentCookie);
```

The next step is retrieving the custom information stored in the authentication cookie. You can do that in the authentication step of global.asax, as shown here:

```
protected void Application_PostAuthenticateRequest()
{
    // Collect current security information
    var principal = HttpContext.Current.User as GenericPrincipal;
    if (principal == null)
        return;
    var identity = principal.Identity as FormsIdentity;
    if (identity == null)
        return;

    // Extract user data in the authentication ticket
    var customInfo = identity.Ticket.UserData;
    var tokens = customInfo.Split('|');

    // Build a richer principal object
    var myPrincipal = new MyPrincipal(identity, roles)
    {
        CurrentTime = tokens[0],
        Number = tokens[1]
    };
    // Store the new principal in the HttpContext
    HttpContext.Current.User = myPrincipal;
}
```

Having done all of this, you can now cast the `HttpContext.User` object to your principal type (`MyPrincipal` in the example) and use the additional properties in any page. `MyPrincipal` is a plain class that inherits from `GenericPrincipal`:

```
public class MyPrincipal : GenericPrincipal
{
    public MyPrincipal(IIdentity identity, String[] roles) :
        base(identity, roles)
    {
    }

    // Extra properties
    public String CurrentTime { get; set; }
    public String Number { get; set; }
}
```

## The Membership and Role Management API

The membership API provides a set of classes to let you manage users and roles. Partnered with the FormsAuthentication class, the Membership and Roles classes form a complete security toolkit for ASP.NET developers. The Membership class supplies methods to manage user accounts—for adding or deleting a new user and editing any associated user information, such as the e-mail address and password. The Roles class creates and manages associations between users and roles.

What does the expression “managing user accounts” mean exactly? Simply put, it states that the Membership class knows how to create a new user or change his or her password. How do you create a user? Typically, you add a new record to some sort of data store. If that’s the case, who is in charge of deciding which data store to use and how to actually write the new user information? These tasks represent the core functionality the membership API is designed to provide.

The membership API doesn’t bind you to a fixed data store and data scheme. Quite the reverse, I’d say. It leaves you free to choose any data store and scheme you want, but it binds you to a fixed API through which users and roles are managed. The membership API is based on a provider model, and it delegates to the selected provider the implementation of all the features defined by the API itself. The provider component is only bound to implementing a contracted interface.
