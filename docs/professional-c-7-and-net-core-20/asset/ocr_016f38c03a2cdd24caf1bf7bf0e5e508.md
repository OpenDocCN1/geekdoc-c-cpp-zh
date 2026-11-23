# SUMMARY

This chapter described the features of the Web API using ASP.NET Core. This technology offers an easy way to create services that can be called from any client—be it JavaScript or a .NET client—with the help of the HttpClient class. Either JSON or XML can be returned, but nowadays JSON is the preferred format.

Dependency injection was already used in several chapters of this book, particularly in Chapter 20, “Dependency Injection.” In this chapter you’ve seen how easy it is to replace a memory-based repository using a dictionary with a repository by making use of EF Core.

This chapter also introduced you to OData, with which it’s easy to reference data in a tree using resource identifiers.

Besides using ASP.NET Core to host the Web API, you’ve also used the same services created earlier with Azure Functions. Services have been implemented independent of a hosting technology, and thus it was an easy task to create a small façade and host the services from Azure Functions, which offer a different cost model when hosting a Web API on Microsoft Azure.

The next chapter is the start of Part IV of the book and is the first chapter of several that cover how to use XAML to create Windows apps.