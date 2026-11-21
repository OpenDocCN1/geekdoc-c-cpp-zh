
## The web.sitemap file with traditional URLs

```
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0" >

<siteMapNode url="~/Default.aspx" title="Home">

<siteMapNode url="~/Shopping.aspx" title="Shopping">
<siteMapNode url="~/Order.aspx" title="Order Products" />
<siteMapNode url="~/Cart.aspx" title="Shopping Cart" />
<siteMapNode url="~/Checkout.aspx" title="Check Out" />
</siteMapNode>

<siteMapNode url="~/Categories.aspx" title="Categories">
<siteMapNode url="~/Costumes.aspx" title="Costumes" />
<siteMapNode url="~/Masks.aspx" title="Masks" />
<siteMapNode url="~/Props.aspx" title="Props" />
</siteMapNode>

<siteMapNode url="~/Support.aspx" title="Support">
<siteMapNode url="~/CustomerService.aspx" title="Customer Service" />
<siteMapNode url="~/ProductSupport.aspx" title="Product Support" />
<siteMapNode url="~/Map.aspx" title="Site Map" />
</siteMapNode>

<siteMapNode url="~/About.aspx" title="About Us"></siteMapNode>
</siteMapNode>
</siteMap>
```

## The web.sitemap file with ASP.NET routing

```
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0" >

<siteMapNode url="/" title="Home">

<siteMapNode url="/Shopping" title="Shopping">
<siteMapNode url="/Shopping/Order" title="Order Products" />
<siteMapNode url="/Shopping/Cart" title="Shopping Cart" />
<siteMapNode url="/Shopping/Checkout" title="Check Out" />
</siteMapNode>

<siteMapNode url="/Categories" title="Categories">
<siteMapNode url="/Categories/Costumes" title="Costumes" />
<siteMapNode url="/Categories/Masks" title="Masks" />
<siteMapNode url="/Categories/Props" title="Props" />
</siteMapNode>

<siteMapNode url="/Support" title="Support">
<siteMapNode url="/Support/Service" title="Customer Service" />
<siteMapNode url="/Support/Product" title="Product Support" />
<siteMapNode url="/Support/Map" title="Site Map" />
</siteMapNode>

<siteMapNode url="/About" title="About Us"></siteMapNode>
</siteMapNode>
</siteMap>
```

## Perspective

If you experiment with the navigation controls and ASP.NET routing, you'll quickly see how useful they can be. You'll also discover that the TreeView, Menu, and SiteMapPath controls include many attributes that weren't presented in this chapter. However, most of these attributes are designed to let you alter the appearance of the navigation controls, not their behaviors. So, once you master the basics of using these controls, you shouldn't have any trouble learning how to tweak their appearance by using the other attributes.

## Terms

- site navigation
- bread crumbs
- site map data source
- vertical menu
- horizontal menu
- static menu
- dynamic menu
- ASP.NET routing
- query string
- friendly URL
- SEO (search engine optimization)
- SEO-friendly URL
- route
- route collection
- static route
- dynamic route
- PRG (Post-Redirect-Get) pattern

## Summary

- ASP.NET's site navigation features simplify the task of providing the navigation for a web site by providing a site map data source control and three navigation controls.
- The Menu control creates a static menu plus dynamic menus that expand when you hover the mouse over an item that contains submenu items. The TreeView control displays the web site's pages in a tree structure. And the SiteMapPath control displays a list of links, or bread crumbs, that lead from the site's home page to the current page.
- The web.sitemap file uses XML tags to define the hierarchical structure of the application's pages. It is required for using the site navigation controls.
- The Menu control and the TreeView control use SiteMapDataSource controls that are bound to the web.sitemap file. The SiteMapPath control binds directly to the web.sitemap file, so it doesn't need a site map data source.
- ASP.NET routing lets you create friendly URLs for your site. Routing can be used in conjunction with the site navigation controls, but it doesn't have to be.
- To work with ASP.NET routing you must define your site's routes at application startup. A route is a URL pattern and can be static or dynamic.
- You map your site's routes to its physical files by using the MapPageRoute method of the static Routes property of the RouteTable class.
- You retrieve parameters from a friendly URL by using the page's RouteData collection. You can also use URL parameters with data source controls.
- ASP.NET routing can cause problems with the paths of static resources. You can correct for this by making the file paths relative to the root directory.
- ASP.NET routing can also cause a page's URL to be out of sync with the data it is displaying. You can correct for this by using the PRG (Post-Redirect-Get) pattern.

## Exercise 11-1 Modify the Navigation application

In this application, you'll review, fix, and enhance the Navigation application that's presented in this chapter. It uses ASP.NET routing and friendly URLs in combination with the three navigation controls.

Before you start, keep in mind that the local database for just this one application has been changed so the ProductID column in the Products table is defined as varchar(10), not char(10). This means that if you try to run this application with the database that's used for any of the other applications, it won't work.

### Open, run, and review the Shopping Cart application

- 1. Open the Ex11CartNavigation web site that's in the aspnet45_cs directory. Then, review any of the files that you're interested in, like the Global.asax, Web.sitemap, or Site.master files.

- 2. Start the application and test the Order page of the site to see that friendly URLs are used for the pages, whether you select a product on the Default.aspx page (the Home page) or select a product from the drop-down list on the Order page.

- 3. Use the menus and site map path to go to the other pages of the site, and note that the formatting of the Cart page is messed up. Then, go to the Order page and click on the Go to Cart button to find that the formatting of the Cart page is improved, but it no longer has the site map path on it and the URL in the address bar in the browser is a traditional URL, not a friendly URL.

### Fix the Cart page

- 4. To fix the Cart page, you need to change the PostBackUrl attribute of the Go to Cart button on the Order page so it uses the friendly URL for the page. Do that, and test the application again.

- 5. That fixed the URL for the page, but the formatting is still messed up. To fix that, use the ResolveUrl method to resolve the URL that identifies the CSS style sheet for the Cart page. Now, test that change.

- 6. On the Cart page, click the Continue Shopping button, and note that you need to fix the PostBackUrl attribute for that button too. Now, test that change.

### Enhance the Menu control

- 7. Use the smart tag menu for the Menu control on the master page to access the AutoFormat dialog box and remove the formatting that has been applied to the menus. Then, test that change and notice that the formatting is now being done by the CSS file for the master page.

- 8. Use the AutoFormat feature to change the formatting for the menus to the Colorful scheme, and test that change.

- 9. Add two submenu items to the About Us item in the Menu control. The first one should be Our Mission and go to the page named Mission.aspx that's in the root directory. The second one should be Our History and go to the page named History.aspx that's in the root directory. To do that with traditional URLs, you just need to add these items to the web.sitemap file. Now, make and test those changes.

- 10. To use the new menu items with friendly URLs, you need to add the routes to the global.asax file and then change the web.sitemap file so it uses the friendly URLs. For the Mission.aspx file, use About/Mission as the friendly URL. For the History.aspx file, use About/History as the friendly URL. Now, make and test those changes.

### Experiment on your own

- 11. If you're interested, continue to experiment with the formatting or behavior of any of the navigation controls. When you're through, close the application.
