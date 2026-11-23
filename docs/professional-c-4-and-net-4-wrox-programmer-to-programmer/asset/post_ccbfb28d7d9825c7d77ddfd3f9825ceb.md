
Our list view is now implemented, with a minimum of effort.

Note that none of the links provided are yet active. If you try to click on the first Details link, for example, the page will navigate to http://localhost:59360/Products/Details/1 and receive the following error message:

```
The view 'Details' or its master was not found. The following locations were searched:
~/Views/Products/Details.aspx
~/Views/Products/Details.ascx
~/Views/Shared/Details.aspx
~/Views/Shared/Details.ascx
```

What is happening here is that the view exposes a URL that maps to the Details() method in ProductsController, which you haven't yet configured. You can put a breakpoint in this method and refresh the page to confirm this if you like. This method currently returns an ActionResult using a call to View() with no parameters, which has no associated view defined, hence the error.

## Customizing ASP.NET MVC Applications

You now have a functioning ASP.NET MVC application, although you certainly wouldn't call it “fully” functioning. At the moment, you have created a simple list view for products, but as you saw at the end of the previous section, there are other views required in order to make things work properly. Also, navigating to a list of products by manually entering a URL is hardly a good way to navigate through a web site, so that needs fixing, too.

In this section, you will look in a little more detail at how URLs are mapped to controller operations, and then modify the PCSMCVMagicShop web application to add additional functionality for the Products page.

## URL Operation Routing

Earlier, it was noted that the Global.asax file in your application configures routing. The contents of the code-behind for this file are as follows:

```
public class MvcApplication : System.Web.HttpApplication
{
    public static void RegisterRoutes(RouteCollection routes)
    {
        routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

        routes.MapRoute(
            "Default",    // Route name
            "{controller}/{action}/{id}", // URL with parameters
            new { controller = "Home", action = "Index", id = "" } // Parameter defaults
        );
    }

    protected void Application_Start()
    {
        RegisterRoutes(RouteTable.Routes);
    }
}
```

Much of this should look familiar from the “Routing” section at the start of this chapter. The IgnoreRoute() and MapRoute() methods are extension methods that ASP.NET MVC defines for you to make it easier to customize routes.

You can see a single default route defined that takes the form {controller}/{action}/{id}. There are also default values provided for the three route parameters controller, action, and id of Home, Index, as well as an empty string. For the /Products route you entered to get to the products list, these parameters were set to Products, Index, and an empty string.

At this point, hopefully, things should click into place. Prior to testing you added a controller called ProductsController, which had a method called Index(), which at the time was described as being the default method model. Now you can deduce what actually happened when you entered the URL:

- 1. The routing system interpreted the URL entered and assigned values to controller, action, and id as noted above.
- 2. ASP.NET MVC searched for — and found — a controller for Products (note that the URL didn't need to be /ProductsController, the Controller suffix is added automatically).
- 3. ASP.NET MVC searched for — and, again, found — an action called Index, which is the Index() method in ProductsController.
- 4. When calling Index(), ASP.NET MVC searched for — and, you guessed it, found — a view in the Products view folder capable of displaying a collection of Product objects.
- 5. ASP.NET rendered the view.

Similarly, when you subsequently attempted to view the details for an item, the appropriate method (Details()) was located after interpreting the URL route /Products/Details/1. The final parameter here was passed to the Details() method as an argument, although at this point things fell to pieces a bit as that method is not yet implemented and no view was available.

This routing behavior, and the way that URLs are mapped directly to controller methods, is central to understanding ASP.NET MVC. It means that you have a direct route from a given URL into your code, and what you do in that code is, of course, entirely up to you. The “simple” operations, such as listing products and so on, are therefore just the start of what is possible; you can write any action you can conceive of in the same way.

However, you must also consider other implications of this. You are in effect exposing your code, and the parameters passed to your code, directly to users. This means that defensive coding is essential, as who knows what parameters your methods might receive from people typing URLs manually.

## Action Links

Now that you know how URLs are mapped to actions, it’s worth looking at how to include links in your application. You could just hard-code a link in your site, for example, the following to get to the Products page you added:

```
<asp:HyperLink runat="server" NavigateUrl="~/Products">Products</asp:HyperLink>
```

However, this link makes assumptions about the site’s structure that aren’t necessarily permanent. If at some point you were to change the routing specification this link would break.

Earlier in the chapter, you saw how the ASP.NET Routing system allows links to be dynamically generated according to routing parameters. Similarly, ASP.NET MVC allows links to be generated according to the controller, action, and additional values you want to use, as well as the text you want to display. This is achieved through the Html.ActionLink() extension method, which has a number of overloads, depending on what you want to achieve.

For example, if you look in the Site.Master master page file in the Views\Shared folder, you will see the following code that defines the menu for the site:

```
<div id="menucontainer">
    <ul id="menu">
        <li><%= Html.ActionLink("Home", "Index", "Home")%></li>
        <li><%= Html.ActionLink("About", "About", "Home")%></li>
    </ul>
</div>
```

code snippet PCSMMVCMagicShop/Views/Shared/Site.Master

The overload used here has three string parameters, linkText, actionName, and controllerName. The first parameter specifies the text to display, and the other two specify the action and controller to use. The first of the calls in the previous code snippet, for example, maps to the Index() method in the HomeController controller class.

When rendered with the default routing settings, these ActionLink() calls output the following HTML:

```
<div id="menucontainer">
    <ul id="menu">
        <li><a href="/Home/">Home</a></li>
        <li><a href="/Home/About/">About</a></li>
    </ul>
</div>
```

Given what you know about how the URLs map to controller methods, and how the defaults are set up for routing in Global.asax, this makes perfect sense. And the beauty is, you don't have to work these links out for yourself or rewrite them if routing changes.

To add a link to the product listing page in the same way, add the following code to master page:

```
<div id="menucontainer">
    <ul id="menu">
        <li><%= Html.ActionLink("Home", "Index", "Home") %></li>
        <li><%= Html.ActionLink("About", "About", "Home") %></li>
        <li><%= Html.ActionLink("Products", "Index", "Products") %></li>
    </ul>
</div>
```

code snippet PCSMCMagicShop/Views/Shared/Site.Master

The various overloads of ActionLink() enable you to do other things, such as pass parameters to a controller method. For example, in the product list view you created, the edit item link is rendered with the following code:

```
<%= Html.ActionLink("Edit", "Edit", new { id = item.ProductId }) %>
```

code snippet PCSMCMagicShop/Views/Products/Index.aspx

This overload uses linkText, actionName, and routeValues parameters (the controller name defaults to the current controller). In this case, a single route value of id is used, which maps to the id parameter of the Edit method in ProductsController. This call renders links, as shown in the following example HTML:

```
<a href="/Products/Edit/1">Edit</a>
```

## Viewing Items with Details()

The Details() action method in ProductsController is requested when a user clicks the Details link in the application. This results in the method being executed with the product ID passed as a parameter. All you need to do is locate the requested product and, if it exists, return a new view, as follows:

```
public ActionResult Details(int id)
{
    var product = (from e in ents.Products
                   where e.ProductId == id
                   select e).FirstOrDefault();
    if (product == null)
    {
        return View(product);
    }
    else
    {
        return RedirectToAction("Index");
    }
}
```
