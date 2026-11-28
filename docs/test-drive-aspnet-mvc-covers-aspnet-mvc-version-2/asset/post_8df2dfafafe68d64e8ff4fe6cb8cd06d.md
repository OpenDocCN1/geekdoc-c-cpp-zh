
you can manipulate directly the HttpRequest and HttpResponse classes, linking you into the input and output of a web request.

For example, say we want to output an HTML fragment, like in Section 5.1, Directing to Different Content Types with ActionResults, on page 96, as an EmptyResult. We access the class HttpResponse inside our controller's action like Response.Write("<p>HTML fragment</p>"). Because MVC does a good job abstracting requests and responses from us, we are not going to touch them inside a controller most of the time. The significant classes inside HttpContext that we'll learn to use are HttpSessionState and the IPrincipal user.

In the previous section, we used IPrincipal without even knowing it. Every time a user authenticates, their information goes in the HttpContext under the property User. The user is stored in a class that implements IPrincipal, and in the case of form authentication is stored as a GenericPrincipal. This class holds the user's name and all of the roles the user belongs to. Accessing a user's information within a controller through the User looks like this:

```
Download controllers/SomeController.cs

public class SomeController : Controller
{
    public ActionResult DisplayUserInfo()
    {
        ViewData["UserName"] = User.Identity.Name;
        return View();
    }
}
```

Notice how we had to drop down one level deeper into UserIdentity to get the user's login name. This is because all IPrincipals have an Identity embedded inside them. The Identity is who you are. Your IPrincipal is what you have access to (see the Joe Asks... on page 105).

Now let's test-drive access to the User property.

## Test-Driving Authorization

We want to display "<username>'s Todos" on the to-do page. In the previous section, we set User.Identity.Name to ViewData("UserName") so we could display the name of the logged-in user. Let's test-drive this.

We first need to write a test to validate that the username is set to a logged-in user and then check that ViewData("UserName") is assigned to that user's name.

## Forms Authentication vs. Windows Authentication

In the previous section, we covered Forms authentication, the default for MVC applications. Another popular authentication is Windows authentication, which uses who you've logged into your Windows machine as, as opposed to entering information on the website. Most .NET Intranet applications use Windows to handle authentication, because it saves employees time re-entering their credentials. You can turn on Windows authentication by changing the Web.config file from this:

```
<authentication mode="Forms"/>
```

to this:

```
<authentication mode="Windows"/>
```

Our unit test would look like this:

```
[Test]
public void Should_Set_Logged_In_User_To_ViewData()
{
    var todoController = new TodoController();
    todoController.HttpContext.User = new GenericPrincipal(new GenericIdentity("Jonathan"), null);
    var result = (ViewResult) todoController.Index();
    Assert.AreEqual("Jonathan", result.ViewData["UserName"]);
}
```

The test compiles, but there is a big problem here when we run the test. We get a NullReferenceException on line 7 because the HttpContext is null. Trying to set the HttpContext results in another stumbling block: it has no setter property. The only option we have is to stub out this object, but instead of doing this ourselves, our friends at MVCContrib have already done the heavy lifting for us.

## Using MVCContrib's TestControllerBuilder to Test Controllers

Before we can improve our test, we'll need to install MVCContrib. There are two dynamic link libraries (DLLs) that we need to reference in our project from the download: MVCContrib.TestHelper.dll and RhinoMocks.dll. Rhino Mocks is an open source mocking and stubbing framework that

## Joe Asks...

### Why Stub Your Objects?

Stub objects, also known as stubs, are non-production imitations of the real object. They are useful when testing components in isolation—in this case separating HttpContext from TodoController, when we cannot easily create the dependent class. Since HttpContext exists only within the web server container, we use a stub that acts like it in its place. This lets us test TodoController without having to start up a web server.

is popular in .NET. MVCContrib's TestHelper library provides a few shortcuts in writing our assertions. It has its own extension method to the ActionResult to allow us to test the result without having to do the casting that we have up until now. For example, once these libraries are imported, the assertion we've used until now—var result = (ViewResult) todoController.Index()—can be replaced with todoController.Index().AssertViewRendered().

