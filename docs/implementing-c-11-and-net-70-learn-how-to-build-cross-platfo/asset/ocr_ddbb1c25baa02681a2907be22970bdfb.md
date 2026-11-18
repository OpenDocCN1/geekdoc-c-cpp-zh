up in the Program.cs file already, so all we need to do is navigate to the base URL of the application. We will expect to see a page similar to the one displayed in figure 6-4:

![](bbox=[0.28, 0.21, 0.71, 0.51])

Figure 6-4: The Swagger UI

Now, we will cover another way of developing Web API applications on .NET 7 — the minimal API.

# # Minimal API endpoints

Minimal API is a feature that allows you to add REST API endpoints to your Web application without controllers. This feature has only been added to ASP.NET Core version 6 and is very similar to how REST endpoints are configured in a Node.js application.

We briefly saw the use of minimal API when we have created our initial basic ASP.NET Core application. It was calling the MapGet method on the app variable in the Program.cs file. But there is also a more advanced minimal API template that you can use. All you need to do is create an application from the Web API and then either uncheck Use Controllers option if you are doing it from an IDE or add -minimal parameter if you are doing it from .NET CLI. So, our full command may look as follows:

```
dotnet new webapi -o WebApiAppWithMinimalApis -minimal
```