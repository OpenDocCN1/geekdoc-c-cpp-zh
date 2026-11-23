the project. The automatic upgrade process is initiated by simply opening the project in Visual Studio. Naturally, you're left with a list of project types that are no longer supported by Visual Studio 2017. This includes the following project types:

+   > Front Page Websites
+   > LightSwitch
+   > MSI/Setup Projects
+   > Silverlight
+   > Visual Studio Macros
+   > Windows Mobile
+   > Windows Phone
+   > Windows Store

# UPGRADING TO .NET FRAMEWORK 4.6.2

After you migrate your application across to Visual Studio 2017 and tidy up your build environment, you should consider the upgrade path to .NET Framework 4.6.2. With the last few upgrades (actually, since the base of .NET stabilized at version 2.0), there have not been many breaking changes. The same is true for .NET 4.6.2, which means that the upgrade from any version should be relatively painless.

In most cases, upgrading your application is just a matter of changing the Target Framework project property. Figure 32-1 shows the project properties dialog for a C# Console Application project. On the Application tab there is a drop-down that lists the different target frameworks available for you to select.