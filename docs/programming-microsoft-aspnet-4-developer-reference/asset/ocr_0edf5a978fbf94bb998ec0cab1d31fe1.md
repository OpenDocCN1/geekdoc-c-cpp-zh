# Properties of the Page Class

The properties of the Page class can be classified in three distinct groups: intrinsic objects, worker properties, and page-specific properties. The tables in the following sections enumerate and describe them.

# Intrinsic Objects

Table 5-8 lists all properties that return a helper object that is intrinsic to the page. In other words, objects listed here are all essential parts of the infrastructure that allows for the page execution.

| Property | Description |
| :--- | :--- |
| Application | Instance of the HttpApplicationState class; represents the state of the application. It is functionally equivalent to the ASP intrinsic Application object. |
| Cache | Instance of the Cache class; implements the cache for an ASP.NET application. More efficient and powerful than Application, it supports item priority and expiration. |
| Profile | Instance of the ProfileCommon class; represents the user-specific set of data associated with the request. |
| Request | Instance of the HttpRequest class; represents the current HTTP request. |
| Response | Instance of the HttpResponse class; sends HTTP response data to the client. |
| RouteData | Instance of the RouteData class; groups information about the selected route (if any) and its values and tokens. (Routing in Web Forms is covered in Chapter 4, “xxx.”) The object is supported only in ASP.NET 4. |
| Server | Instance of the HttpServerUtility class; provides helper methods for processing Web requests. |
| Session | Instance of the HttpSessionState class; manages user-specific data. |
| Trace | Instance of the TraceContext class; performs tracing on the page. |
| User | An IPrincipal object that represents the user making the request. |

I’ll cover Request, Response, and Server in Chapter 16; Application and Session are covered in Chapter 17; Cache will be the subject of Chapter 19. Finally, User and security will be the subject of Chapter 19, “ASP.NET Security.”

# Worker Properties

Table 5-9 details page properties that are both informative and provide the foundation for functional capabilities. You can hardly write code in the page without most of these properties.