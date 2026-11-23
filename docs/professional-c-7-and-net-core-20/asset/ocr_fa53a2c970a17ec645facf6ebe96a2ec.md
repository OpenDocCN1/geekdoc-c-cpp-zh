Using these files for publishing on the target system, the runtime is needed as well. You can find the runtime downloads and installation instructions at `https://www.microsoft.com/net/download/`.

Contrary to the .NET Framework where the same installed runtime can be used by different .NET Framework versions (for example, the .NET Framework 4.0 runtime with updates can be used from .NET Framework 4.7, 4.6, 4.5, 4.0... applications), with .NET Core, to run the application, you need the same runtime version.

> NOTE In case your application uses additional NuGet packages, these need to be referenced in the `csproj` file, and the libraries need to be delivered with the application. Read Chapter 19 for more information.

# # Self-Contained Deployments

Instead of needing to have the runtime installed on the target system, the application can deliver the runtime with it. This is known as _self-contained deployment_.

Depending on the platform, the runtime differs. Thus, with self-contained deployment you need to specify the platforms supported by specifying `RuntimeIdentifiers` in the project file, as shown in the following project file. Here, the runtime identifiers for Windows 10, MacOS, and Ubuntu Linux are specified (project file `SelfContainedHelloWorld/SelfContainedHelloWorld.csproj`):

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
  <PropertyGroup>
    <RuntimeIdentifiers>
      win10-x64;ubuntu.16.04-x64;osx.10.11-x64;
    </RuntimeIdentifiers>
  </PropertyGroup>
</Project>
```

> NOTE Get all the runtime identifiers for different platforms and versions from the .NET Core Runtime Identifier (RID) catalog at `https://docs.microsoft.com/en-us/dotnet/core/rid-catalog`.

Now you can create publish files for all the different platforms:

+   > dotnet publish -c Release -r win10-x64
+   > dotnet publish -c Release -r osx.10.11-x64
+   > dotnet publish -c Release -r ubuntu-x64

After running these commands, you can find the files needed for publishing in the Release/win10-x64/osx.10.11-x64/ubuntu-x64/publish directories. As .NET Core 2.0 is a lot larger, the size needed for publishing was growing. In these directories, you can find platform-specific executables that you can start directly without using the `dotnet` command.

> NOTE Chapter 19 gives more details on working with the .NET Core CLI and adding NuGet packages, adding projects, creating libraries, working with solution files, and more.