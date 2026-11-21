
RequestedPage property. You can use this property to cast directly to the type of the requested page (in this case, ShoppingCartPage). Of course, the RequestedPage property is of type System.Web.UI.Page and therefore gives you access to objects such as Server, Session, Request, and Response.

### Listing 8.4 An ASP.NET Unit Test

Click here to view code image

```csharp
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Microsoft.VisualStudio.TestTools.UnitTesting.Web;
using System.Web.UI;
using AspNetHostedTestSample;

namespace AspNetHostedTests
{
    [TestClass]
    public class ShoppingCartTests
    {
        public TestContext TestContext { get; set; }

        [TestMethod()]
        [HostType("ASP.NET")]
        [AspNetDevelopmentServerHost("%PathToWebRoot%",
        "/AspNetHostedTestSample")]
        [UrlToTest("http://localhost:15279/ShoppingCart")]
        public void AddShoppingCartItemTest()
        {
        // ***** README: change UrlToTest to your localhost to run *****
        //get the requested page
        Page reqPage = TestContext.RequestedPage;
        Assert.IsTrue(reqPage.Title == "Shopping Cart",
        "Page title does not match.");

        //cast to actual page type
        ShoppingCart actualPage =
        (ShoppingCart)reqPage;
        Assert.IsNotNull(actualPage.Cart, "There is no cart on the page.");

        //validate cart usage
        actualPage.Cart.Add("Product 1");
        actualPage.Cart.Add("Product 2");
        Assert.IsTrue(actualPage.Cart.Count == 2,
        "Item count does not match.");
        }
    }
}
```

## Creating Ordered Tests

Visual Studio enables you to group unit tests, set their sequence of execution, and treat the results as if a single test was run. This can be useful if you need to write unit tests that are dependent on one another. For example, you might insert a record in one test and rely on that record being there in a later test. Of course, this goes against a good practice for unit testing; each test should be able to execute independently. Thankfully, you can create an ordered test that groups the individual unit tests into a new, self-contained test.

You add an ordered test to your test project by right-clicking the unit test project and selecting Add, Ordered Test. You can also select the Ordered Test template from the Add New Test dialog box.

An ordered test is simply an XML file based on the OrderedTest schema. You do not, however, need to hand-edit the XML. Instead, Visual Studio gives you the ordered test designer to help you. Figure 8.15 shows an example of this designer.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_378_0.png)

FIGURE 8.15 You add existing unit tests to an ordered test to create a new test that executes two or more tests in a specific order.

The left side of the dialog box is where you find all your tests in your solution. Tests are shown by test name. You select individual tests from the left side and use the arrow (>) in the middle to include the tests in your ordered tests. You can use the up and down arrows on the right side to change the order in which your tests execute.

The ordered test becomes its own test within your test project. You can then run it by itself or as part of a larger group. When run, Visual Studio executes each unit test in the order you defined. If any fail, the entire ordered test fails unless you have checked the Continue After Failure check box (located on the bottom of the dialog in Figure 8.15). You can view the details of the failed ordered test to see which tests passed and which failed. Figure 8.16 shows the ordered test inside the Test Explorer being run. Notice the first item (compute for negative) failed, so the other two tests in the ordered test were not run.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_379_0.png)

FIGURE 8.16 The ordered test results inside Test Explorer.

## Summary

This chapter showed how you can use the unit test framework to define test projects and create test class files using the `TestClass` attribute. Each test method should include the `TestMethod` attribute. You can also data-bind unit tests using the `DataSource` attribute class.

You can write unit tests to verify ASP.NET MVC and Web API controller classes. When doing so, you need to ensure the unit test project references the core client objects required to easily communicate with ASP.NET MVC.

You can also create unit tests that run inside of ASP.NET (either in IIS or the Visual Studio development server). An ASP.NET unit test uses the `TestContext` object to access information about the ASP.NET environment, including the executing page, session, and server variables.

