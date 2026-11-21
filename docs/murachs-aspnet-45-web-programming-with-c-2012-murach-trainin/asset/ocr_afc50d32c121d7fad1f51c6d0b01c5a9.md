# Attributes of the siteMapNode element

| Attribute | Description |
| :--- | :--- |
| Url | The URL for the page, which must be a unique value for each element. |
| Title | The text that will appear in the menu for the page. |
| Description | The tool tip for the page. |

# How to create a web.sitemap file

+   • Choose the WEBSITE→Add New Item command, select Site Map from the list of available templates, and click Add.

# The web.sitemap file created from the Site Map template

```
<?xml version="1.0" encoding="utf-8" ?>
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0" >
  <siteMapNode url="" title="" description="">
    <siteMapNode url="" title="" description="" />
    <siteMapNode url="" title="" description="" />
  </siteMapNode>
</siteMap>
```

# The start of the web.sitemap file used for the controls in figure 11-1

```
<?xml version="1.0" encoding="utf-8" ?>
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0" >
  <siteMapNode url="~/Default.aspx" title="Home"
    description="Home page.">
    <siteMapNode url="~/Shopping.aspx" title="Shopping"
      description="Shop for your favorite products.">
      <siteMapNode url="~/Order.aspx" title="Order Products"
        description="Order a product.">
      </siteMapNode>
    </siteMapNode>
    <siteMapNode url="~/Cart.aspx" title="Shopping Cart"
      description="View your shopping cart.">
    </siteMapNode>
    <siteMapNode url="~/Checkout1.aspx" title="Check Out"
      description="Complete your purchase.">
    </siteMapNode>
  </siteMapNode>
  <siteMapNode url="~/Categories.aspx" title="Categories"
    description="View our products by category">
    <siteMapNode url="~/Costumes.aspx" title="Costumes"
      ...
    ...
  </siteMapNode>
</siteMap>
```

# Description

+   • The web.sitemap file contains the XML that describes the navigation hierarchy of an ASP.NET application.
+   • To create a site map, you nest siteMapNode elements within other siteMapNode elements. However, you don't have to include all the pages of a web site in the site map.