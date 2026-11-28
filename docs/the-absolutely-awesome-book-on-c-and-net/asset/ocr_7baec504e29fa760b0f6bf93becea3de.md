further. Its main advantage is better interaction between routing and the middleware. Now, the effective route is determined before the middleware is run. This allows the middleware to inspect the route during its processing. This is especially useful for implementing authorization, CORS (Cross-Origin Resource Sharing) configuration and similar cross-cutting functionalities as middleware.

Probably the most heavily awaited new feature in ASP.NET Core 3.0 is Blazor. In .NET Core 3.0, only server-side Blazor is production ready (this feature was named Razor Components for a while in early previews of .NET Core 3.0).

Blazor makes client-side interactivity in a browser possible without any JavaScript code. If necessary, JavaScript can still be invoked (e.g. to use browser APIs, such as geolocation and notifications). All the other code is written in .NET instead.

In server-side Blazor, this code runs on the server and manipulates the markup in the browser using SignalR. For this to work, constant connection between the browser and the server is required. Offline scenarios are not supported.

![](bbox=[0.11, 0.44, 0.88, 0.59])

Figure 1: Blazor server-side execution model

Client-side Blazor was still in preview when .NET Core 3.0 was released and will ship later. As the name implies, all the code runs on the client in the browser like in JavaScript-based SPAs (single page applications). The .NET code is compiled to web assembly so that browsers can execute it.

![](bbox=[0.11, 0.75, 0.4, 0.89])

Figure 2: Blazor client-side execution model