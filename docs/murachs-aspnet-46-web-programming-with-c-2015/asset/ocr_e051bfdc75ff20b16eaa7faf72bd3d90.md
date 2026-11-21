# A RegisterRoutes method for FriendlyUrls and ASP.NET routing

```
public static void RegisterRoutes(RouteCollection routes)
{
    // set up basic FriendlyUrls functionality
    var settings = new FriendlyUrlSettings();
    settings.AutoRedirectMode = RedirectMode.Temporary;
    routes.EnableFriendlyUrls(settings, new MyUrlResolver());

    // map custom static routes
    routes.MapPageRoute("ShopCart", "Shop/Cart", "~/Cart.aspx");
    routes.MapPageRoute("ShopProducts", "Shop/Products", "~/Products.aspx");

    // map a custom dynamic route with a default value for the parameter
    routes.MapPageRoute("ShopOrder", "Shop/Order/{productID}",
        "~/Order.aspx", false,
        new RouteValueDictionary { { "productID", "" } });
}
```

# Code in a code-behind file that retrieves a URL parameter

```
string id = "";
if (RouteData.Values.ContainsKey("productID")) {
    // handled by ASP.NET routing - get the named parameter
    id = RouteData.Values["productID"].ToString();
}
else {
    // handled by FriendlyUrls - get the URL segment
    var segments = Request.GetFriendlyUrlSegments();
    if (segments.Count > 0) id = segments[0];
}
```

# Description

+   • When you combine ASP.NET routing with FriendlyUrls, you need to make sure that you call the EnableFriendlyUrls method in the RegisterRoutes method before you map any routes for ASP.NET routing.
+   
+   • The routes that you map for ASP.NET routing are the ones that are different from the FriendlyUrls default mapping.
+   
+   • To retrieve a URL parameter, you start by checking if the page contains a parameter with the given ID. If it does, you know that the parameter is from an ASP.NET route. In that case, you get the parameter from the Values collection of the page’s RouteData property.
+   
+   • If the page doesn’t contain a parameter with the given ID, you use the GetFriendlyUrlSegments method of the Request object to get the segments of the URL and then retrieve the parameter from that collection.