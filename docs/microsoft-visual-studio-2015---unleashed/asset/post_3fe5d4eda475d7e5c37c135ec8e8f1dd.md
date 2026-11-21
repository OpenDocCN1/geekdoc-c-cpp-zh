
![](img/505bcd46a30c0c14db2ecd47c17ee6c5_370_0.png)

FIGURE 8.9 Data-driven unit tests results in Test Explorer.

### Note

You may want to store your data source connection in a configuration file (App.config). The unit test framework supports this scenario. For a walkthrough, see “Using a Configuration File to Define a Data Source” inside MSDN.

## Testing Web Applications

Modern web applications separate user experience markup from the code that responds to requests and serves views to the user. This separation makes web code much more testable (as opposed to code files mixed with markup and server-side code). As an example, the ASP.NET Model-View-Controller (MVC) and web application programming interface (API) models use controllers as C# classes to respond to Hypertext Transfer Protocol (HTTP) requests and return results. This structure makes writing unit tests against controller classes a straightforward process.

There are times, however, when you need to write tests against actual pages running on the web server. Visual Studio supports this scenario, too, allowing you to write tests that have access to the server state, such as Page and Session. This section takes a look at both scenarios. For more information on writing web applications, see Part V of this book, “Building Web Applications”.

### Unit Testing MVC and Web API Projects

The ASP.NET MVC and Web API project templates include the option to create a unit test project associated with your web project. When you create a new web project (File, New Project), Visual Studio launches the unified web application creation dialog, as shown in Figure 8.10. Notice the Add Unit Tests option in the lower left. Checking this box for the MVC and Web API templates ensures that a companion unit test project is created with all the proper references (including a reference to your web application).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_371_0.png)

FIGURE 8.10 You can include a unit test project with your ASP.NET application.

Notice in Figure 8.10 that we are starting with an empty web project configured for Web API. We are also creating a test project for testing the controller classes we create for the Web API application. As an example, imagine our Web API exposes methods for accessing an invoice object similar to what was discussed earlier in this chapter. Let's take a look at the Web API code and the unit test.

### Note

> This section assumes you are familiar with ASP.NET MVC/Web API. If not, please check Chapters 17, “Building Modern Websites with ASP.NET 5” and 19, “Building and Consuming Services with Web API and WCF.”

#### The Web API Model and Controller

Before writing the unit test, we must have something to test. In this example, we get started by adding a model to the Web API project. You can do so by navigating to the project in Solution Explorer and right-clicking the Models folder. Here we choose Add, New Item. From the New Item dialog, we select a class and name it Invoice. We then write code to represent the invoice object and invoice line items as shown in Figure 8.11. (You can get this code as a sample from the book download.)

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_372_0.png)

FIGURE 8.11 The Invoice model used by the sample Web API application.

The next step is to write a controller for serving up HTTP web services around the invoice model. The public members of this controller will be exposed as services for HTTP clients such as browsers, mobile devices, and desktop applications.

To get started, inside Solution Explorer, right-click the Controllers folder and choose Add, Controller. This will launch the Add Scaffold dialog; from here, we choose the Web API empty controller. This will create a simple controller class that inherits from System.Web.Http.ApiController.

We now need to add HTTP services for accessing the invoice. In this example, we will create two services: GetInvoice and GetInvoiceLineItems. Both services use an internal method to simulate (with a switch statement) looking up these domain items from a database. Figure 8.12 shows the two services and the stubs for the private lookup methods. These are typical, albeit simple, web services you would create using Web API. (Again, see Chapter 19 for details.)

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_373_0.png)

FIGURE 8.12 The Invoice model used by the sample Web API application.

#### The Controller Unit Test

Before we can create a unit test for the Web API controller, we must install and reference key components of the Web API. Visual Studio did not automatically do these tasks for us in the version of the project we created (Empty, Web API + unit tests). We can accomplish this task through NuGet.

Right-click Reference under the unit test project inside Solution Explorer and choose Manage NuGet Packages. This will launch the NuGet Package Manager as shown in Figure 8.13. Here we search for the Web API package by typing asp.net web api into the search box (upper-right of Figure 8.13). Next, select Microsoft.AspNet.WebApi.Core and choose Install.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_374_0.png)

FIGURE 8.13 Install AspNet.WebApi.Core inside the unit test project from NuGet.