One of the most important components to MVCContrib is having access to a stub of HttpContext. To implement the test, we will have to use the crucial class TestControllerBuilder, which instruments our controller so that we can access the HttpContext. We add the TestControllerBuilder to the test that was failing by doing the following:

```
[Test]
public void Should_Set_Logged_In_User_To_ViewData()
{
    var todoController = new TodoController();
    var builder = new TestControllerBuilder();
    builder.InitializeController(todoController);
    builder.HttpContext.User =
        new GenericPrincipal(
        new GenericIdentity("Jonathan"), null);
    Assert.AreEqual("Jonathan",
        todoController.Index().
        AssertViewRendered().ViewData["UserName"]);
}
```

Notice that on line 6, we call InitializeController(Controller controller) to set up the stub on HttpContext. Instead of setting the context on the TodoController itself, we set it on the builder. This gets rid of the null exception and allows us to add to the controller code to make this pass:

```
Download controllers/TodoController.cs

public ActionResult Index()
{
    ViewData["UserName"] = User.Identity.Name;
    ViewData.Model = Todo.ThingsToBeDone;

    return View();
}
```

Here we add the username to the ViewData from the HttpContext.

The assertion now passes because this code makes it work. Using AssertViewRendered(), an extension method of MVCContrib's TestHelper library, saves us from doing the casting. There are other useful extensions, including the AssertActionRedirect(), which replaces our usage of casting an ActionResult as a RedirectToRouteResult. Both of these clarify our tests and ultimately make them easier to write.

With the test passing, it's now time to add a little code to the /View/Todo/Index.aspx to finish off this feature. Here is a snippet of what that looks like:

```
Download controllers/New_Todo.aspx

<%@ Content ID="Content2"
    ContentPlaceHolderID="MainContent" runat="server" %>

<h2><%= ViewData["UserName"] %>'s Todos</h2>

// ... rest of file remains the same
```

The view code is modified slightly to render the user's name right into the page heading. It's a better practice to only retrieve ViewData instead of directly accessing the Session, because it keeps other components out of the view.

The HttpContext is now fully testable using MVCContrib. We can move on to using it to implement some new functionality needed in our application that requires the use of HttpSessionState.

## Adding a Summary of Activity Using the Session

You can access the HttpSessionState through the Session property inside any controller. Sessions are useful for storing information between requests about the same user. For example, a shopping cart with a

## When Open Source Doesn't Apply

Sometimes we encounter a corporate policy or specific legal requirement that prevents us from using open source. Although this can be frustrating from a developer's point of view, we have to try to understand the business reason. Not all open source projects are equal in terms of recognition. For example, NUnit is widely accepted, whereas MVCContrib is relatively new to market.

Many open source projects do not have official vendor support. Often it's just a couple of developers coding in their spare time, and companies pay licenses for software because it's backed by a level of support. Companies feel they can turn to someone to fix bugs, or get help with using the tools, when they are paying for support. This is why, up until now, we have not used MVCContrib to solve all of our testing problems. But with the more difficult way to test controllers covered, we'll now introduce an easier way.

number of products in it is a classic example of information stored in HttpSessionState. You can add any object into the Session by assigning it, like Session["key"] = "someValue";, or you can retrieve it by typing var someVariable = Session["key"]. Be warned, though, that storing objects in Session is expensive in terms of both memory and application performance. Information that is a good candidate for the Session is both small in size and will be thrown away after the user logs out. Otherwise, you can consider storing it in the database.

Similar to User, Session is accessible via the HttpContext and requires the use of our new tool, TestControllerBuilder. We want to add a page to our application that gives us a summary of what to-dos have been added since we've logged in. Analogous to the way that online banking displays bills or transfers you've made during the session, GetOrganized will tell us what Todos we've added since we've logged in.

First we'll learn how to use the Session to track users' todo activities.
