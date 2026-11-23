

```csharp
public class Program
{
    public static void Main()
    {
        WebHost.Start(async context =>
        {
            await context.Response.WriteAsync("<h1> Simple Host</h1>");
        }).WaitForShutdown();
    }
}
```

![](img/f39ef1cbdb002552be11a83e02969baf_997_0.png)

### 图 30-1

When you run the application, you can see the HTML content in the browser.

Creating a web host with ASP.NET Core is extremely simple, but now we get into a more complex scenario to see the features. The next application is named WebSampleApp and is created with the same Empty template.

After you've created the project, you see a solution and a project file named WebSampleApp, which includes a few files and folders (see Figure 30-2).

Within the project structure, you can see a Dependencies folder. This contains a NuGet subfolder that includes NuGet packages. With ASP.NET Core 2.0, the package list has been simplified, and you see the reference package Microsoft.AspNetCore.All. This is a reference package that includes a whole bunch of ASP.NET Core packages. You can see the list of packages that are referenced by opening Microsoft.AspNetCore.All in Solution Explorer.

![](img/f39ef1cbdb002552be11a83e02969baf_997_1.png)

### 图 30-2

In the project file you also can see the reference to this package. The project file lists the project SDK (Software Development Kit) with Microsoft.NET.Sdk.Web. This makes use of the SDK installed on the system. This entry is different from console applications where the SDK is Microsoft .NET SDK. With the Web SDK, additional tools for web development are available (project file WebSampleApp.csproj):

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <Folder Include="wwwroot\" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.All" Version="2.0.0" />
  </ItemGroup>
</Project>
```

You can configure the web server that is used while developing with Visual Studio with the Debug option in Project settings (see Figure 30-3). By default, IIS Express is configured with the port number specified with the Debug settings. IIS Express derives from Internet Information Server (IIS) and offers all the core features of IIS. This makes it easy to develop the web application in practically the same environment where the application will be hosted later (if IIS is used for hosting).

To run the application with the Kestrel server, you can select the profile with the name of the project with the Debug Project settings. The settings that you change with the Visual Studio project settings influence the configuration of the launchSettings.json file. With this file you can define some additional configurations such as command line arguments (code file WebSampleApp/Properties/launchsettings.json):

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:19879/",
      "sslPort": 0
    }
  },
  "profiles": {
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "Hosting:Environment": "Development"
      }
    },
    "web": {
      "commandName": "web",
      "launchBrowser": true,
      "launchUrl": "http://localhost:5000/",
      "commandLineArgs": "--environment Development",
      "environmentVariables": {
        "Hosting:Environment": "Development"
      }
    }
  }
}
```

![](img/f39ef1cbdb002552be11a83e02969baf_999_0.png)

### 图 30-3

> 注意 Kestrel 服务器由 ASP.NET Core 团队开发，旨在提供带有 ASP.NET Core 的简单托管。使用 IIS 托管 Web 应用程序时，IIS 会将请求转发到 Kestrel 服务器。这类似于在 Linux 上使用 Apache 服务器托管的 Web 应用程序——请求会转发到 Kestrel 服务器。从 ASP.NET Core 2.0 开始，Kestrel 服务器支持面向公众的使用，因此您可以直接在 Kestrel 服务器中托管 Web 应用程序，并使其可通过端口 80 访问。

The Dependencies folder in the project structure in Solution Explorer shows the dependencies on the JavaScript libraries. When you create an empty project, this folder is empty. You add dependencies later in this chapter in the section “Adding Static Content.”

The wwwroot folder is the folder for static files that need to be published to the server. Currently, this folder is empty, but as you work through this chapter you add HTML and CSS files and JavaScript libraries.

A C# source file—Startup.cs—is included with an empty project as well. This file is discussed next.

During the creation of the project, these namespaces are needed:

- Microsoft.AspNetCore.Builder;
- Microsoft.AspNetCore.Hosting;
- Microsoft.AspNetCore.Http;
- Microsoft.Extensions.Configuration
- Microsoft.Extensions.DependencyInjection
- Microsoft.Extensions.Logging
- Microsoft.Extensions.PlatformAbstractions
- Newtonsoft.Json
- System
- System.Collections.Generic
- System.Globalization
- System.Linq
- System.Text
- System.Text.Encodings.Web
- System.Threading.Tasks

## Startup

It's time to start to get some functionality out of the web application. To get information about the client and return a response, you need to write a response to the `HttpContext`.

The empty ASP.NET web application template creates a Main method in the Program class that contains the following code (code file SampleApp/Program.cs):

```csharp
public class Program
{
    public static void Main(string[] args)
    {
        BuildWebHost(args).Run();
    }

    public static IWebHost BuildWebHost(string[] args) =>
        WebHost.CreateDefaultBuilder(args)
            .UseStartup<Startup>()
            .Build();
}
```

The CreateDefaultBuilder returns an object that implements IWebHostBuilder, which set up the following functionality:

- It configures Kestrel as the web server to be used.
- The root path for the content is set to the current directory.
- Configurations are defined to load configuration from the file appsettings.json.
- An additional JSON configuration file is added with different names based on the environment: appsettings.{environmentName}.json
- The configuration from user secrets is read when the environment name is Development.
- The configuration settings providers are configured to load settings from environment variables and the command line.
- The logger factory is configured to log to the console and the debug output window.
- IIS integration is enabled.

> 注意 User secrets are discussed in Chapter 24, “Security.”

When you use the IWebHostBuilder returned from CreateDefaultBuilder, the UseStartup method is invoked. This method defines the Startup class that will be instantiated and the methods that will be invoked when you run the web host.

The UseStartup method is implemented as a fluent API and returns IWebHostBuilder again. IWebHostBuilder can be used to configure additional services that are needed before the Startup class, and to define additional configuration providers.

The Build method is the final method in the chain to set up the web host. This method builds the host to run the application and returns the IWebHost interface. You can use this interface to access the dependency injection container using the Services property, and you can access hosting server features from the ServerFeatures property. IServerAddressesFeature is one server feature that you can use to retrieve the addresses of the host. Calling the Start method starts the listening on the socket for the configured ports.

> 注意 Dependency injection and the .NET Core dependency injection container Microsoft.Extensions.DependencyInjection are discussed in Chapter 20, “Dependency Injection.”

The empty ASP.NET web application template creates a Startup class that contains the following code:

```csharp
//...
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;

namespace WebSampleApp
{
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }

            app.Run(async (context) =>
            {
                await context.Response.WriteAsync("Hello World!");
            });
        }
    }
}
```

