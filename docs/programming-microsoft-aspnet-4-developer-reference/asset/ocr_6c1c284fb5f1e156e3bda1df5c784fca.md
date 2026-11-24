content exposed by pages. HTML pages can include a couple of interesting meta tags in their <head> section. These meta tags are keywords and description:

```
<head>
    <meta name="keywords" content="ASP.NET Web Forms, Book, Training" />
    <meta name="description" content="This book explains how ASP.NET works so that you
    find out yourself how to do things." />
    ...
</head>
```

In ASP.NET 4, you can set the keywords and description attributes easily through a pair of new properties added to the Page class. (See Chapter 5.) Today, however, the importance of the keywords meta tag is diminished. Bing and Google, for example, have both stated explicitly that they don't use keywords declared in the <head> of the page but actually extract real keywords from the content. In light of this, using the keywords meta tag to list your page keywords is hardly a bad thing, but it is not a decisive factor in determining the final ranking. A common use of the keywords meta tag today is also to associate your page with misspelled keywords. For example, if your page is about tennis, the engine will easily figure that out from the content and rank it accordingly. However, if you list words like tenis in the keywords, you have a better chance of your page being picked up when the user mistypes words.

The description meta tag, instead, is more relevant, even though it's not specifically for raising the rank. If a description meta tag is found, search engines embed that content in the result page instead of creating their own description. If the description is attractive enough, your page has more chances to be clicked. A description is ideally around 200 characters and should read well and be informative.

Search engines don't like many things that often populate Web pages. They don't like duplicated URLs, for example. If there are two or more URLs used to get the same content, search engines tend to lower the page ranking. This happens even if you have subdomains, such as www.yourserver.com and yourserver.com. Without a permanent redirect being configured at the Internet Information Services (IIS) level, your home page will suffer.

Search engines don't like query strings, hidden fields, Flash/Silverlight components, or rich JavaScript content. All these things make the page harder to analyze. Search engines, instead, love plain anchor tags, title attributes, and alt attributes—plain HTML.

If not properly handled, redirects are also problematic because they can lead to duplicated URLs. Classic redirects we perform through Response.Redirect result in an HTTP 302 status code. As developers, we tend to forget that HTTP 302 indicates a temporary redirect. A temporary redirect therefore tells engines that eventually the page being moved will return to its original location. If this doesn't happen, engines keep on storing two locations for the same content. A permanent redirect is HTTP 301, which in ASP.NET 4 is enforced by a new method—Response.PermanentRedirect.

Query strings should be avoided too. Ideally, URLs should be extensionless and represent a meaningful path within the content of the page. URL rewriting is an ASP.NET technique that