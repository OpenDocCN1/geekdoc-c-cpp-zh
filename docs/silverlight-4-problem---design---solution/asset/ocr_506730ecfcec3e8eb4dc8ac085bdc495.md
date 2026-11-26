```
// Retrieve the UserInformation class for the logged in user
UserInformationContext userContext = new UserInformationContext();
userContext.Load(userContext.GetUserQuery(WebContext.Current.User.Name),
    (GetUserCallback) =>
    {
        // Store the UserInformation in a global variable so the rest
        // of the application has access
        if (!GetUserCallback.HasError)
        {
            // Don't navigate from the main page until our global
            // variables have been setup
            // every other page requires these to be set before
            // further processing
            MainSiteFrame.Navigate(new Uri("Dashboard",
                UriKind.Relative));
        }
    }), null);
```

# Code snippet MainPage.aspx.cs

Another problem that needs to be solved in the code behind of the main page is preventing non-authenticated users from accessing the dashboard page. At this point, visitors who figure out the direct URL to the dashboard page could potentially bypass the login process. Although there is currently no real content on this page, it doesn't change the fact that you will need to prevent this from happening sooner or later. In traditional ASP.NET websites, you were able to make use of the forms authentication setup in the web.config file to prevent anonymous access to various pages. You would usually have something similar to the following code in order to ensure that only authenticated users were able to access a page:

```
<location path="Dashboard.aspx">
    <system.web>
        <authorization>
            <deny users="?" />
        </authorization>
    </system.web>
</location>
```

Currently, Silverlight has no such mechanism in place so you must set up some code manually to take care of this. By handling the Navigating event on the main site frame, you can trap requests to the Dashboard page and quickly check the authentication status of the visitor before allowing the navigation to proceed. In the following code, the Navigating event is handled and the requested URI is checked to see if the visitor is attempting to access the Dashboard page. The WebContext object determines if the visitor is authenticated and, if not, the Cancel property available in the