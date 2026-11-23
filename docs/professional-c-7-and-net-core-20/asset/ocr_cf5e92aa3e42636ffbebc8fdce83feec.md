![](bbox=[0.102, 0.092, 0.885, 0.515])

FIGURE 19-7

# NuGet Sources

Where are the packages coming from? www.nuget.org is a server where Microsoft and third parties upload .NET packages. After the packages have been downloaded from the NuGet server for the first time, the packages are stored in the user profile. Thus, it became a lot faster to create another project with the same packages.

On Windows, the directory for the packages in the user profile is %userprofile%\.nuget\packages. Other temporary directories are used as well. To get all the information about these directories, it’s best to install the NuGet command-line utility, which you can download from https://dist.nuget.org/.

To see the folders for the global packages, the HTTP cache, and the temp packages, you can use nuget locals:

```
> nuget locals all -list
```

In some companies, it’s permissible to use only packages that have been approved and are stored in a local NuGet server. The default configuration for the NuGet server is in the file NuGet.Config in the directory %appdata%\nuget.

A default configuration looks similar to the following NuGet.Config file. Packages are loaded from https://api.nuget.org and the local NuGetFallbackFolder:

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
<packageSources>
```