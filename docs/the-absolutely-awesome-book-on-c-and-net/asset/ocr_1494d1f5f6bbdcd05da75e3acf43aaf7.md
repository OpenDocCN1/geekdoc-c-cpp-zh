Unfortunately, new providers are required for .NET Core. Initially only SQL Server provider is available. No support for SQL Server spatial types and SQL Server Compact is available or planned.

A new version of Entity Framework Core is also included with .NET Core 3.0.

Among its new features, the most important are the improvements to LINQ which make it more robust and more efficient because larger parts of the queries are now executed on the database server instead of in the client application. As part of this change, client-side evaluation of queries as fallback when server-side query generation fails, was removed. Only the projection from the final Select part of the query might still be executed on the client.

This can break existing applications. Therefore, full testing of existing applications is required when upgrading to Entity Framework Core 3.0.

Additionally, Entity Framework Core 3.0 now includes support for Cosmos DB (implemented against its SQL API) and takes advantage of new language features in C# 8.0 (asynchronous streams). As a result, it can't be used with the .NET framework or older versions of .NET Core anymore.

ASP.NET Core is probably the most widely used application model in .NET Core as all types of web applications and services are based on it. Like Entity Framework Core, its latest version works only in .NET Core 3.0 and isn't supported in .NET framework.

To make applications smaller by default and reduce the number of dependencies, several libraries were removed from the basic SDK and must now be added manually when needed:

+   Entity Framework Core must now be added to the project as a standalone NuGet package. A different data access library can be used instead.

+   Roslyn was used for runtime compilation of views. This is now an optional feature which can be added to a project using the Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation NuGet package.

+   JSON.NET as the library for serializing and deserializing JSON has been replaced with a built-in JSON library with focus on high performance and minimal memory allocation. JSON.NET can still be installed into the project and used instead.

Endpoint routing which was first introduced in .NET Core 2.2 has been improved