# Solution Files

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

# Referencing Projects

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