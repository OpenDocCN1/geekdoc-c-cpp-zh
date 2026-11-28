# Logging All Unhandled Errors

Revisiting our catchall error handler in Global.asax.cs, we now have the means to log it using Log4Net:

```
Download securityErrorHandlingAndLogging/Global.asax.cs
```

```
protected void Application_Error()
{
    Exception error = Server.GetLastError();
    container.Get<ILogger>().Fatal(error);
}
```

First you need to move the WindsorContainer to a member variable for you to be able to reference it here. After that, just use the Get() to get your Logger to perform the logging.

Alternatively, you can use a more pluggable option to display unhandled errors called ELMAH.

# ELMAH: A Logging Alternative

There is an open source pluggable logging framework called Error Logging Modules and Handlers (ELMAH) that works easily with both ASP.NET and MVC. What makes ELMAH such a good alternative is that it provides a nice web interface for viewing messages. Another advantage is that it is able to include an additional dump of form and session data that were in memory at the time of the error. Finally, it supports notifications to Twitter and RSS out of the box. If you need Twitter or RSS support, you’re probably best to go with ELMAH; otherwise, you can stick to the more popular Log4Net.

Once you’ve downloaded and included the DLL reference, you’ll need to add the following code to your Web.config file to set it up:

```
Download securityErrorHandlingAndLogging/Web.Config
```

```
<sectionGroup name="elmah">
    <section name="security" requirePermission="false"
        type="Elmah.SecuritySectionHandler, Elmah" />
    <section name="errorLog" requirePermission="false"
        type="Elmah.ErrorLogSectionHandler, Elmah" />
    <section name="errorMail" requirePermission="false"
        type="Elmah.ErrorMailSectionHandler, Elmah" />
    <section name="errorFilter" requirePermission="false"
        type="Elmah.ErrorFilterSectionHandler, Elmah" />
</sectionGroup>
```

8. http://code.google.com/p/elmah/wiki/MVC