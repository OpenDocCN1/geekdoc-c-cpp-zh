services and the stubs for the private lookup methods. These are typical, albeit simple, web services you would create using Web API. (Again, see Chapter 19 for details.)

![](bbox=[0.123, 0.128, 0.879, 0.535])

FIGURE 8.12 The Invoice model used by the sample Web API application.

# The Controller Unit Test

Before we can create a unit test for the Web API controller, we must install and reference key components of the Web API. Visual Studio did not automatically do these tasks for us in the version of the project we created (Empty, Web API + unit tests). We can accomplish this task through NuGet.

Right-click Reference under the unit test project inside Solution Explorer and choose Manage NuGet Packages. This will launch the NuGet Package Manager as shown in Figure 8.13. Here we search for the Web API package by typing asp.net web api into the search box (upper-right of Figure 8.13). Next, select Microsoft.AspNet.WebApi.Core and choose Install.