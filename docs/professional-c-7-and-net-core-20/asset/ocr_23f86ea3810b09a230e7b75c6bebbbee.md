# Creating the Application

The dotnet tools offer an easy way to create a “Hello World!” application. Just enter this command:

```
dotnet new console --output HelloWorld
```

This command creates a new HelloWorld directory and adds the source code file Program.cs and the project file HelloWorld.csproj. Starting with .NET Core 2.0, this command also includes a dotnet restore where all NuGet packages are downloaded. To see a list of dependencies and versions of libraries used by the application, you can check the file project.assets.json in the obj subdirectory. Without using the option --output (or -o as shorthand), the files would be generated in the current directory.

The generated source code looks like the following code snippet (code file HelloWorld/Program.cs):

```
using System;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
        }
    }
}
```

Since the 1970s, when Brian Kernighan and Dennis Ritchie wrote the book The C Programming Language, it’s been a tradition to start learning programming languages using a “Hello World!” application. With the .NET Core CLI, this program is automatically generated.

Let’s get into the syntax of this program. The Main method is the entry point for a .NET application. The CLR invokes a static Main method on startup. The Main method needs to be put into a class. Here, the class is named Program, but you could call it by any name.

Console.Writeline invokes the Writeline method of the Console class. You can find the Console class in the System namespace. You don’t need to write System.Console.Writeline to invoke this method; the System namespace is opened with the using declaration on top of the source file.

After writing the source code, you need to compile the code to run it.

The created project configuration file is named HelloWorld.csproj. Compared to older csproj files, the new project file is reduced to a few lines with several defaults:

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
</Project>
```

With the project file, the OutputType defines the type of the output. With a console application, this is Exe. The TargetFramework specifies the framework and the version that is used to build the application. With the sample project, the application is built using .NET Core 2.0. You can change this element to TargetFramework and specify multiple frameworks, such as netcoreapp2.0;net47 to build applications both for .NET Framework 4.7 and .NET Core 2.0 (project file HelloWorld/HelloWorld.csproj):

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.0;net47</TargetFramework>
  </PropertyGroup>
</Project>
```