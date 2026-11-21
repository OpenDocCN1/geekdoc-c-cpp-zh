# # How to use ASP.NET routing

ASP.NET routing is a feature that lets you use friendly URLs for the pages of a web site. This feature provides several benefits, and it can be used with or without the site navigation controls.

# ## An introduction to ASP.NET routing and friendly URLs

As you learned in chapter 1, a URL consists of several parts, including protocol, domain, path, and file name. Also, as you learned in chapter 8, one way to pass data between the pages of a web site is to use URL encoding with query strings that are coded at the end of the URLs. This is illustrated by the first example in figure 11-7.

In contrast, when you use ASP.NET routing, the data that’s passed between pages becomes part of a friendly URL. This is illustrated by the second example in this figure. Here, the parameter is cat01, which identifies a product that has that ID in the database for the web site.

One of the main benefits of friendly URLs is improved search engine optimization, or SEO. That’s why friendly URLs are sometimes referred to as SEO-friendly URLs. The improvement in SEO happens because all of the pages with friendly URLs get archived by the search engines. In contrast, most search engines don’t archive the query string in a traditional URL.

In this figure, for example, the traditional URL with a query string is this: http://halloweenstore.com/Order.aspx?ProductID=cat01 However, most search engines will only archive this portion of it: http://halloweenstore.com/Order.aspx

In contrast, all of the friendly URLs will be archived.

Friendly URLs also benefit users because they’re easier to read and remember. For instance, you can probably imagine a customer typing the second URL in this figure into the address bar of a browser, but it’s not so easy to imagine him typing in the first one.

A third benefit of friendly URLs is that they let web developers organize their physical files without worrying about the navigation structure of the web site. In contrast, when you use traditional URLs, the physical files must mirror the navigation structure. If, for example, you want the Costumes page to be in a submenu for the Categories page, you have to place the Categories.aspx file in the root directory, and the Costumes.aspx file in the Categories directory.

The two pages and the table in this figure show how friendly URLs work. In the table, you can see that the friendly URLs have no relation to the directory structure of the site. For instance, there isn’t a Categories directory that contains a Costumes page. Instead, the Categories.aspx and Costumes.aspx files are both in the root directory. Similarly, there isn’t a directory named Shopping that contains an Order page. Instead, the Order.aspx file is in the root directory. Last, there isn’t a directory for cat01 or hippie01. Instead, those are the product IDs that have been added to the ends of the URLs.