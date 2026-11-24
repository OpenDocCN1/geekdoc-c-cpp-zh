```
public static NameValueCollection ConnectionStrings;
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

# Updating Application Settings

The entire content of the configuration tree is exposed to applications through a sort of Document Object Model (DOM). This DOM is modifiable in memory. After you're done, you