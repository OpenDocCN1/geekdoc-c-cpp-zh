
![](img/f39ef1cbdb002552be11a83e02969baf_617_0.png)

FIGURE 19-6

## Referencing NuGet Packages

If the library is already packaged within a NuGet package, the NuGet package can be directly referenced with the command dotnet add package:

```
dotnet add package Microsoft.Composition
```

Instead of adding a ProjectReference as before, this adds a PackageReference:

```
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <ProjectReference Include="..\SimpleLib\SimpleLib.csproj" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.Composition" Version="1.0.31" />
  </ItemGroup>
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
</Project>
```

To request a specific version of the package, you can specify the --version option with the .NET Core CLI command. With Visual Studio, you can use the NuGet Package Manager (see Figure 19-7) to find packages and select a specific version of the package. With this tool, you also can get details on the package with links to the project and licensing information.

> NOTE Not all the packages you find on www.nuget.org are useful with your application. You should check licensing information to make sure the license fits with your project needs. Also, you should check the package author. If it's an open-source package, how active is the community behind it?

![](img/f39ef1cbdb002552be11a83e02969baf_618_0.png)

FIGURE 19-7

## NuGet Sources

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
<add key="nuget.org" value="https://api.nuget.org/v3/index.json"
         protocolVersion="3" />
<add key="ClipboardFolder"
         value="C:\\Users\\chris\\docnet\\NuGetFallbackFolder" />
</packageSources>
</configuration>
```

You can change the defaults by adding and removing package sources.

Microsoft doesn't store packages from the daily build on the main NuGet server. To use daily builds of .NET Core NuGet packages, you need to configure other NuGet servers. You can also configure local directories where you put your custom NuGet packages. The following `NuGet.Config` file adds a local directory and the nightly feed of .NET Core packages to the package sources.

```
<configuration>
  <packageSources>
    <add key="local packages" value="C:\\git\\mypackages" />
    <add key="dotnet-core"
         value="https://dotnet.myget.org/F/dotnet-core/api/v3/index.json" />
  </packageSources>
</configuration>
```

Instead of changing the default configuration file, you can place a configuration file into the project directory. This way, the configured package sources are valid only for the project.

## Using .NET Framework Libraries

As already mentioned earlier in the chapter, a big advantage of the .NET Standard 2.0 is the additional APIs coming from the .NET Framework. This makes it easier to move legacy .NET applications to the new .NET.

.NET Standard libraries can be used from many different .NET technologies. Of course, you can reference .NET Standard libraries from .NET Core, but also from Mono and .NET Framework projects. A WPF application can make use of a .NET Standard library. Such a scenario was already possible with libraries created with .NET Core 1.0. But now, with .NET Standard 2.0, the interop scenario is extended. You can also reference an old .NET Framework library from a .NET Standard library as long as the .NET Framework library only uses APIs available with the .NET Standard.

How is this possible? Trying such interop scenarios with earlier .NET Core versions often resulted in compilation errors—for example, the object type is defined two times. The reason for such issues can be easily explained. With older .NET technologies, such as the .NET Framework, core types such as the `object` class are defined in `mscorlib`. With newer technologies such as .NET Core, the object type is defined in `System.Runtime`. Using both, you often ended up with duplicates of objects and other core types.

.NET Standard 2.0 changed the behavior. The .NET Standard defines an API set, but not an implementation. The complete implementation of the APIs needs to be done from the .NET platform, such as .NET Framework and .NET Core. The standard is implemented using type forwarding, which is forwarding types of the standard to a concrete implementation. The new library that lists the types from the .NET Standard is `NetStandard.dll`. This library is different for every platform. `NetStandard.dll` lists the types but doesn't contain any implementation. Instead, this library contains type forwarders to the specific implementation. For example, when you add a .NET Standard library to a .NET Framework project, the `NetStandard.dll` is referenced automatically and contains a type forwarder for the `System.Console` class to the `mscorlib` assembly:

```
.class extern forwarder System.Console
.assembly extern mscorlib
}
```

Accordingly, with a .NET Core project, the NetStandard.dll contains a redirect of System.Console to the library System.Console:

```
.class extern forwarder System.Console
{
    .assembly extern System.Console
}
```

Let's see this in action by creating a legacy .NET Framework library with the class Legacy. The methods Console.Message and WindowsMessage just write output. ConsoleMessage writes output to the console. WindowsMessage, makes use of the .NET Framework library System.Windows.Forms, and opens a MessageBox. Additionally, the method ShowConsoleType gives information where the Console class is coming from (code file UsingLegacyLibs/DotnetFrameworkLib/Legacy.cs):

```
public class Legacy
{
    public static void ConsoleMessage(string message)
    {
        Console.WriteLine($"From the .NET Framework Lib: {message}");
    }

    public static void ShowConsoleType()
    {
        Console.WriteLine($"The type {nameof(Console)} is from " +
            $"{Assembly.GetAssembly(typeof(Console)).FullName}");
    }

    public static void WindowsMessage(string message)
    {
        MessageBox.Show($"Windows Forms: {message}");
    }
}
```

What you need to be pay attention to in this scenario is that the Console class is part of .NET Standard, but the MessageBox class is not. Windows Forms is specific to Windows and will not be a part of the .NET Standard.

Next, a .NET Standard Library references this .NET Framework library. You can handle this in a simple way by adding a reference to the project. The project file contains a ProjectReference to the .NET Framework library (project file UsingLegacyLibs/DotnetStandardLib/DotnetStandardLib.csproj):

```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\DotnetFrameworkLib\DotnetFrameworkLib.csproj" />
  </ItemGroup>

</Project>
```

The Wrapper class defined in the .NET Standard library just forwards the method calls to the .NET Framework library. There's no compilation error on building the .NET Standard library when referencing the .NET Framework library (code file UsingLegacyLibs/DotnetStandardLib/Wrapper.cs):

```
public class Wrapper
{
    public static void ConsoleMessage(string message) =>
        Legacy.ConsoleMessage(message);

    public static void WindowsMessage(string message) =>
        Legacy.WindowsMessage(message);

    public static void ShowConsoleType() => Legacy.ShowConsoleType();
}
```
