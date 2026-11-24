# # Page Usability Checklist

Mastering the technology for building a Web site is necessary, but often it's not sufficient.
Your site must be able to attract people and make them return on a regular basis. A site must
surely provide valuable content and services, but that might not be good enough if that
content and those great services are hard to find, understand, and consume.

There are three fundamental items that any developers of any Web sites must tick off
their to-do list as soon and as possible: consistent cross-browser display, Search Engine
Optimization (SEO), and site navigation. Cross-browser display ensures that your pages will
look and work the same regardless of the device being used to reach it. SEO best practices
ensure that your site is ranked high by search engines and possibly appear as one of the first
links when a user searches for a related keyword. Finally, once users arrive, they must be able
to work with the site seamlessly and have an enjoyable experience. Site navigation facilities
are fundamental.

In the rest of this chapter, I'll address some of the best practices and ASP.NET techniques and
technologies to provide users with a consistent and comfortable experience while interacting
with the site.

# ## Cross-Browser Rendering

Although all client browsers these days share a common set of capabilities large enough to
implement nice Web features, the old motto of "Write once, browse everywhere" is a fairy
tale. That a page works the same across different browsers is not a foregone conclusion;
rather, it's something you have to test carefully and that might require a bit of extra work to
achieve. Especially with extremely dynamic pages full of script and HTML manipulation code,
the risk of having some markup misinterpreted is real.

Cross-browser rendering refers to the set of techniques and technologies you can use to
ensure that your pages work and look the same regardless of the browser in use. The key
idea behind cross-browser rendering is that the code within the page is able to detect the
browser ID and its known set of capabilities. Based on that, the code within the page will
then work out a solution to get the best possible markup for the device.

ASP.NET provides a specific API to detect browser capabilities programmatically and also to
keep the set of capabilities updated over time.

# ## Detecting Browser Capabilities

In ASP.NET, the central repository for browser information is the Browser property on the
HttpRequest object. Here's how it is defined:

```
public HttpBrowserCapabilities Browser
{
    get { ... }
    set { ... }
}
```