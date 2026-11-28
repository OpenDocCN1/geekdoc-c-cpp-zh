```
private void App_dispatcherUnhandledException(object sender,
    DispatcherUnhandledExceptionEventArgs e)
{
    var exception = e.Exception; // get exception
    // ...
    e.Handled = true; // prevent the application from
    crashing();
    Shutdown(); // quit the application in a
    controlled way
}
```

In ASP.NET, the global exception handler is convention based – a method named Application_Error in global.asax:

```
protected void Application_Error(object sender, EventArgs e)
{
    var exception = Server.GetLastError(); // get exception
    Response.Redirect("error"); // show error page to user
}
```

# What exactly should a global exception handler do?

From the user standpoint, it should display a friendly error dialog or error page with instructions on how to proceed, e.g. retry the action, restart the application, contact support, etc. For the developer, it is even more important to log the exception details for further analysis:

```
File.AppendAllText(logPath, exception.ToString());
```

Calling ToString() on an exception will return all its details, including the description and call stack in text format. This is the minimum amount of information you want to log. To make further analysis easier, you can include additional information, such as current time and any other useful information.