We can verify the installation by confirming the new references were added to the project. Notice that most of these reference match those in the Web API project. This ensures you can create a client that accesses the same types the controller uses. We use NuGet (versus setting Framework references) to get a matching version of the Web API libraries installed in the test project. For instance, if you right-click a reference and look at the Properties dialog, you will notice that version numbers match between the two projects.

The test method can now be written. In this example, we first rename the test class to WebApiInvoiceTest. Next, we add a using statement to the top of the class for System.Web.Http.Results. This allows us to use the OkNegotiatedContentResult class when calling GetInvoice. It also allows us to strongly type the results to the Invoice class from the model. We access these results through the object's Content property (as shown in the final assertion in Listing 8.3).

### LISTING 8.3 The Unit Test Method for Testing the Web API Controller

Click here to view code image

```
using System;
using System.Web.Http;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System.Web.Http.Results;

namespace TestWebApi.Tests
{
    [TestClass]
    public class WebApiInvoiceTest
    {
        [TestMethod]
        public void VerifyInvoiceTotal()
        {
            int invoiceId = 1500;

            //create controller instance for testing
            var controller = new Controllers.InvoiceController();

            //get an invoice
            var invoice =
            controller.GetInvoice(invoiceId) as
            OkNegotiatedContentResult<Models.Invoice>;

            //get the invoice line items
            var lineItems =
            controller.GetInvoiceLineItems(invoiceId);

            //verify the invoice total matches the
            total of line items
            double verifyTotal = 0;
            foreach (var item in lineItems)
            {
                verifyTotal += item.Price * item.Quantity;
            }

            //assert results of test
            Assert.AreEqual(invoice.Content.Total, verifyTotal);
        }
    }
}
```

Notice that the TestMethod works the same as the other unit test methods we wrote earlier in the chapter. The big wrinkles here are using the Web API core for creating the client to access the controller and the objects inside System.Web.Http.Results for dealing with HTTP results from the service. Figure 8.14 shows the results of the test running inside Visual Studio.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_375_0.png)

FIGURE 8.14 The test method calling the Web API controller and succeeding.

### Unit Testing ASP.NET Pages

You may need to create a unit test that calls older web code (code that is not segmented like MVC or Web API). You might also just want to create tests that call specific web pages and validate the results. Sometimes you need access to Page and Session objects in your tests, for example. In that case, you can create an ASP.NET unit test. These tests are configured to be hosted by a web server (local or IIS) and can call directly into your pages and ASP.NET environment.

To get started, add a new test project to your web solution (or create a new solution and project designed to test your website). You will also need the attribute classes found in the `Microsoft.VisualStudio.TestTools.UnitTesting.Web` namespace. No need to change your references in the unit test project. You simply need to add this `using` statement (imports in Visual Basic) to your test class file. You should now have two `using` statements related to testing, as shown here.

Click here to view code image

```
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Microsoft.VisualStudio.TestTools.UnitTesting.Web;
```

Next, you may want to set a reference from your unit test application to your website application. This ensures you can access the classes defined within the site. This includes the pages themselves and any other class files you might have in the App_Code directory or elsewhere.

You will also want to set reference to System.Web. This exposes the ASP.NET components such as Page and Session.

You define three primary attributes when creating ASP.NET unit tests: UrlToTest, HostType, and AspNetDevelopmentServerHost.

These attributes are defined as follows:

- UrlToTest—This allows you to indicate a page that should be called for the execution of the given unit test. This page is called by the test framework, and context of that web request is available to your unit test (via the Page object). You can code against the ASP.NET environment inside your unit test as if you were writing code in a web page's code-behind file.

- HostType—This allows you to change the host type for executing your tests to ASP.NET. You do so by passing “ASP.NET” as a string value to the attribute.

- AspNetDevelopmentServerHost—If you are using IIS as your host, you need only set UrlToTest and HostType. If you are using the ASP.NET Development Server (that works with Visual Studio), however, you must also add the attribute AspNetDevelopmentServerHost. You pass the path to the web application as a parameter of the attribute. You also pass the name of the web application root.

Listing 8.4 shows an example of using all three attributes to define an ASP.NET unit test that runs against a local development server. Notice that you obtain a reference to the ASP.NET objects from the TestContext object's
