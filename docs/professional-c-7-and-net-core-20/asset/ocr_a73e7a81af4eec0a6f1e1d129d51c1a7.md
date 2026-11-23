# Localizing with Controllers and Views

Using ASP.NET Core MVC, there's special support for localization. You can create specific resource files for controllers and views, you can add annotations to model data that are used to retrieve values from resources.

> NOTE ASP.NET Core MVC is discussed in detail in Chapter 31, “ASP.NET Core MVC.” Annotations are discussed in Chapter 16, “Reflection, Metadata, and Dynamic Programming.”

The ASP.NET Core Web Application named ASPNETCoreMVCSample used in this section is based on the Web Application (Model View Controller) template, and it uses the following dependency and namespaces:

# Dependency

+   Microsoft.AspNetCore.All

# Namespaces

+   Microsoft.AspNetCore
+   Microsoft.AspNetCore.Builder
+   Microsoft.AspNetCore.Hosting
+   Microsoft.AspNetCore.Localization
+   Microsoft.AspNetCore.Mvc.Localization
+   Microsoft.AspNetCore.Mvc.Razor
+   Microsoft.Extensions.Configuration
+   Microsoft.Extensions.DependencyInjection
+   Microsoft.Extensions.Localization
+   System
+   System.ComponentModel
+   System.Diagnostics
+   System.Globalization

Let's start with creating resources. The resources are now stored in the folder Resources. The folder name is specified with the options of the AddLocalization helper method (code file ASPNETCoreMVCSample/Startup.cs):

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddLocalization(options => options.ResourcesPath = "Resources");
    //...
}
```

You can put resources for controllers, views, and models into subfolders, or you can use a dot notation with the filename. For example, you can put resources for the HomeController into the subdirectory Resources\Controllers—for example, the resource file named HomeController.resx with the default