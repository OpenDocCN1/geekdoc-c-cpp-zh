If you open up the Release transformation file that comes with the default Visual Studio ASP.NET template, you find the following:

```
```xml
<configuration xmlns:dt="http://schemas.microsoft.com/XML-Document-Transform">
<system.web>
  <compilation xdt:Transform="RemoveAttributes(debug)" />
</system.web>
</configuration>
```
```

The <compilation> element is definitely one that needs to be updated when you move to a production environment. The Transform element indicates a given attribute—the debug attribute—must be removed. As a result, when the web.release.config file is transformed, the debug attribute is removed from the <compilation> element.

The overall idea is that you write a base web.config file for the development environment and then express the delta between it and any other one you might need through transformations. At a minimum, you need a transformation for the release version for the configuration file. The delta results from the transformation applied via the XDT transform. The XDT processor is incorporated in the Web Deployment Tool.

You can have a distinct transformation of the.web.config for each build configuration you handle in your solution. Figure 2-17 shows how to define a custom build configuration. After you successfully add a new custom build configuration, you right-click the web.config file and select the Add Config Transform menu item. This will add a new web.XXX.config file, where XXX is the name of the new configuration. At this point, you can edit the file at will and add as many XDT tags as needed. The file transformation occurs only when you generate a deployment package from the Project menu.

![](bbox=[0.19, 0.58, 0.67, 0.83])

FIGURE 2-17 Adding a new build configuration.