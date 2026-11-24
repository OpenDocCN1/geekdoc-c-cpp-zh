
| Property | Description |
| :--- | :--- |
| Error | Gets the first exception (if any) that has been raised while processing the current request. |
| Handler | Gets or sets the HTTP handler for the current request. |
| IsCustomErrorEnabled | Indicates whether custom error handling is enabled for the current request. |
| IsDebuggingEnabled | Indicates whether the current request is in debug mode. |
| IsPostNotification | Indicates whether the current request has been processed and whether we're in the middle of a PostXxx stage. It works only if the application is running in integrated pipeline mode. |
| Items | Gets a name/value collection (hash table) that can be used to share custom data and objects between HTTP modules and HTTP handlers during the request lifetime. |
| PreviousHandler | Gets the last handler before the current request was executed. |
| Profile | Gets the object that represents the profile of the current user. |
| Request | Gets an instance of the HttpRequest class, which represents the current HTTP request. |
| Response | Gets an instance of the HttpResponse class, which sends HTTP response data to the client. |
| Server | Gets an instance of the HttpServerUtility class, which provides helper methods for processing Web requests. |
| Session | Gets an instance of the HttpSessionState class, which manages session-specific data. |
| SkipAuthorization | Gets or sets a Boolean value that specifies whether the URL-based authorization module will skip the authorization check for the current request. This is false by default. It is mostly used for authentication modules that need to redirect to a page that allows anonymous access. |
| Timestamp | Gets a DateTime object that represents the initial timestamp of the current request. |
| Trace | Gets the TraceContext object for the current response. |
| User | Gets or sets the IPrincipal object that represents the identity of the user making the request. |

The Current property is a frequently used static member that returns the HttpContext object for the request being processed.

The Items property is a dictionary object—a hash table, to be exact—that can be used to share information between the modules and handlers involved with the particular request. By using this property, each custom HTTP module or handler can add its own information to the HttpContext object serving the request. The information stored in Items is ultimately made available to the page. The lifetime of this information is limited to the request.

## Methods of the HttpContext Class

Table 16-7 lists the methods specific to the HttpContext class.

| Method | Description |
|---|---|
| AddError | Adds an exception object to the AllErrors collection. |
| ClearError | Clears all errors for the current request. |
| GetAppConfig | Returns requested configuration information for the current application. The information is collected from machine.config and the application's main web.config files. It is marked as obsolete in ASP.NET 4.0. |
| GetConfig | Returns requested configuration information for the current request. The information is collected at the level of the requested URL, taking into account any child web.config files defined in subdirectories. It is marked as obsolete in ASP.NET 4.0. |
| GetGlobalResourceObject | Loads a global resource. |
| GetLocalResourceObject | Loads a local, page-specific resource. |
| GetSection | Returns requested configuration information for the current request. |
| RemapHandler | Allows you to programmatically set the handler to serve the request. It must be invoked before the runtime reaches the MapRequestHandler stage. If the Handler property of HttpContext is not null at that stage, the runtime defaults to it. |
| RewritePath | Mostly for internal use; overwrites URL and the query string of the current Request object. |
| SetSessionStateBehavior | Allows you to programmatically set the expected behavior for the session state—either read-only, read-write, or no session. It must be called before the AcquireRequestState event fires. |

Over time, the GetSection method has replaced GetConfig, which has been marked as obsolete and should not be used. If you have old code using GetConfig, just change the name of the method. The prototype is the same. Also, GetAppConfig is marked as obsolete in ASP.NET 4. It has been replaced by GetWebApplicationSection, a static member of the new WebConfigurationManager class. Also, in this case, no changes are required to be made to the prototype. Let's spend a few more words to dig out some interesting characteristics of other methods of the HttpContext class.

### URL Rewriting

