# Tip: Configure Endpoints

After your service exists, you can edit its configuration to support various clients. This means adding endpoints and related configuration information. Remember, the promise of WCF is that you can create a single service and then optimize it to work with multiple clients. One client might access via HTTP, another through TCP, and yet another with named pipes. You can support all of these clients (and more) through configuration.

The WCF Service Library template contains an `App.config` file. The WCF Service Application contains the file `Web.config`. Both files define your service configuration. Typically, you edit the `Web.config` file using the XML editor in Visual Studio. However, when dealing with Service Library projects and multiple endpoints, it can be easier to edit this information using the Service Configuration Editor tool. To access this tool, right-click the Config file and choose Edit WCF Configuration.

If you're using `Web.config`, you want to click the Create a New Service link in this configuration editor. A wizard then walks you through the process to connect to configuration information about your service. From there, you can add endpoints and bindings as appropriate.

# Consuming a WCF Service

You consume a WCF service from a .NET client by adding a service reference to your project. Visual Studio then generates a proxy class for calling your service. You use this proxy class to call your service from your .NET client application. Your client application could be a website, any variety of Windows application, or an application on another platform. Let's look at an example of calling WCF from an ASP.NET MVC site.

# Note

ASP.NET 5 does not currently have the concept of a Service Reference (at least at the time of writing). Therefore, the example that follows uses an MVC application that targets ASP.NET MVC 6 (and not ASP.NET 5). This allows you to see the Service Reference concept in action.

You can also consume WCF services using `HttpClient` and jQuery (without a Service Reference proxy). This requires additional configuration on your services/endpoints to make them work as REST-based services.

+   1. Open a new instance of Visual Studio and create a new web project (File, New, Project). Select the ASP.NET Web Application, name the project `WcfClientMvc`, and click the OK button. Select the MVC template (and not an ASP.NET 5 template; we will use that later) and