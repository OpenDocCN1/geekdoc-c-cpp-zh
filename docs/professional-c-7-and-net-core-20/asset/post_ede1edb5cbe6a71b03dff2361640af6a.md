
attributes such as AssemblyCompanyNameAttribute, AssemblyConfigurationAttribute, AssemblyDescriptionAttribute, AssemblyFileVersionAttribute, and others.

![](img/f39ef1cbdb002552be11a83e02969baf_612_0.png)

Assembly metadata that describes the application can be configured using Visual Studio; select Package in the Project Properties (see Figure 19-4).

Of course, you can also directly edit the project file (code file ConsoleApp/ConsoleApp.csproj):

```
<Project Sdk="Microsoft.NET.Sdk">

<PropertyGroup>
<OutputType>Exe</OutputType>
<TargetFramework>netcoreapp2.0</TargetFramework>
<Authors>Christian Nagel</Authors>
<Company>CN innovation</Company>
<AssemblyName>MyAppCSharp</AssemblyName>
<Description>Sample App for Professional C#</Description>
<Copyright>Copyright (c) CN innovation</Copyright>
<PackageProjectUrl>https://github.com/ProfessionalCSharp
</PackageProjectUrl>
<RepositoryUrl>https://github.com/ProfessionalCSharp/ProfessionalCSharp7
</RepositoryUrl>
<RepositoryType>git</RepositoryType>
<PackageTags>Wrox Press, Sample, Libraries</PackageTags>
</PropertyGroup>

</Project>
```

> NOTE With previous projects, such metadata information was typically added to the file AssemblyInfo.cs by adding this information with global C# attributes. You can still do it this way, but then you need to configure the .csproj file to not automatically generate the attributes.

![](img/f39ef1cbdb002552be11a83e02969baf_613_0.png)

FIGURE 19-4

## CREATING LIBRARIES

You can use shared code by creating libraries. With Visual Studio 2017, you’ve many options to create libraries, as shown here:

- Class Library (.NET Core)
- Class Library (.NET Standard)
- Class Library (.NET Framework)
- WPF Custom Control Library (.NET Framework)
- WPF User Control Library (.NET Framework)
- Windows Forms Control Library (.NET Framework)
- Class Library (Universal Windows)
- Class Library (Legacy Portable)
- Shared Project

The Shared Project listed is not really a class library, but you can use it for sharing code from multiple projects. See section “Using Shared Projects” later in this chapter for more information.

The class libraries identified with .NET Framework in the preceding list are meant to be used with .NET Framework applications, and they can have specific restrictions. The WPF User Control Library and WPF Custom Control Library can be used only from WPF applications. Similarly, the Windows Forms Control Library can be used only from Windows Forms applications.

Class Library (Legacy Portable) already has legacy in its name. This project template, which was originally known as Portable Class Library (PCL) shouldn’t be used with new applications. This library enables you to share code between different technologies, such as sharing code between Silverlight, WPF, Xamarin, .NET Core, and so on. Depending on the platform and version selection, different APIs are available. The more platforms and the older the version chosen, the fewer APIs are available. As more and more platforms have been added, this increased the complexity of the definitions and also increased complexity on using portable libraries from portable libraries.

.NET Standard provides a replacement for portable libraries.

## .NET Standard

The .NET Standard makes a linear definition of APIs available, which is different than the matrix definition with APIs that was available for portable libraries. Every version of the .NET Standard adds APIs, and APIs are never removed.

The higher the version of the .NET Standard, the more APIs you can use. However, the .NET Standard doesn’t implement the APIs; it just defines the APIs that need to be implemented by a .NET platform. This can’t be compared to interfaces and concrete classes. An interface just defines a contract for members that need to be implemented by a class. With the .NET Standard, the .NET Standard specifies what APIs need to be available, and a .NET platform—supporting a specific version of the standard—needs to implement these APIs.

You can find which APIs are available with which standard version, as well as the differences between the standards, at https://github.com/dotnet/standard/tree/master/docs/versions.

Every version of the .NET Standard adds APIs to the standard:

- .NET Standard 1.1 added 2,414 APIs to .NET Standard 1.0.
- Version 1.2 added just 46 APIs.
- With 1.3, 3,314 APIs were added.
- Version 1.4 added only 18 Cryptography APIs.
- Version 1.5 mainly enhanced reflection support and added 242 APIs.
- Version 1.6 added more Cryptography APIs and enhanced regular expressions with a total of 146 additional APIs.

