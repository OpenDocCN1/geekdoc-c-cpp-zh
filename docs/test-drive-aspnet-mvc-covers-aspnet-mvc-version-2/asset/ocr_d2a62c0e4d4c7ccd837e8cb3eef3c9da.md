Some action results are useful in specific situations but not used as frequently:

+   - JavascriptResult: Returns a JavaScript file
+   - FileContentResult: Returns a file as binary data
+   - EmptyResult: Returns nothing

JavascriptResult can aggregate all our application's JavaScript into one simple file reference. This is handy if there are a lot of jQuery plug-ins, each having a separate JavaScript file. Instead of having to add a large head section to your HTML file, imagine just using one with the help of this action result.

FileContentResult is a specialized kind of file return where you must return a Byte array, perhaps for graphics manipulation. Generally, we're better off using the FileStreamResult because it is faster and friendlier to our web server's memory usage.

EmptyContent is for rare situations where you would like to return something directly to the HttpResponse, such as when serving some static HTML fragment. Doing this short-circuits the normal pattern of MVC and is not recommended unless there is absolutely no alternative.

Although these are the default action results that come with MVC, the reason that the framework designers created ActionResult as an abstract class was for extensibility by developers like us. In Chapter 10, Building RESTful Web Services, on page 210, we'll see how to use MVCContrib's XmlResult to return XML from an action.

# IControllerFactory: Where Controllers Are Born

It's helpful to understand how web requests are processed, because it puts the IControllerFactory in the context of the requested pipeline. When a request comes in from the browser, it is handed off to the web server and passed through the UrlRoutingModule.

This module creates an MVCRouteHandler where the request gets executed in the method ProcessRequest(). This method gets a reference to the IControllerFactory interface responsible for creating an instance of our controller and calling the controller's Execute() method. Execute() is where our actions are called.

The other main function of the MVCRouteHandler is that it hooks up the HttpSessionStore so we can use it between requests to store information