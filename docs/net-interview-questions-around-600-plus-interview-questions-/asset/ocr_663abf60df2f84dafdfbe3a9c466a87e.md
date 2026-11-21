internal workflow of the request. HTTP handler actually compiles the page and generates output. If you see your machine.config file you will see following section of HTTP modules

```
```xml
<httpModules>
    <add name="OutputCache" type="System.Web.Caching.
      OutputCacheModule" />
    <add name="Session"
      type="System.Web.SessionState.SessionStateModule" />
    <add name="WindowsAuthentication"
      type="System.Web.Security.WindowsAuthenticationModule" />
    <add name="FormsAuthentication"
      type="System.Web.Security.FormsAuthenticationModule" />
    <add name="PassportAuthentication"
      type="System.Web.Security.PassportAuthenticationModule" />
    <add name="UrlAuthorization"
      type="System.Web.Security.UrlAuthorizationModule" />
    <add name="FileAuthorization"
      type="System.Web.Security.FileAuthorizationModule" />
    <add name="ErrorHandlerModule"
      type="System.Web.Mobile.ErrorHandlerModule,
      System.Web.Mobile, Version=1.0.5000.0,
      Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a" />
</httpModules>
```
```

The above mapping will show which functionality is handled by which Namespace. Example FormsAuthentication is handled by : "System.Web. Security.FormsAuthenticationModule". If you look at the web.config section HTTP module is where authentication and authorization happens.

Ok now the HTTP handler is where the actual compilation takes place and the output is generated. Following is a paste from HTTP handler section of WEB.CONFIG file.

```
```xml
<httpHandlers>
    <add verb="*" path="*.vsproj"
      type="System.Web.HttpForbiddenHandler" />
    <add verb="*" path="*.java" type="System.Web.
      HttpForbiddenHandler" />
    <add verb="*" path="*.jsl" type="System.Web.
      HttpForbiddenHandler" />
    <add verb="*" path="trace.axd"
      type="System.Web.Handlers.TraceHandler" />
    <add verb="*" path="*.aspx" type="System.Web.UI.
      PageHandlerFactory" />
    <add verb="*" path="*.ashx"
      type="System.Web.UI.SimpleHandlerFactory" />
    ...
</httpHandlers>
```
```