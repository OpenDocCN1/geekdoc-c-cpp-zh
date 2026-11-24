CSS style and are a static part of the page. The more you use JavaScript, the more you can appeal to users. However, the more you require from the equipment of your users, the more likely you will be to raise SEO issues and screen-reader issues for users with disabilities. These are possible drawbacks of excessive use of JavaScript in the navigation system of a page. Finally, a navigation system should always provide an easy-to-reach link to the home page. A visitor might not land at your site from the main door, so once the user is there, you might want to show him the way to the home page.

In ASP.NET, the site navigation API allows you to define the map of the site and provide a declarative description of how it is laid out. By using the site navigation API, you define the hierarchy of pages you have and group them to form sections and subsections of the site. ASP.NET caches this information and makes it programmatically accessible at run time. With site navigation, you store links to pages in a central location and can optionally bind those links to navigation controls, such as the TreeView and Menu controls. In addition, as mentioned, a link-based map of the site helps search engines considerably.

ASP.NET site navigation offers a number of features, including site maps to describe the logical structure of the site, site map providers to store the contents of a map and optional security access rules, and a bunch of controls to display site map information through navigation components. In this section, we discuss how to define, configure, and consume site map information.

# ## Defining Site Map Information

You start by defining the list of constituent pages and relationships between them. Exposed in a standard way, this information then will be easily consumed by site navigation controls and reflected by page output. By default, the site map is expressed through an XML file, usually named web.sitemap. (Thanks to the provider model, however, alternative data sources are possible.)

Site map information is retrieved via the currently selected site map provider. The default site map provider is registered in the root configuration file as an instance of the XmlSiteMapProvider class:

```
```xml
<siteMap>
    <providers>
        <add name="AspNetXmlSiteMapProvider"
            siteMapFile="web.sitemap"
            type="System.Web.XmlSiteMapProvider, System.Web, ..." />
    </providers>
</siteMap>
```
```

As you can see, the schema contains a siteMapFile attribute through which you indicate the name of the source file where site map information can be read from. In spite of the extension, the file must be an XML file validated against a given schema. Note that the XmlSiteMapProvider class doesn’t handle files with an extension other than .sitemap. Finally,