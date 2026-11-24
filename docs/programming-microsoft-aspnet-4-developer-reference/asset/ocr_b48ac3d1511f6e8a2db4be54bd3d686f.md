# TABLE 4-7 HttpApplication Events in Order of Appearance

| Event | Description |
|---|---|
| BeginRequest | Occurs as soon as the HTTP pipeline begins to process the request. |
| AuthenticateRequest, PostAuthenticateRequest | Occurs when a security module has established the identity of the user. |
| AuthorizeRequest, PostAuthorizeRequest | Occurs when a security module has verified user authorization. |
| ResolveRequestCache, PostResolveRequestCache | Occurs when the ASP.NET runtime resolves the request through the output cache. |
| MapRequestHandler | Occurs when the HTTP handler to serve the request has been found. It is fired only to applications running in classic mode or under IIS 6. |
| AcquireRequestState, PostAcquireRequestState | Occurs when the handler that will actually serve the request acquires the state information associated with the request. |
| PreRequestHandlerExecute | Occurs just before the HTTP handler of choice begins to work. |
| PostRequestHandlerExecute | Occurs when the HTTP handler of choice finishes execution. The response text has been generated at this point. |
| ReleaseRequestState, PostReleaseRequestState | Occurs when the handler releases the state information associated with the current request. |
| UpdateRequestCache, PostUpdateRequestCache | Occurs when the ASP.NET runtime stores the response of the current request in the output cache to be used to serve subsequent requests. |
| LogRequest, PostLogRequest | Occurs when the ASP.NET runtime is ready to log the results of the request. Logging is guaranteed to execute even if errors occur. It is fired only to applications running under IIS 7 integrated mode. |
| EndRequest | Occurs as the last event in the HTTP pipeline chain of execution. |

Another pair of events can occur during the request, but in a nondeterministic order. They are PreSendRequestHeaders and PreSendRequestContent.

The PreSendRequestHeaders event informs the HttpApplication object in charge of the request that HTTP headers are about to be sent. The PreSendRequestContent event tells the HttpApplication object in charge of the request that the response body is about to be sent. Both these events normally fire after EndRequest, but not always. For example, if buffering is turned off, the event gets fired as soon as some content is going to be sent to the client. Speaking of nondeterministic application events, it must be said that a third nondeterministic event is, of course, Error.

All these events are exposed by the HttpApplication object that an HTTP module receives as an argument to the Init method. You can write handlers for such events in the global.asax file of the application. You can also catch these events from within a custom HTTP module.