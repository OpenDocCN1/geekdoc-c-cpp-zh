```
static void Main(string[] args)
{
    var messages = new Messages();
    Console.WriteLine(messages.Hello(".NET Framework"));
    Console.ReadLine();
}
}
```

As expected, the following message will be written to the console when you run the application:

Hello .NET Framework from .NET Standard!

To consume the common .NET Standard library from a .NET Core application, you need to follow similar steps. Add a new project to the solution based on the Console App (.NET Core) project template. Again, add the .NET Standard library as a project reference to the project. In this case we will get two errors if the targeted .NET Core version doesn't support the library's version of .NET Standard.

```
Project CommonLibrary is not compatible with netcoreapp1.1
(.NETCoreApp,Version=v1.1). Project CommonLibrary supports: netstandard2.0
(.NETStandard,Version=v2.0)

Project '.\\CommonLibrary\\CommonLibrary.csproj' targets 'netstandard2.0'. It cannot be
referenced by a project that targets '.NETCoreApp,Version=v1.1'.
```

.NET Standard 2.0 is only supported from .NET Core 2.0. When creating a new .NET Core project in Visual Studio 2017, the highest available version will be used by default. It can be changed by using the Target framework dropdown in the Application tab of project properties.

The code for our console application will remain almost identical:

```
using CommonLibrary;
using System;
namespace NetCoreApp
{
    class Program
    {
```