Writing unit tests can lead to fewer issues found in production. Having a suite of tests for your code makes that code easier to understand and more reliable. You will also gain confidence with code changes because you will be able to tell what code was broken as a result of a change.

## Chapter 9. Refactoring Code

- Visual Studio Refactoring Basics
- Renaming Code
- Refactoring Variable Assignments
- Extract Method
- Extract Interface
- Change Signature
- Encapsulate Field

Whether or not you realize it, if you are like most developers, you are always refactoring code. Every time you change your code to reduce duplication or rename items for the sake of clarity, you are refactoring. Refactoring is simply putting a name to a common development task. The strict definition of the term is “a change made to the internal structure of software to make it easier to understand and cheaper to modify without changing its observable behavior.” That is, refactoring does not add features to the application. Instead, it improves the general maintenance of the code base.

The time to refactor your code is as you are building it. This is when you are closest to the code and thus able to quickly make these maintenance-type changes. It is much harder to let the problems linger and come back to them later. Refactoring should be part of your everyday development approach.

Refactoring is also key tenet of modern, agile development where your code base builds feature by feature to satisfy a series of tests. This can result in code that works wonderfully but does not look as though it was designed as a cohesive unit. It can create maintenance issues, duplicate code, poor conventions, and other issues. To combat these problems, you would be wise to go over the code base at frequent intervals after everything works fine. The goal is to improve the general quality of the code (remove duplication, create common interfaces, rename items, put things into logical groups, and so on) without risk.

Refactoring has been moved inside the code editor for 2015. It presents itself in the margin of the editor as a light bulb appearing as you need it. Refactoring has also been extended beyond C# to Visual Basic. These tools let you make changes to the code base without the concern of creating more problems than you are solving.

> **Note**
> 
> There are a couple of features built in to Visual Studio for refactoring database elements. We cover these in Chapter 13, “Working with Databases.”

## Visual Studio Refactoring Basics

The Visual Studio refactoring tools work to ensure that you see the promises of refactoring: increased reuse of your code, fewer rewrites, reduced duplication, and better readability. These tools work to instill confidence in the edits they make to your code. They do so by using a common refactoring engine based on the new .NET compiler platform (“Roslyn”) rather than string matching and search-and-replace. The engine and compiler work together to cover the entire code base (and its references) to find all possible changes that need to be made as part of a given Refactor operation. The engine even searches out code comments and tries to update them to reflect new type names. In addition, you can preview changes to your code before they happen. This adds further to your comfort level with the modifications these tools are making to your code.

Table 9.1 presents a high-level overview of the many Refactoring operations that are possible with the code editor. We cover each of them in detail in the coming sections. First, however, we cover some of the common elements of the refactoring process. These elements include both invoking a refactoring tool inside Visual Studio and previewing the refactoring changes as they happen.

| Tool | Description |
|---|---|
| Rename | Renames fields, properties, namespaces, methods, types, and local variables |
| Extract Method | Creates a new method using existing code within an existing method |
| Introduce Constant | Converts a “magic” number or string in your code to a constant |
| Introduce Local | Creates a local variable from an inline expression in your code |
| Inline Temporary Variable | Converts a local variable to an inline expression (opposite of introduce local) |
| Change Signature (Reorder/Remove Parameters) | Allows you to reorder/remove parameters for a given method and updates all callers |
| Encapsulate Field | Quickly creates a property from an existing field |
| Extract Interface | Creates an interface from an existing class or structure |

TABLE 9.1 Refactoring Operations Inside the Visual Studio Code Editor

## Invoking the Refactoring Tools

The refactoring tools are available directly inside the code editor. You can invoke them in several ways. First, if your cursor is positioned near code that Visual Studio thinks could or should be refactored, you will see a light bulb in the left margin of the code editor (called the Quick Actions menu). You can click on this to see your options unfold in a context-sensitive, refactoring menu. Second, you can always access Quick Actions from the editor using the shortcut “control dot” (Ctrl+.). A right-click inside your code will also take you to Quick Actions from the context menu. Finally, the Visual Studio class designer supports edits that work as refactoring.
