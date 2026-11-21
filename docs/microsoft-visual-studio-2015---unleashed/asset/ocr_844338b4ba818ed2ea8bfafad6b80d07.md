# Unit Testing ASP.NET Pages

You may need to create a unit test that calls older web code (code that is not segmented like MVC or Web API). You might also just want to create tests that call specific web pages and validate the results. Sometimes you need access to Page and Session objects in your tests, for example. In that case, you can create an ASP.NET unit test. These tests are configured to be hosted by a web server (local or IIS) and can call directly into your pages and ASP.NET environment.

To get started, add a new test project to your web solution (or create a new solution and project designed to test your website). You will also need the attribute classes found in the `Microsoft.VisualStudio.TestTools.UnitTesting.Web` namespace. No need to change your references in the unit test project. You simply need to add this `using` statement (imports in Visual Basic) to your test class file. You should now have two `using` statements related to testing, as shown here.

Click here to view code image

```
using Microsoft.VisualStudio.TestTools.UnitTesting;
using
Microsoft.VisualStudio.TestTools.UnitTesting.Web;
```

Next, you may want to set a reference from your unit test application to your website application. This ensures you can access the classes defined within the site. This includes the pages themselves and any other class files you might have in the App_Code directory or elsewhere.

You will also want to set reference to System.Web. This exposes the ASP.NET components such as Page and Session.

You define three primary attributes when creating ASP.NET unit tests: UrlToTest, HostType, and AspNetDevelopmentServerHost.

These attributes are defined as follows:

+   UrlToTest—This allows you to indicate a page that should be called for the execution of the given unit test. This page is called by the test framework, and context of that web request is available to your unit test (via the Page object). You can code against the ASP.NET environment inside your unit test as if you were writing code in a web page's code-behind file.

+   HostType—This allows you to change the host type for executing your tests to ASP.NET. You do so by passing “ASP.NET” as a string value to the attribute.

+   AspNetDevelopmentServerHost—If you are using IIS as your host, you need only set UrlToTest and HostType. If you are using the ASP.NET Development Server (that works with Visual Studio), however, you must also add the attribute AspNetDevelopmentServerHost. You pass the path to the web application as a parameter of the attribute. You also pass the name of the web application root.

Listing 8.4 shows an example of using all three attributes to define an ASP.NET unit test that runs against a local development server. Notice that you obtain a reference to the ASP.NET objects from the TestContext object's