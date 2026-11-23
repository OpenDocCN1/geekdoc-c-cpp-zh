![](bbox=[0.153, 0.085, 0.686, 0.386])

# FIGURE 55-3

From here you can add a reference with the Add Reference button. First, though, change the default entry for the web reference name from localhost to myWebService. Pressing the Add Reference button now adds myWebService to the App_WebReferences folder of the project in Solution Explorer. If you examine this folder in the Solution Explorer window, you can see that the files Service.disco, Service.discomap, and Service.wsdl have been added to the project.

The web reference name, myWebService, is also the namespace you need to reference to use the proxy class that has been created for you. Add the following statement to your code in Default.aspx.cs:
using myWebService;

Now you can use the service in your class without fully qualifying its name.

Add an event handler to the button on the form by double-clicking the button in design view, and adding the following code:

```
```csharp
protected void triggerButton_Click(object sender, EventArgs e)
{
    Service.myService = new Service();
    resultLabel.Text = myService.CanWeFixIt();
}
```
```

Running the application and clicking the button displays the result of CanWeFixIt() in the browser window.

> > Note that if you are using the ASP.NET Development Server (that is, your web applications are hosted on the local file system, not IIS) you may get a 401: Unauthorized error. This is because this server is configured to require NTLM authentication by default. To fix this, you can either disable this setting by unchecking the NTLM Authentication box on the Start Options page of the property pages for PCSWebService1 or pass default credentials when calling the web service method. This latter option requires this code:
> myService.Credentials = System.Net.CredentialCache.DefaultCredentials;

This web service might change later, but with this method you can simply right-click the App_WebReference folder in the Server Explorer and select Update Web/Service References. This generates a new proxy class for you to use.