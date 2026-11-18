# sitemap.xml

The XML sitemaps protocol allows a webmaster to inform search engines about website resources that are available for crawling. The sitemap.xml file lists the URLs for a site with additional information about each URL: when it was last updated, how often it changes, and its relative priority in relation to other URLs on the site. Sitemaps are an inclusion compliment to the robots.txt exclusion protocol that help search engines crawl the Web more intelligently. The major search engine companies—Google, Bing, Ask.com, and Yahoo!—all support the sitemaps protocol.

Sitemaps are particularly beneficial on websites where some areas of the website are not available to the browser interface, or where rich AJAX, Silverlight, or Flash content, not normally processed by search engines, is featured. Sitemaps do not replace the existing crawl-based mechanisms that search engines already use to discover URLs. Using the protocol does not guarantee that web pages will be included in search engine indexes or be ranked better in search results than they otherwise would have been.

The content of a sitemap file for a website consisting of single home page looks something like this:

```
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://www.sitemaps.org/schemas/sitemap/0.9
http://www.sitemaps.org/schemas/sitemap/0.9/sitemap.xsd">
<url>
<loc>http://example.com/</loc>
<lastmod>2006-11-18</lastmod>
<changefreq>daily</changefreq>
<priority>0.8</priority>
</url>
</urlset>
```

In addition to the file sitemap.xml, websites can provide a compressed version of the sitemap file for faster processing. A compressed sitemap file will have the name sitemap.xml.gz or sitemap.gz. There are easy-to-use online utilities for creating XML sitemaps. After a sitemap is created and installed on your site, you notify the search engines that the file exists, and you can request a new scan of your website.