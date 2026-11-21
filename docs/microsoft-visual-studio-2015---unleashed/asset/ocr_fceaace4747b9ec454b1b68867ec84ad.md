![](bbox=[0.273, 0.071, 0.725, 0.482])

FIGURE 17.5 Edits to project.json will kick off NuGet to update your references and installed assemblies accordingly.

When complete, you should now only see DNX Core 5.0 under the References node in Solution Explorer.

4. The last thing you need to do is to set the appropriate runtime version for your application. It will no longer run against the full .NET Framework (because you removed this dependency). Instead, it needs you to select a version of the core runtime.

The .NET runtimes are referred to as a DNX version. By default, the template sets your project to run against the x86 version of the .NET Framework. This is the full version of the .NET Framework and Runtime.

To change the runtime, right-click the project node in Solution Explorer and choose Properties. This will bring up the Properties window for the application, as shown in Figure 17.6. Here you can set the target DNX version to the .NET Core as shown.