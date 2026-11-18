We also have a **RequireAuthorization** call at the end of this call. This is something we can add to our endpoint mappings to ensure that only authorized users can access it. We can also pass some additional options into this method to specify more fine-grained access requirements (roles, policies, claims, and so on). But to make it work, we need to have authentication and authorization middleware configured.

Speaking about middleware, some new features have recently been added to it, which we will look at next.

# The new in request processing middleware

Program.cs allows you to configure request-processing middleware via the builder variable and build a pipeline for it via the app variable. Now, we will examine the latest features that have been added to the ASP.NET Core middleware.

We will start with configuring the middleware via the builder. One of the newly added features is the ability to log custom header information in the server logs, known as W3C logs. This can be any arbitrary data with any arbitrary keys. For example, to log request information that contains custom keys of custom-header and another-custom-header, you can add the following code:

```
builder.Services.AddW3CLogging(logging =>
{
    logging.AdditionalRequestHeaders.Add("custom-header");
    logging.AdditionalRequestHeaders.Add("another-custom-header");
});
```

You can also configure custom problem information that you can record in your code. To do so, you will need to add the following code before `builder.Build()`:

```
builder.Services.AddProblemDetails();
```

This will register an implementation of the **IProblemDetailsService** interface. You can then resolve it from any place inside your application and call its **WriteAsync** method to record the details of the problem. This is how you can resolve this service from **IHttpContext**:

```
var problemDetailsService =
context.RequestServices.GetService<IProblemDetailsService>();
```

Then, we will add the following line that will register the appropriate provider that will allow us to decompress any compressed request data:

```
builder.Services.AddRequestDecompression();
```