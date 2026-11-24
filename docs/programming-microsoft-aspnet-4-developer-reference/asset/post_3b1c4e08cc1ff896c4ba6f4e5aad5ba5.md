
| Property | Description |
|---|---|
| PhysicalPath | Gets the physical file system path corresponding to the requested URL. |
| RawUrl | Gets the raw URL of the current request. |
| Url | Gets the Url object that represents the URL of the current request. |
| UriReferrer | Gets the Uri object that represents the URL from which the current request originated. |

The Uri class provides an object representation of a Uniform Resource Identifier (URI)—a unique name for a resource available on the Internet. The Uri class provides easy access to the parts of the URI as well as properties and methods for checking host, loopback, ports, and DNS.

The server variables set in the ServerVariables collection are decided by the run-time environment that processes the request. The information packed in the collection is, for the most part, excerpted from the HTTP worker request object; another part contains Web server–specific information. The ServerVariables collection is just a friendly name/value model to expose that information.

## Methods of the HttpRequest Class

### TABLE 16-15 HttpRequest Methods

| Method | Description |
|---|---|
| BinaryRead | Performs a binary read from the current input stream. The method lets you specify the number of bytes to read and returns an array of bytes. The method is provided for compatibility with ASP. ASP.NET applications should read from the stream associated with the InputStream property. |
| MapImageCoordinates | Maps an incoming image-field form parameter to x/y coordinate values. |
| MapPath | Maps the specified virtual path to a physical path on the Web server. |
| SaveAs | Saves the current request to a disk file, with or without headers. This method is especially useful for debugging. |
| ValidateInput | Performs a quick, nonexhaustive check to find potentially dangerous input data in the request. |

## Saving the Request to Disk

The SaveAs method lets you create a file to store the entire content of the HTTP request. Note that the storage medium can only be a disk file; no stream or writer can be used. Because ASP.NET by default isn’t granted write permissions, this method causes an access-denied exception unless you implement ad hoc measures. Granting the ASP.NET account full control over the file to be created (or over the whole folder) is one of the possible ways to successfully use the SaveAs method. The following listing shows possible content that SaveAs writes to disk:

```
GET /MyApp/Samples/Ch14/Misc/TestFilter.aspx HTTP/1.1
Connection: Keep-Alive
Accept: */*
Accept-Encoding: gzip, deflate
Accept-Language: en-it;q=0.5
Cookie: ASPXANONYMOUSAqzHqyVayAEkAAAAO ... MmE3YzrewoYt-jkSc_RwU169brwNTw1
Host: localhost:1066
User-Agent: ...

UA-CPU: x86
```

If the intercepted request is a POST, you'll find posted values at the bottom of the string.

## Validating Client Input

A golden rule of Web security claims that all user input is evil and should always be filtered and sanitized before use. The @Page directive has an attribute—ValidateRequest—that automatically blocks posts that contain potentially dangerous data. This feature is not the silver bullet of Web input security, but it helps detect possible problems. From a general security perspective, you’re better off replacing the automatic input validation with a strong, application-specific validation layer.

The automatic input validation feature—ValidateRequest—is enabled by default and implemented via a call to the HttpRequest’s ValidateInput method. ValidateInput can be called by your code if the validation feature is not enabled. Request validation works by checking all input data against a hard-coded list of potentially dangerous data. The contents of the collections QueryString, Form, and Cookies are checked during request validation.

## Summary

In this chapter, we covered some basic objects that are the foundation of ASP.NET programming: Server, Response, Request, and others. An ASP.NET application is represented by an instance of the HttpApplication class properly configured by the contents of the global.asax file. And both the HttpApplication class and the global.asax file found their space in this chapter too.

While discussing the interface of the objects that generate the context of an HTTP request, we reviewed in detail some specific programming issues, such as server-side page redirection and the setup of response filters. In the next chapter, we’ll discuss an important topic related to Web applications and ASP.NET—state management. Fundamentally, Web applications are stateless, but ASP.NET provides various mechanisms for maintaining application state and caching pages.

In ASP.NET 4, all intrinsic objects (except Cache) have been derived from a new base class to give developers better chances to be able to write testable Web pages.

## Chapter 17 ASP.NET State Management

> In the beginner's mind there are many possibilities. In the expert's mind there are few.
> 
> —Shunryu Suzuki

All real-world applications of any shape and form need to maintain their own state to serve users' requests. ASP.NET applications are no exception. However, unlike other types of applications, they need special system-level tools to achieve the result. The reason for this peculiarity lies in the stateless nature of the underlying protocol that Web applications still rely upon. As long as HTTP remains the transportation protocol for the Web, all applications will run into the same problem—figuring out the most effective way to persist state information.

Application state is a sort of blank container that each application and programmer can fill with whatever piece of information makes sense to persist: from user preferences to global settings, from worker data to hit counters, from lookup tables to shopping carts. This extremely variegated mess of data can be organized and accessed according to a number of different usage patterns. Typically, all the information contributing to the application state is distributed in various layers, each with its own settings for visibility, programmability, and lifetime.

ASP.NET provides state management facilities at four levels: application, session, page, and request. Each level has its own special container object, which is a topic we'll cover in this chapter. In this chapter, we'll explore the HttpApplicationState, HttpSessionState, and ViewState objects, which provide for application, session, and page state maintenance, respectively. In the next chapter, we'll dive into the Cache object.

> Note: In this chapter, we won't discuss cookies in detail, but cookies are definitely useful for storing small amounts of information on the client. The information is sent with the request to the server and can be manipulated and re-sent through the response. The cookie is a text-based structure with simple key/value pairs, and it consumes no resources on the server. In e-commerce applications, for example, cookies are the preferred way of storing user preferences. In addition, cookies have a configurable expiration policy. The negatives for cookies are their limited size (browser-dependent, but seldom greater than 8 KB) and the fact that the user can disable them.

## The Application's State

| Object | Lifetime | Data Visibility | Location |
| :--- | :--- | :--- | :--- |
| Cache | Implements an automatic scavenging mechanism, and periodically clears less frequently used contents | Global to all sessions | Does not support Web farm or Web garden scenarios |
| HttpApplicationState | Created when the first request hits the Web server, and released when the application shuts down | Same as for Cache | Same as for Cache |
| HttpContext | Spans the entire lifetime of the individual request | Global to the objects involved with the request | Same as for Cache |
| HttpSessionState | Created when the user makes the first request, and lasts until the user closes the session | Global to all requests issued by the user who started the session | Configurable to work on Web farms and gardens |
| ViewState | Represents the calling context of each page being generated | Limited to all requests queued for the same page | Configurable to work on Web farms and gardens |

The HttpApplicationState object makes a dictionary available to all request handlers invoked within an application. An instance of the HttpApplicationState class is created the first time a client requests any resource from within a particular virtual directory. Each running application holds its own global state object. The most common way to access application state is by means of the Application property of the Page object. Application state is not shared across either a Web farm or Web garden.

> **Important** Application state exists today mostly for compatibility reasons, and I don’t know of any application where Application is used instead of the more powerful and built-in Cache object or external distributed cache engines.

## Properties of the HttpApplicationState Class

The HttpApplicationState class is sealed and inherits from a class named NameObjectCollectionBase. In practice, the HttpApplicationState class is a collection of pairs, each made of a string key and an object value. Such pairs can be accessed either using the key string or the index. Internally, the base class employs a hashtable with an initial capacity of zero that is automatically increased as required. Table 17-2 lists the properties of the HttpApplicationState class.