The RewritePath method lets you change the URL of the current request on the fly, thus performing a sort of internal redirect. As a result, the displayed page is the one you set through RewritePath; the page shown in the address bar remains the originally requested one. The change of the final URL takes place on the server and, more importantly, within the context of the same call. RewritePath should be used carefully and mainly from within the global.asax file. If you use RewritePath in the context of a postback event, you can experience some view-state problems.

```
protected void Application_BeginRequest(Object sender, EventArgs e)
{
    var context = HttpContext.Current;
    var o = context.Request["id"];
    if (o != null)
    {
        var id = (Int32) o;
        var url1 = GetPageUrlFromId(id);
        context.RewritePath(url);
    }
}

protected String GetPageUrlFromId(Int32 id)
{
    // Return a full URL based on the input ID value.
    ...
}
```

The preceding code rewrites a URL such as page.aspx?id=1234 to a specific page whose real URL is read out of a database or a configuration file.

> Note In general, IIS-level URL rewriting (which was discussed in Chapter 2) is a better alternative. The newer and more general ASP.NET Routing is perhaps better suited for a more complex use case, but it can achieve the same result pretty easily.

## Loading Resources Programmatically

In Chapter 7, “Working with the Page,” we discussed the expressions allowed in ASP.NET pages to bind control properties to embedded global or local resources. The $Resources and meta:resourcekey expressions for global and local resources, respectively, work only at design time. What if you need to generate text programmatically that embeds resource expressions, instead? Both the Page and HttpContext classes support a pair of programmatic methods to retrieve the content of resources embedded in the application.

GetGlobalResourceObject retrieves a global resource—that is, a resource defined in an .resx file located in the App_GlobalResources special folder. GetLocalResourceObject does the same for an .resx file located in the App_LocalResources special folder of a given page.

```
msg1.Text = (String) HttpContext.GetGlobalResourceObject(
    "Test", "MyString");
msg2.Text = (String) HttpContext.GetLocalResourceObject(
    "MyPage/Samples/Res.aspx", "PageResource1.Title");
```

The first parameter you pass to GetGlobalResourceObject indicates the name of the .resx resource file without an extension; the second parameter is the name of the resource to retrieve. As for GetLocalResourceObject, the first argument indicates the virtual path of the page; the second is the name of the resource.

### The Server Object

In the all-encompassing container represented by the HttpContext object, a few popular objects also find their place. Among them are Server, Request, and Response. They are old acquaintances for ASP developers and, indeed, they are feature-rich elements of the ASP.NET programming toolkit. The set of properties and methods still makes these objects a fundamental resource for developers. Let's learn more about them, starting with the Server object.

The functionality of the ASP intrinsic Server object in ASP.NET is implemented by the HttpUtility class. An instance of the type is created when ASP.NET begins to process the request and is then stored as part of the request context. The bunch of helper methods that HttpServerUtility provides are publicly exposed to modules and handlers—including global.asax, pages, and Web services—through the Server property of the HttpContext object. In addition, to maintain ASP.NET coding as close as possible to the ASP programming style, several other commonly used ASP.NET objects also expose their own Server property. In this way, developers can use in the code, say, Server.MapPath without incurring compile errors.

### Properties of the HttpServerUtility Class

This class provides two properties, named MachineName and ScriptTimeout. The MachineName property returns the machine name, whereas ScriptTimeout gets and sets the time in seconds that a request is allowed to be processed. This property accepts integers and defaults to 90 seconds; however, it is set to a virtually infinite value if the page runs with the attribute debug=true, as shown here:

```
this.Server.ScriptTimeout = 30000000;
```

The ScriptTimeout property is explicitly and automatically set in the constructor of the dynamically created class that represents the page.

### Methods of the HttpServerUtility Class

Table 16-8 lists all methods exposed by the HttpServerUtility class. As you can see, they constitute a group of helper methods that come in handy at various stages of page execution. The class provides a couple of methods to create instances of COM components and a few others to deal with errors. Another group of methods relates to the decoding and encoding of content and URLs.
