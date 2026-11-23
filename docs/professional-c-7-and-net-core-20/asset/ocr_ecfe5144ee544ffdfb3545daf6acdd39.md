+   * The configuration settings providers are configured to load settings from environment variables and the command line.
+   * The logger factory is configured to log to the console and the debug output window.
+   * IIS integration is enabled.

> NOTE User secrets are discussed in Chapter 24, “Security.”

When you use the IWebHostBuilder returned from CreateDefaultBuilder, the UseStartup method is invoked. This method defines the Startup class that will be instantiated and the methods that will be invoked when you run the web host.

The UseStartup method is implemented as a fluent API and returns IWebHostBuilder again. IWebHostBuilder can be used to configure additional services that are needed before the Startup class, and to define additional configuration providers.

The Build method is the final method in the chain to set up the web host. This method builds the host to run the application and returns the IWebHost interface. You can use this interface to access the dependency injection container using the Servers property, and you can access hosting server features from the ServerFeatures property. IServerAddressesFeature is one server feature that you can use to retrieve the addresses of the host. Calling the Start method starts the listening on the socket for the configured ports.

> NOTE Dependency injection and the .NET Core dependency injection container Microsoft.Extensions.DependencyInjection are discussed in Chapter 20, “Dependency Injection.”

The empty ASP.NET web application template creates a Startup class that contains the following code:

```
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