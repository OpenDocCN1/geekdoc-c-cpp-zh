![](bbox=[0.153, 0.078, 0.58, 0.39])

FIGURE 7-2 The page does not provide information about the error.

ASP.NET provides a couple of global interception points for you to handle errors programmatically, at either the page level or the application level. The Page base class exposes an Error event, which you can override in your pages to catch any unhandled exceptions raised during the execution of the page. Likewise, an Error event exists on the HttpApplication class, too, to catch any unhandled exception thrown within the application.

# Page-Level Error Handling

To catch any unhandled exceptions wandering around a particular page, you define a handler for the Error event. Here's an example:

```
protected void Page_Error(Object sender, EventArgs e)
{
    // Capture the error
    var exception = Server.GetLastError();

    // Resolve the error page based on the exception that occurred
    // and redirect to the appropriate page
    if (exception is NotImplementedException)
        Server.Transfer("~/Errors/Pages/NotImplErrorPage.aspx");
    else
        Server.Transfer("~/Errors/Pages/GenericErrorPage.aspx");

    // Clear the error
    Server.ClearError();
}
```

You know about the raised exception through the GetLastError method of the Server object. In the Error handler, you can transfer control to a particular page and show a personalized