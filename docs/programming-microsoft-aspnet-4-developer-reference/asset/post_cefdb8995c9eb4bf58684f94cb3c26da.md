
Important When developing HTTP handlers and modules, you should be aware of a key point. The ASP.NET Development Server (also known as Cassini) doesn't honor the content of the <webServer> section. This means that, for development purposes only, you should copy the registration of your handlers and modules also in the <httpHandlers> and <httpModules> section, regardless of whether your application will actually be deployed on IIS 7. The ASP.NET Development Server that comes with Visual Studio is designed to capture and process all requests within its own pipeline; in this regard, its overall behavior is more similar to IIS 6 than IIS 7.

Under <system.webServer>, sections have been renamed <modules> and <handlers> and have a slightly different set of attributes. In particular, each handler must have a name attribute and support additional attributes, namely precondition and allowPolicy. The precondition attribute lists what's required for the handler to work: type of pipeline (classicMode or integratedMode), bitness (32 or 64), and runtime version of ASP.NET (v2 or v4). The allowPolicy attribute sets the permissions granted to the handler: read, write, execute, or script.

The <modules> section contains a couple of Boolean attributes, such as runAllManagedModulesForAllRequests and runManagedModulesForWebDavRequests. Both properties default to false. This is the typical content for <system.webServer> in a new ASP.NET 4 application in Visual Studio 2010.

```
<modules runAllManagedModulesForAllRequests="true" />
```

The attribute runAllManagedModulesForAllRequests indicates that all managed modules can process all requests, even if the request was not for managed content. Instead, the attribute runManagedModulesForWebDavRequests specifies whether managed modules can process WebDAV requests.

These differences between classic and integrated mode lead you toward using different web.config files to set up handlers and modules for the same application deployed in different scenarios. By using the <validation> element, however, you can have a single web.config file with settings for both classic and integrated IIS 7 working modes:

```
<system.webServer>
    <validation validateIntegratedModeConfiguration="false" />
    ...
</system.webServer>
```

The <validation> element tells IIS not to validate the schema of the web.config file against the known configuration schema of integrated mode. In this way, when you are working in integrated mode, <httpHandlers> and <httpModules> are ignored; and when you are in classic mode, the entire <system.webServer> section is ignored.

> Note If you're having trouble while hosting an ASP.NET application under IIS 7.x in integrated mode, you might want to read the following article for more information and a very good background on the whole topic: http://learn.iis.net/page.aspx/381/aspnet-20-breaking-changes-on-iis-70.

## Managing Configuration Data

Configuration data can be managed by developers and administrators in two main ways: programmatically through an ad hoc API, and manually through command-line utilities, XML editors, or perhaps the Web Site Administration Tool (WSAT). Let's take a closer look at these options.

### Using the Configuration API

ASP.NET includes a full configuration management API that enables you to navigate, read, and write an application's configuration files. Configuration settings are exposed as a set of strongly typed objects that you can easily program against. These classes—one for each section in the overall schema—are all defined in the System.Configuration namespace.

The configuration API is smart enough to provide a merged view of all the settings that apply to that level. When settings are modified, the API automatically writes changes to the correct node in the correct configuration file. The management API can be used to read and write configuration settings of local and remote applications. Custom configuration sections are automatically manageable through the API.

### Retrieving Web Configuration Settings

You use the WebConfigurationManager class to get access to the ASP.NET configuration files. The class is the preferred way to work with configuration files related to Web applications. The following code snippet illustrates how to retrieve the HTTP handlers in use in the current application:

```
void Button1_Click(object sender, EventArgs e)
{
    var name = @"system.web/httpHandlers";
    var cfg = WebConfigurationManager.OpenWebConfiguration("");
    var handlers = (HttpHandlersSection) cfg.GetSection(name);
    EnumerateHandlers(handlers);
}

void EnumerateHandlers(HttpHandlersSection section)
{
    foreach (var handler in section.Handlers)
    {
        ...
    }
}
```

You open the configuration file using the `OpenWebConfiguration` method. The parameter you pass to the method indicates the level at which you want to retrieve information. If you specify `null` or `/`, you intend to capture configuration data at the site's root level. If you want information at the machine level, you resort to the `OpenMachineConfiguration` method.

The `OpenWebConfiguration` method returns a `Configuration` object on which you can call `GetSection` to retrieve the contents of a particular section. For HTTP handlers, you do as follows:

```
HttpHandlersSection section;
section = (HttpHandlersSection) cfg.GetSection(@"system.web/httpHandlers");
```

Each section class has a programming interface that closely reflects the attributes and child sections on the element.

To access configuration data at the application level, you pass the application's URL to the `OpenWebConfiguration` method:

```
var path = Request.CurrentExecutionFilePath;
Configuration cfg = WebConfigurationManager.OpenWebConfiguration(path);
```

To retrieve information about other sections, you use the same pattern illustrated earlier by changing section names and section classes.

> Note. The .NET Framework offers two similar classes to achieve the same goals: the aforementioned `WebConfigurationManager` and `ConfigurationManager`. Their functionalities overlap to a good extent, but they are not the same thing. In particular, they do the same thing if all you need to do is read data from mapped sections such as `AppSettings` and `ConnectionStrings`. If you need to access a specific section, remember that `WebConfigurationManager` can be configured to open a Web configuration file, whereas `ConfigurationManager` is designed for other types of applications.

## Retrieving Application Settings

As mentioned, most ASP.NET applications need to access data in sections outside the `<system.web>` element. Canonical examples are `<appSettings>` and `<connectionStrings>`. For sections not included in the `<system.web>` element, you normally use the `ConfigurationManager` class. However, `WebConfigurationManager` contains a couple of helper public properties to access `AppSettings` and `ConnectionStrings` collections. The following code snippet shows the implementation of these properties in `WebConfigurationManager`:

```
public static NameValueCollection AppSettings
{
    get { return ConfigurationManager.AppSettings; }
}

public static NameValueCollection ConnectionStrings
{
    get { return ConfigurationManager.ConnectionStrings; }
}
```

As you can see, to access application settings and connection strings you can interchangeably use the AppSettings and ConnectionStrings collections on both WebConfigurationManager and ConfigurationManager. Here's how to obtain a registered connection string named Northwind:

```
WebConfigurationManager.ConnectionStrings["Northwind"].ConnectionString
```

For a value stored in the <appSettings> section, you need the following:

```
WebConfigurationManager.AppSettings["CacheDurationForData"]
```

In case you need to access other sections outside <system.web>, the ConfigurationManager class supplies the OpenMachineConfiguration method to access the tree of configuration data. Here's the code to retrieve the supported protocol prefixes for Web requests (https, http, ftp, and the like):

```
var name = @"system.net/webRequestModules";
Configuration cfg = ConfigurationManager.OpenMachineConfiguration();
var section = (WebRequestModulesSection) cfg.GetSection(name);
foreach (WebRequestModuleElement m in section.WebRequestModules)
{
    ...
}
```

To explore the content of a section, you need to cast the return value of the GetSection method to a specific type. A section type is defined for each system-provided supported section in the system.configuration assembly. Note, though, that you won't find any such section classes for elements under the <system.webServer> section. If you need to programmatically read or write within the <system.webServer> section, you must reference the Microsoft.Web.Administration assembly where such classes are defined. You find the assembly in the IIS folder, specifically under System32\inetsrv.

## Updating Application Settings

The entire content of the configuration tree is exposed to applications through a sort of Document Object Model (DOM). This DOM is modifiable in memory. After you're done, you
