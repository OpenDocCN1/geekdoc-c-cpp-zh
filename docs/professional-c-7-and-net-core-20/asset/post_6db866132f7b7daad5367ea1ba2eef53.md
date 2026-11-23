
In case the project file targets multiple frameworks, you need to tell the dotnet run command which framework to use to run the app by using the option --framework. This framework must be configured with the .csproj file. With the sample application, you can see output like the following after the restore information:

```
> dotnet run --framework netcoreapp2.0
Microsoft (R) Build Engine version 15.1.548.79764 for .NET Core
Copyright (C) Microsoft Corporation. All rights reserved.

Restore completed in 20.65 ms for
C:\c\chapter\Intro\HelloWorld\HelloWorld.csproj.
Hello World!
```

On a production system, you don’t use dotnet run to run the application. Instead, you use dotnet with the name of the library:

```
> dotnet bin/debug/netcoreapp2.0/HelloWorld.dll
```

You can also create an executable, but executables are platform specific. How this is done is shown later in this chapter in the section “Packaging and Publishing the Application.”

> NOTE As you’ve seen building and running the “Hello World!” app on Windows, the dotnet tools work the same on Linux and OS X. You can use the same dotnet commands on either platform. The focus of this book is on Windows, as Visual Studio 2017 offers a more powerful development platform than is available on the other platforms, but many code samples from this book are based on .NET Core, and you will be able to run them on other platforms as well. You can also use Visual Studio Code, a free development environment, to develop applications directly on Linux and OS X. See the section “Developer Tools” later in this chapter for more information about different editions of Visual Studio.

## Creating a Web Application

You also can use the .NET Core CLI to create a web application. When you start dotnet new, you can see a list of templates available (see Figure 1-5).

![](img/f39ef1cbdb002552be11a83e02969baf_91_0.png)

FIGURE 1-5

The command

```
> dotnet new mvc -o WebApp
```

creates a new ASP.NET Core web application using ASP.NET Core MVC. After changing to the WebApp folder, build and run the program using

```
> dotnet build
> dotnet run
```

starts the Kestrel server of ASP.NET Core to listen on port 5000. You can open a browser to access the pages returned from this server, as shown in Figure 1-6.

![](img/f39ef1cbdb002552be11a83e02969baf_92_0.png)

FIGURE 1-6

## Publishing the Application

With the dotnet tool you can create a NuGet package and publish the application for deployment. Let's first create a framework-dependent deployment of the application. This reduces the files needed with publishing.

Using the previously created console application, you just need the following command to create the files needed for publishing. The framework is selected by using -f, and the release configuration is selected by using -c:

```
> dotnet publish -f netcoreapp2.0 -c Release
```

The files needed for publishing are put into the bin/Release/netcoreapp2.0/publish directory.

Using these files for publishing on the target system, the runtime is needed as well. You can find the runtime downloads and installation instructions at `https://www.microsoft.com/net/download/`.

Contrary to the .NET Framework where the same installed runtime can be used by different .NET Framework versions (for example, the .NET Framework 4.0 runtime with updates can be used from .NET Framework 4.7, 4.6, 4.5, 4.0... applications), with .NET Core, to run the application, you need the same runtime version.

> NOTE In case your application uses additional NuGet packages, these need to be referenced in the `csproj` file, and the libraries need to be delivered with the application. Read Chapter 19 for more information.

### Self-Contained Deployments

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

- `dotnet publish -c Release -r win10-x64`
- `dotnet publish -c Release -r osx.10.11-x64`
- `dotnet publish -c Release -r ubuntu-x64`

After running these commands, you can find the files needed for publishing in the Release/win10-x64/osx.10.11-x64/ubuntu-x64/publish directories. As .NET Core 2.0 is a lot larger, the size needed for publishing was growing. In these directories, you can find platform-specific executables that you can start directly without using the `dotnet` command.

> NOTE Chapter 19 gives more details on working with the .NET Core CLI and adding NuGet packages, adding projects, creating libraries, working with solution files, and more.

## USING VISUAL STUDIO 2017

Next, let's get into using Visual Studio 2017 instead of the command line. In this section, the most important parts of Visual Studio are covered to get you started. More features of Visual Studio are covered in Chapter 18, “Visual Studio 2017.”

### Installing Visual Studio 2017

Visual Studio 2017 offers a new installer that should make it easier to install the products you need. With the installer, you can select the Workloads you need for developing applications (see Figure 1-7). To cover all the chapters of the book, install these workloads:

- Universal Windows Platform development
- .NET Desktop development
- ASP.NET and web development
- Azure development
- Mobile development with .NET
- .NET Core cross-platform development

![](img/f39ef1cbdb002552be11a83e02969baf_94_0.png)

### Creating a Project

You might be overwhelmed by the huge number of menu items and the many options in Visual Studio. To create simple apps in the first chapters of this book, you need only a small subset of the features of Visual Studio. Also, this complete book covers only a part of all the things you can do with Visual Studio. Many features within Visual Studio are offered for legacy applications, as well as for other programming languages.

The first thing you do after starting Visual Studio is create a new project. Select the menu File > New > Project. The dialog shown in Figure 1-8 opens. You see a list of project items that you can use to create new projects.

![](img/f39ef1cbdb002552be11a83e02969baf_95_0.png)

FIGURE 1-8

For this book, you're interested in a subset of the Visual C# project items. With the first chapters of this book, you select the .NET Core category and the project template Console App (.NET Core). On top of the dialog shown in Figure 1-8 you can see where .NET Framework version is set. Don't be confused, this selection does not apply to .NET Core projects.

In the lower part of this dialog, you can enter the name of the application, chose the folder where to store the project, and enter a name for the solution. Solutions can contain multiple projects.

Clicking the OK button creates a “Hello World!” application.

![](img/f39ef1cbdb002552be11a83e02969baf_95_1.png)

FIGURE 1-9

### Working with Solution Explorer

In the Solution Explorer (see Figure 1-9), you can see the solution, the projects belonging to the solution, and the files in the project. You can select a source code file you can get into the classes and class members.