With .NET Standard 2.0, Microsoft made a big investment to make it easier to move legacy applications to .NET Core. With this new version, 19,507 APIs have been added. Not all of these APIs were new. Some were already implemented with .NET Framework 4.6.1. For example, old APIs like DataSet, DataTable, and others are now available with the .NET Standard. This was a move to make it easy to bring legacy applications to the .NET Standard. A huge investment was needed for .NET Core, because .NET Core 2.0 implements the .NET Standard 2.0.

What APIs are not in the standard and never will be? Platform-specific APIs are not expected to be part of the .NET Standard. For example, Windows Presentation Foundation (WPF) and Windows Forms define Windows-specific APIs that will not make it into the standard. You can, however, create WPF and Windows Forms applications and use .NET Standard libraries from there. You cannot create .NET Standard libraries that contain WPF or Windows Forms controls.

New APIs that are tested are coming first to .NET Core. As soon as the APIs stabilize, there’s a good chance they will be available with a future version of the .NET Standard.

Let’s get into more details on the platform support of .NET Standard. If you need to support Windows Phone Silverlight 8.1, you need to restrict your library to the APIs that are available with .NET Standard 1.0. Of course, nowadays there’s typically no need to support any Silverlight version. Let’s get into more important .NET platforms.

For using libraries from the Universal Windows Platform, you need to pay attention to what build number you want to support. If you’re supporting only the Fall Creators Update of Windows 10, you can already use .NET Standard 2.0. For supporting the Creators Update and older Windows 10 builds, you just can go up to .NET Standard 1.4. Newer versions are not possible in such cases. If you create a library containing ASP.NET Core 1.1 controllers, the library needs to be version 1.6 of the standard.

> NOTE To support the most platforms possible, you need to select a lower .NET Standard version. To have more APIs available, select a higher .NET Standard version.

## Creating a .NET Standard Library

To create a .NET Standard library, you can use the .NET Core CLI tools with the command

```
dotnet new classlib
```

Using the .NET Core 2.0 CLI tools, this creates a library with this csproj definition (code file UsingLibs/SimpleLib/SimpleLib.csproj):

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
  </PropertyGroup>
</Project>
```

You can change the version of the .NET Standard library by changing the TargetFramework element. From Visual Studio, you can use the Application Settings of the Project Properties to change the .NET Standard version (see Figure 19-5).

![](img/f39ef1cbdb002552be11a83e02969baf_615_0.png)

FIGURE 19-5

## Solution Files

When you work with multiple projects (for example, a console application and a library), it's helpful to work with solution files. With the newer versions of the .NET Core CLI tools, you can use solutions from the command line as well as using them from Visual Studio. For example,

```
> dotnet new sln
```

creates a solution file in the current directory.

Using the dotnet sln add command, you can add projects to the solution file:

```
dotnet sln add SimpleLib/SimpleLib.csproj
```

The project files are added to the solution file as shown in the following snippet (solution file UsingLibs\UsingLibs.sln):

```
Microsoft Visual Studio Solution File, Format Version 12.00
# Visual Studio 15
VisualStudioVersion = 15.0.26124.0
MinimumVisualStudioVersion = 15.0.26124.0
Project("{FAE04EC0-301F-11D3-BF4B-00C04F79EFBC}") = "SimpleLib", "SimpleLib\SimpleLib.csproj", "{F4B94022-3C01-404A-921A-81AC3906F228}"
EndProject
Project("{FAE04EC0-301F-11D3-BF4B-00C04F79EFBC}") = "ConsoleApp", "ConsoleApp\ConsoleApp.csproj", "{3186F8BA-0C8C-4277-A9E9-19D4FDBE1A7A}"
EndProject
Global
...
# ...
```

When you're using Visual Studio, you can select the solution in the Solution Explorer to add new projects. From the context menu, select Add and then select Existing Project to add existing projects.

## Referencing Projects

You can reference a library by using the dotnet add reference command. The current directory just needs to be positioned in the directory of the project where the library should be added:

```
dotnet add reference ..\SimpleLib\SimpleLib.csproj
```

The reference is added using the ProjectReference element in the csproj file (project file UsingLibs/ConsoleApp/ConsoleApp.csproj):

```
<Project Sdk="Microsoft.NET.Sdk">
    <ItemGroup>
        <ProjectReference Include="..\SimpleLib\SimpleLib.csproj" />
    </ItemGroup>
    <PropertyGroup>
        <OutputType>Exe</OutputType>
        <TargetFramework>netcoreapp2.0</TargetFramework>
    </PropertyGroup>
</Project>
```

Using the Solution Explorer in Visual Studio, you can add projects to other projects by selecting the Dependencies node and then selecting the Add Reference command from the Project menu. This dialog box shown in Figure 19-6 opens.
