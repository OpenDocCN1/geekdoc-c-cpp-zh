
## When Do I Use Output Caching?

Caching at the output level is normally reserved for things like the web application’s home page. Home pages generally don’t change based on individual user information and so are safe to output cache. Caching keeps a copy of the output that was generated from the first request. That makes the second request render a lot faster. However, you don’t want to use caching for every action. For example, if you have an action that uses specific information from a user’s profile, then caching would show other users’ information.

Output caching is not the only form of caching. Caching data is another way to speed up page load times. Once we start working with NHibernate in Chapter 8, Persisting Your Models, on page 172, we’ll automatically get a certain level of data caching by default. If you want to really get serious about data caching, you should read more about the second-level caching available to NHibernate with the open source server memcached.

* http://www.cmblogs.com/Ricc/archive/2007/10/13/NHibernate-Memcached.html

Action filters contain generic behavior that you can reuse on multiple actions. For example, another useful action filter to be aware of is [HandleError], which redirects the user in case of exceptions. We’ll talk more about that in Section 11.2, Using an Action Filter to Handle Errors, on page 238.

The action filter [OutputCache] (see the Joe Asks... on this page) caches requests and improves performance of frequently requested actions. In Chapter 11, Security, Error Handling, and Logging, on page 229, we’ll create our own action filters by inheriting from the class ActionFilter. In this chapter, we’ll learn to apply the [Authorize] attribute in Section 5.2, Logging In, on page 100.

We can also author our own action filters. This is something that we’ll do in Section 9.4, Creating a Custom Action Filter, on page 200. Writing custom action filters is another reason why MVC is such an extensible framework.

Action filters are just one piece of the puzzle. To round out our understanding of controllers, you need to know about ActionResults.

## Directing to Different Content Types with ActionResults

As we learned in Section 3.2, Our First Test, on page 47, action results are the return type of controllers. So far we've learned how to render a view and redirect to another action. This covers two subtypes of ActionResult, the abstract class that all controllers use as their return type.

The ViewResult is a subtype we've used to direct to a view that displays information, such as the Index() action on the todoController. Here is an example of an action returning a ViewResult:

```
Download controllers/ActionResults.cs

public ActionResult Display()
{
    return View(ModelToDisplay);
}
```

What's interesting here is we've introduced a shortcut for how to set a model that is different than covered in the previous chapters. Instead of ViewData.Model = ModelToDisplay, we can accomplish the same thing with View(ModelToDisplay).

The second subtype of ActionResult is the RedirectToRouteResult. This result redirects control to another action or a different controller altogether. Here is a sample of using RedirectToAction():

```
Download controllers/ActionResults.cs

public ActionResult Redirector()
{
    return RedirectToAction("DifferentAction", "DifferentController");
}
```

Notice that the first argument of RedirectToAction(string action, string controller) is the action we want to send the control to, and the second is the controller. We can omit the second argument if we want to stay within the same controller, like going from Create() to Index() on the successful creation of a model. In both cases, we never create an action result directly using return new RedirectToRouteResult (...). Instead, we use methods that are available from the base Controller, which all controllers inherit from.

MVC offers many other types of action results. The most useful action results are as follows:

- JsonResult: Returns models in JavaScript Object Notation (JSON)
- ContentResult: Returns plain text
- FilePathResult: Returns a file from a path on the server
- FileStreamResult: Returns a file from a stream

## Joe Asks...
### When Would I Use JSON?

JSON is helpful format to allow JavaScript libraries such as jQuery to manipulate objects, as opposed to using XML or HTML. Using JSON allows us to focus on becoming proficient in JavaScript, instead of having to master XPath. An object like Thought renders in JSON as follows:

```
var thought = {
    "Id": 0,
    "Topic": {
        "Id": 1,
        "Color": {
            "R": 255,
            "G": 0,
            "B": 0,
            "A": 255,
            "IsKnownColor": true,
            "IsEmpty": false,
            "IsNamedColor": true,
            "IsSystemColor": false,
            "Name": "Red"
        },
        "Name": "Work"
    },
    "Name": "Learn C# 3.5"
}
```

Accessing the object within JavaScript with JSON becomes much easier with thought.topic.Color. Instead of using XPath to access the same field like this:

```
document.evaluate("thought/Topic/Color", document, null,
XPathResult.ANY_TYPE, null)
```

JsonResult is useful for Ajax requests and often works with the ContentResult (these action results will be covered in Chapter 7, Composing Views with Ajax and Partials, on page 151). Most Internet applications need to allow users to download files, and MVC does this with FilePathResult and FileStreamResult. FilePathResult uses files located on the file system of the web server; we will use them in Section 5.5, Manipulating Files, on page 119. FileStreamResult takes any output stream, such as streaming a file out of the database.

Some action results are useful in specific situations but not used as frequently:

- JavaScriptResult: Returns a JavaScript file
- FileContentResult: Returns a file as binary data
- EmptyResult: Returns nothing

JavaScriptResult can aggregate all our application's JavaScript into one simple file reference. This is handy if there are a lot of jQuery plug-ins, each having a separate JavaScript file. Instead of having to add a large head section to your HTML file, imagine just using one with the help of this action result.

FileContentResult is a specialized kind of file return where you must return a Byte array, perhaps for graphics manipulation. Generally, we're better off using the FileStreamResult because it is faster and friendlier to our web server's memory usage.

EmptyResult is for rare situations where you would like to return something directly to the HttpResponse, such as when serving some static HTML fragment. Doing this short-circuits the normal pattern of MVC and is not recommended unless there is absolutely no alternative.

Although these are the default action results that come with MVC, the reason that the framework designers created ActionResult as an abstract class was for extensibility by developers like us. In Chapter 10, Building RESTful Web Services, on page 210, we'll see how to use MVCContrib's XmlResult to return XML from an action.

## IControllerFactory: Where Controllers Are Born

It's helpful to understand how web requests are processed, because it puts the IControllerFactory in the context of the requested pipeline. When a request comes in from the browser, it is handed off to the web server and passed through the UrlRoutingModule.

This module creates an MVCRouteHandler where the request gets executed in the method ProcessRequest(). This method gets a reference to the IControllerFactory interface responsible for creating an instance of our controller and calling the controller's Execute() method. Execute() is where our actions are called.

The other main function of the MVCRouteHandler is that it hooks up the HttpSessionState so we can use it between requests to store information unique to each user. Controllers populate and manipulate HttpSessionState. These types of interactions between controllers and HttpSessionState will be covered in Section 5.4, *Storing Information in Memory*, on page 109 (see Figure 5.1).

### UrlRoutingModule
Reads URL into **RouteData**

### MVCRouteHandler
Retrieves the controller factory

### IControllerFactory
Creates a new controller
of the name found in **RouteData**

### Controller

Figure 5.1: Controllers are created by the IControllerFactory based on a name inside the URL.
