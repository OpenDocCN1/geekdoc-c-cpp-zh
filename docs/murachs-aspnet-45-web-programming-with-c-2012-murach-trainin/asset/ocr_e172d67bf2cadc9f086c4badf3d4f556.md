# How to use the navigation controls with ASP.NET routing

In this chapter, you first learned how to use the navigation controls without ASP.NET routing. Then, you learned how to use ASP.NET routing, especially for an Order page that receives parameters in friendly URLs. Now, you’ll learn how to use the navigation controls with ASP.NET routing.

But first, it’s important to note we had to change the database that’s used for the other applications in this book so it would work right with ASP.NET routing. That’s because the ProductID column in the Products table in the Halloween database for the other applications is defined as char(10), which means an ID that is less than 10 characters will have spaces added to it. The trouble is that an ID of cat01 becomes cat01 followed by five spaces, and those extra spaces will cause the routing to fail.

The best solution to a problem like this is to change the database so it works properly with ASP.NET routing. In this case, the ProductID column should have been defined as varchar(10) in the first place, which trims the extra spaces from the ID if it’s less than 10 characters. Keep in mind, though, that this is the only application that uses this version of the database.

# The global.asax file for the Shopping Cart application with friendly URLs

Back in figure 11-7, you can see two pages of a Shopping Cart application that uses friendly URLs for all of the pages. That includes the pages that are accessed by the Menu and SiteMapPath controls that are in the master page of the application. Note, however, that the SiteMapPath control isn’t displayed on the Order page because that control doesn’t work with dynamic routes unless you create a special provider for it.

Figure 11-11 shows the global.asax file for this application. Here, you can see the code for adding all of the routes to the route collection in the event handler for the Application_Start method. You can also see the code for importing the System.Web.Routing namespace at the top of the file. Without that code, you will get syntax errors when you try to code the routes.

The first statement in the RegisterRoutes method uses the Ignore method of the static Routes property to tell the routing framework to ignore any of ASP.NET’s .axd resource files. This is followed by the calls to the MapPageRoute method that map the site’s static routes. The last statement in this method adds the dynamic route for the Order page to the route collection.

Note that if you create a dynamic route and a user types in a URL with no value for the parameter, the user will get a “404 File Not Found” error. That’s why it’s a best practice to send in a RouteValueDictionary object with default values for the parameter. So that’s what the route for the Order page does.