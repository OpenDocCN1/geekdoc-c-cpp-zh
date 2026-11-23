language features for the reference semantics are covered. This section concludes with a tour through many Visual Studio 2017 features. You also learn foundations of Docker as well as how Visual Studio 2017 supports Docker out of the box.

# Part II: .NET Core and the Windows Runtime

Chapters 19 to 29 cover topics from .NET Core and the Windows Runtime that are independent of application types. This section starts with creating libraries and NuGet packages in Chapter 19, “Libraries, Assemblies, Packages, and NuGet.” You learn how to use the .NET Standard in the best way.

Dependency injection (DI) is used with .NET Core no matter where you look: services are injected with Entity Framework Core and ASP.NET Core. ASP.NET Core MVC uses hundreds of services, DI makes it easy to use the same code across WPF, UWP, and Xamarin. Chapter 20, “Dependency Injection,” is dedicated to the foundations of DI, and you also learn advanced features from the Microsoft.Extensions.DependencyInjection DI container, including adapting non-Microsoft containers. Many of the other chapters use DI as well.

Chapter 21, “Tasks and Parallel Programming,” covers parallel programming using the Task Parallel Library (TPL) as well as various objects for synchronization.

In Chapter 22, “Files and Streams,” you read about accessing the file system and reading files and directories. You learn about using both streams from the System.IO namespace and streams from the Windows Runtime for programming Windows apps.

Chapter 23, “Networking,” covers the core foundation of networking using sockets, as well as using higher-level abstractions like the HttpClient.

Chapter 24, “Security,” makes use of streams when you learn about security and how to encrypt data and allow for secure conversion. This chapter also covers some topics you need to know when creating web applications, such as issues with SQL injection and Cross-Site Request Forgery attacks.

Chapters 25 and 26 show you how to access the database. Chapter 25 uses ADO.NET directly, explains transactions, and covers using ambient transactions with .NET Core. Chapter 26 goes through all the new features offered by Entity Framework Core 2.0. EF Core 2.0 has many features that were not available with the older Entity Framework 6.x technology.

In Chapter 27, “Localization,” you learn to localize applications using techniques that are important both for Windows and web applications.

When you’re creating functionality with C# code, don’t skip the step of creating unit tests. It takes more time in the beginning, but over time you’ll see advantages when you add functionality and maintain code. Chapter 28, “Testing,” covers creating unit tests, including Live Unit Testing with Visual Studio 2017, web tests, and coded UI tests.

Finally, Chapter 29, “Tracing, Logging, and Analytics,” covers the logging facility from .NET Core as well as using Visual Studio App Center for analytic information.

# Part III: Web Applications and Services

In this section you look at web applications and services. You should start this section with Chapter 30, “ASP.NET Core,” to give you the foundation of ASP.NET Core. Creating web applications with the MVC