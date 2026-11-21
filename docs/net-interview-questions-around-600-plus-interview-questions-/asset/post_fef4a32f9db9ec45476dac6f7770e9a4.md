
Application_PreRequestHandlerExecute : Fired before the ASP.NET page framework begins executing an event handler like a page or Web service.
Application_PostRequestHandlerExecute : Fired when the ASP.NET page framework has finished executing an event handler.
Application_PreSendRequestHeaders : Fired before the ASP.NET page framework sends HTTP headers to a requesting client (browser).
Application_PreSendContent : Fired before the ASP.NET page framework sends content to a requesting client (browser).
Application_AcquireRequestState : Fired when the ASP.NET page framework gets the current state (Session state) related to the current request.
Application_ReleaseRequestState : Fired when the ASP.NET page framework completes execution of all event handlers. This results in all state modules to save their current state data.
Application_ResolveRequestCache : Fired when the ASP.NET page framework completes an authorization request. It allows caching modules to serve the request from the cache, thus bypassing handler execution.
Application_UpdateRequestCache : Fired when the ASP.NET page framework completes handler execution to allow caching modules to store responses to be used to handle subsequent requests.
Application_AuthenticateRequest : Fired when the security module has established the current user's identity as valid. At this point, the user's credentials have been validated.
Application_AuthorizeRequest : Fired when the security module has verified that a user can access resources.
Session_Start : Fired when a new user visits the application Web site.
Session_End : Fired when a user's session times out, ends, or they leave the application Web site.

> Note : During interview you do not have to really cram all these events. But just keep the basic events in mind

## (A) What order they are triggered?

They're triggered in the following order :

- Application_BeginRequest
- Application_AuthenticateRequest
- Application_AuthorizeRequest
- Application_ResolveRequestCache
- Application_AcquireRequestState
- Application_PreRequestHandlerExecute
- Application_PreSendRequestHeaders
- Application_PreSendRequestContent

```
<<code is executed>>
```

- Application_PostRequestHandlerExecute
- Application_ReleaseRequestState
- Application_UpdateRequestCache
- Application_EndRequest.

### (I) Do session use cookies?
Twist : How can we make session to not use cookies ?
Left to the user, you will enjoy to find this answer.

### (I) How can we force all the validation control to run?
Page.Validate

### (B) How can we check if all the validation control are valid and proper?
Using the Page.IsValid() property you can check whether all the validation are done.

### (A) If Client side validation is enabled in your Web page, does that mean server side code is not run?
When client side validation is enabled server emits JavaScript code for the custom validators. But note that does not mean that server side checks on custom validators do not execute. It does this redundant check two times as some of the validators do not support client side scripting

### (A) Which JavaScript file is referenced for validating the validators at the client side?
WebUIValidation.js javascript file installed at "aspnet_client" root IIS directory is used to validate the validation controls at the client side

### (B) How to disable client side script in validators?
Set EnableClientScript to false.

### (A) How can I show the entire validation error message in a message box on the client side?
In validation summary set "ShowMessageBox" to true.

### (B) You find that one of your validation is very complicated and does not fit in any of the validators, what will you do?
Best is to go for CustomValidators. Below is a sample code for a custom validator which checks that a textbox should not have zero value

```
<asp:CustomValidator id="CustomValidator1" runat="server"
ErrorMessage="Number not divisible by Zero"
ControlToValidate="txtNumber"
OnServerValidate="ServerValidate"
ClientValidationFunction="CheckZero" /><br>
Input:
<asp:TextBox id="txtNumber" runat="server" />
<script language="javascript">
<!----
function CheckZero(source, args)
{
    int val = parseInt(args.Value, 10);
    if (value==0)
    {
        args.IsValid = false;
    }
    else
        args.IsValid = true;
}
// -->
</script>
```

## (A) What is Tracing in ASP.NET?

Tracing allows us to view how the code was executed in detail.

## (A) How do we enable tracing?

```
<%@ Page Trace="true" %>
```

## (I) What exactly happens when ASPX page is requested from Browser?

Note : Here the interviewer is expecting complete flow of how an ASPX page is processed with respect to IIS and ASP.NET engine.

Following are the steps which occur when we request a ASPX page :

- The browser sends the request to the webserver. Let us assume that the webserver at the other end is IIS.

- Once IIS receives the request it looks on which engine can serve this request. When I mean engine means the DLL who can parse this page or compile and send a response back to browser. Which request to map to is decided by file extension of the page requested.

Depending on file extension following are some mapping

- .aspx, for ASP.NET Web pages,
- .asmx, for ASP.NET Web services,
- .config, for ASP.NET configuration files,
- .ashx, for custom ASP.NET HTTP handlers,
- .rem, for remoting resources
- Etc

You can also configure the extension mapping to which engine can route by using the IIS engine.

![](img/2f7f6d57daf7bad0a388e880ce82d059_139_0.png)

Figure : 7.1 Following screen shows some IIS mappings

Example an ASP page will be sent to old classic ASP.DLL to compile. While .ASPX pages will be routed to ASP.NET engine for compilation.

- As this book mainly will target ASP.NET we will look in to how ASP.NET pages that is ASPX pages generation sequence occurs. Once IIS passes the request to ASP.NET engine page has to go through two section HTTP module section and HTTP handler section. Both these section have their own work to be done in order that the page is properly compiled and sent to the IIS. HTTP modules inspect the incoming request and depending on that they can change the internal workflow of the request. HTTP handler actually compiles the page and generates output. If you see your machine.config file you will see following section of HTTP modules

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

The above mapping will show which functionality is handled by which Namespace. Example FormsAuthentication is handled by : "System.Web.Security.FormsAuthenticationModule". If you look at the web.config section HTTP module is where authentication and authorization happens.

Ok now the HTTP handler is where the actual compilation takes place and the output is generated. Following is a paste from HTTP handler section of WEB.CONFIG file.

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
