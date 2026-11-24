# # Preconditions for Managed Handlers

The preCondition attribute sets prerequisites for the handler to run. Prerequisites touch on three distinct attributes: bitness, ASP.NET runtime version, and type of requests to respond. Table 4-4 lists and explains the various options:

| Precondition | Description |
| :--- | :--- |
| bitness32 | The handler is 32-bit code and should be loaded only in 64-bit worker processes running in 32-bit emulation. |
| bitness64 | The handler is 64-bit and should be loaded only in native 64-bit worker processes. |
| integratedMode | The handler should respond only to requests in application pools configured in integrated mode. |
| ISAPIMode | The handler should respond only to requests in application pools configured in classic mode. |
| runtimeVersionv1.1 | The handler should respond only to requests in application pools configured for version 1.1 of the ASP.NET runtime. |
| runtimeVersionv2.0 | The handler should respond only to requests in application pools configured for version 2.0 of the ASP.NET runtime. |

Most of the time you use the integratedMode value only to set preconditions on a managed HTTP handler.

# # Handlers Serving New Types of Resources

In ASP.NET applications, a common scenario when you want to use custom HTTP handlers is that you want to loosen yourself from the ties of ASPX files. Sometimes you want to place a request for a nonstandard ASP.NET resource (for example, a custom XML file) and expect the handler to process the content and return some markup.

More in general, you use HTTP handlers in two main situations: when you want to customize how known resources are processed and when you want to introduce new resources. In the latter case, you probably need to let IIS know about the new resource. Again, how you achieve this depends on the configuration of the application pool that hosts your ASP.NET applications.

Suppose you want your application to respond to requests for .report requests. For example, you expect your application to be able to respond to a URL like /monthly.report?year=2010. Let's say that monthly.report is a server file that contains a description of the report your handler will then create using any input parameters you provide.

In integrated mode, you need to do nothing special for this request to go successfully. Moreover, you don't even need to add a .report or any other analogous extension. You