# Perspective

If you experiment with the navigation controls and ASP.NET routing, you'll quickly see how useful they can be. You'll also discover that the TreeView, Menu, and SiteMapPath controls include many attributes that weren't presented in this chapter. However, most of these attributes are designed to let you alter the appearance of the navigation controls, not their behaviors. So, once you master the basics of using these controls, you shouldn't have any trouble learning how to tweak their appearance by using the other attributes.

# Terms

+   - site navigation
+   - bread crumbs
+   - site map data source
+   - vertical menu
+   - horizontal menu
+   - static menu
+   - dynamic menu
+   - ASP.NET routing
+   - query string
+   - friendly URL
+   - SEO (search engine optimization)
+   - SEO-friendly URL
+   - route
+   - route collection
+   - static route
+   - dynamic route
+   - PRG (Post-Redirect-Get) pattern

# Summary

+   - ASP.NET's site navigation features simplify the task of providing the navigation for a web site by providing a site map data source control and three navigation controls.
+   - The Menu control creates a static menu plus dynamic menus that expand when you hover the mouse over an item that contains submenu items. The TreeView control displays the web site's pages in a tree structure. And the SiteMapPath control displays a list of links, or bread crumbs, that lead from the site's home page to the current page.
+   - The web.sitemap file uses XML tags to define the hierarchical structure of the application's pages. It is required for using the site navigation controls.
+   - The Menu control and the TreeView control use SiteMapDataSource controls that are bound to the web.sitemap file. The SiteMapPath control binds directly to the web.sitemap file, so it doesn't need a site map data source.
+   - ASP.NET routing lets you create friendly URLs for your site. Routing can be used in conjunction with the site navigation controls, but it doesn't have to be.
+   - To work with ASP.NET routing you must define your site's routes at application startup. A route is a URL pattern and can be static or dynamic.