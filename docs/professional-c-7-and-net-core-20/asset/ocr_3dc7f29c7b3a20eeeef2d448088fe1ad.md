This shows up with a condition based on the target framework in the project file as shown:

```
```xml
<ItemGroup Condition=" '$(TargetFramework)' == 'net47' ">
  <PackageReference Include="SampleLib" Version="1.2.0" />
  <ItemGroup>
```
```

With the sample application, the same package is needed, but different assemblies from the package need to be selected. This is done automatically based on the project, and the package just needs to be added to the project. The complete project file for the console application is shown here (project file CreateNuGet/ DotnetCaller/DotnetCaller.csproj):

```
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.0;net47</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="SampleLib" Version="1.2.0" />
  </ItemGroup>
</Project>
```
```

Building the console application creates multiple binaries that contain references to different libraries.

```
> dotnet run --framework net47
```

results in the output

.NET 4.7

Using the .NET Core variant

```
> dotnet run --framework netcoreapp2.0
```

results in this output

.NET Standard 2.0

Be aware that selecting a different .NET Framework version, such as .NET 4.6.1, also results in .NET Standard 2.0. This is because the library built with .NET Framework 4.7 is not compatible with .NET 4.6.1 (only newer versions of .NET Framework are), but .NET 4.6.1 is compatible with .NET Standard 2.0, so this library matches.

# # NuGet Packages with Visual Studio

Visual Studio 2017 allows you to create packages. In the Solution Explorer, when you select the project, you can open the context menu and select Pack to create a NuGet package. In the Project properties of the Package settings, you can also select to create a NuGet package on every build. This is probably overkill if you don’t plan to distribute packages on every build. However, with this setting you should configure the package metadata as well as the assembly and package version (see Figure 19-9).

You can use packages within Visual Studio by selecting Dependencies in the Solution Explorer, opening the context menu, and selecting Manage NuGet Packages. This opens the NuGet Package Manager (see Figure 19-10) where you can select the package sources (including the packages from the local folder if you configured this via clicking on the Settings icon). You can browse the available packages, see the packages installed with the project, and check whether updates of packages are available.