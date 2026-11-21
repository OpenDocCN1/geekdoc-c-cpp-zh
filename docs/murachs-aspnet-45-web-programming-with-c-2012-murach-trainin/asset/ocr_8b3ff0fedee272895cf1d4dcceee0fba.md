# The web.sitemap file with traditional URLs

Figure 11-12 starts by showing the complete web.sitemap file for the Shopping Cart application when traditional URLs are used. This file is presented in this figure so you can easily see the difference between a web.sitemap file with traditional URLs and one with friendly URLs. To save space, though, the Description attributes have been removed and the inner nodes use self-closing tags, which is different than the way the web.sitemap file looks in figure 11-2.

This site navigation structure corresponds to the structure shown in the TreeView control in figure 11-1. Here, the url attributes contain the paths of the physical aspx files. To do that, these attributes use the tilde operator, so the paths are relative to the root directory.

# The web.sitemap file with friendly URLs

By contrast, the second version of the web.sitemap file in figure 11-12 uses ASP.NET routing and friendly URLs. As a result, the url attribute for each page contains the friendly URL of the route that was registered for the page in the global.asax file in the last figure. Here again, the tilde operator is used so the paths are relative to the root directory.

Note here that the url attribute for the Order page is coded just like the attributes for the other pages, even though the Order page has a dynamic route with a URL parameter named productID and the code-behind file for the Order page has code that uses that parameter. Similarly, as long as the url attributes for the other pages contain the friendly URLs for those pages, the Menu and TreeView controls that use the web.sitemap file will work correctly.

But note again that the SiteMapPath control doesn't work correctly with dynamic routes unless you develop a custom provider for it. Because that can be more trouble than it's worth, you may well decide to remove the SiteMapPath controls from pages that are accessed by dynamic routes.

Incidentally, you can mix traditional and friendly URLs in the web.sitemap file for an application. For instance, you could use traditional URLs for all of the static routes in the Shopping Cart application and friendly URLs for just the Order page. That would give you the benefit of friendly URLs for the Order page without all of the trouble of setting up the routes for the other pages. But the SiteMapPath control still wouldn't work on the Order page.