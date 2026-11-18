Because the application has been pre-compiled to run on a specific type of machine, it no longer relies on .NET components. But there are also some .NET components that actually prevent the code to be compliable into a fully native application. To make your .NET application work with NativeAOT if it needs to be trimmed.

Luckily, there is a feature that has been added to the .NET 7 project templates that make the process of trimming the libraries easy. All we need to do is add the following entry to the project file markup:

```
<IsTrimmable>true</IsTrimmable>
```

The complete content of the .csproj file may look as follows:

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net7.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <LangVersion>preview</LangVersion>
    <Nullable>enable</Nullable>
    <IsTrimmable>true</IsTrimmable>
  </PropertyGroup>
</Project>
```

# Central package manager

The central package manager is a new feature that has been added to the NuGet package management system. This is a feature that allows us to easily manage common dependencies for multiple projects in complex solutions.

To enable this feature, you will need to create a Directory.Packages.props file inside your solution. This file will contain XML with the Project root element. You will need to then have the following markup inside this element to enable the central package manager:

```
<PropertyGroup>
  <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
</PropertyGroup>
```

Then, you can have ItemGroup element that will contain references to each individual package you want to use in your projects. This will be represented by PackageVersion element, which will be added in the following format: