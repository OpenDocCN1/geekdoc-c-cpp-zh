There is also a Properties folder with the launchSettings.json file. This file is primarily used in a development environment and sets the hosting rules for the application. For example, the settings in figure 6.3 allow the application to be hosted on IIS Express and an inbuilt Web service called Kestrel:

```
{
    "iisSettings": {
        "windowsAuthentication": false,
        "anonymousAuthentication": true,
        "iisExpress": {
            "applicationUrl": "http://localhost:12138",
            "sslPort": 44317
        }
    },
    "profiles": {
        "BasicConsoleApp": {
            "commandName": "Project",
            "dotnetRunMessages": "true",
            "launchBrowser": true,
            "launchUrl": "http://localhost:5051/http://localhost:5051",
            "environmentVariables": {
                "ASPNETCORE_ENVIRONMENT": "Development"
            }
        },
        "IIS Express": {
            "commandName": "IISExpress",
            "launchBrowser": true,
            "environmentVariables": {
                "ASPNETCORE_ENVIRONMENT": "Development"
            }
        }
    }
}
```

Figure 6.3: An example of a launchSettings.json file

If hosted on IIS Express, the application is accessible on http://localhost:12138 if no certificate is used and on https://localhost:44317 if an SSL certificate is used. For a Kestrel-hosted application, the values are http://localhost:5051 and https://localhost:7051, respectively.

To run an application with an SSL certificate on a development machine, you would need to set the development certificate as trusted. You can do it via the IDE or via the .NET CLI by executing the following command on either Mac OS or Windows:

```
dotnet dev-certs https --trust
```

The command will be different if you are using Linux and will depend on the specific distro you are using.

Finally, we have a Program.cs file, which is a standard .NET application entry point. Its content would look as follows:

```
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
```