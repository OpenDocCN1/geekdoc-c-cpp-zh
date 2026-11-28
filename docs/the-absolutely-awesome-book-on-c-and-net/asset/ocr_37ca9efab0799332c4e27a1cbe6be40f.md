To simplify deployment of Windows desktop applications developed in .NET Core 3.0, the new application package format MSIX can be used. It's a successor to previous Windows deployment technologies, such as MSI, APPX and ClickOnce which can be used to publish applications to Microsoft Store or to distribute them separately. A dedicated Windows Application Packaging Project template in Visual Studio is available to generate the distribution package for your application.

The significance of COM (Component Object Model) components has declined with increased adoption of the .NET framework. However, there are still applications which rely on it, e.g. automation in several Microsoft Office products is based on it.

.NET Core 3.0 applications on Windows can act in both of the COM roles:

+   * As a COM client, activating existing COM components, for example to automate a Microsoft Office application.
+   * As a COM server, implementing a COM component which can be used by other COM clients.

As part of .NET Core, a completely new version of Entity Framework was developed from scratch – Entity Framework Core. Although its APIs feel familiar to anyone who has used the original Entity Framework before, it is neither source code compatible nor feature equivalent to it. Any existing code using Entity Framework therefore needs to be rewritten in order to use Entity Framework Core instead.

To make porting of existing Windows applications using Entity Framework to .NET Core easier, .NET Core 3.0 includes a port of the original Entity Framework in addition to a new version of Entity Framework Core.

The Entity Framework 6.3 version in .NET Core is primarily meant for porting existing applications. New applications should use Entity Framework Core instead which is still in active development.

At the time of release, the tooling for Entity Framework was only supported in Visual Studio 2019 on Windows. Designer support will be added in a later Visual Studio 2019 update. Until then, the models can only be edited from a .NET framework project referencing the same model.

However, applications developed with Entity Framework 6.3 for .NET Core can run on any platform which makes it suitable for porting not only Windows desktop applications but also web applications making them cross-platform in the process.