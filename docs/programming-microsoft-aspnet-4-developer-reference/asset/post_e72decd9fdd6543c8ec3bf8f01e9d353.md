
## Dealing with Postback Pages

Most ASP.NET pages do postbacks. Let's consider the page in Figure 18-8. The page has cache duration of, say, 30 seconds, but its actual output depends on the selection the user makes every time the page is displayed. The drop-down list (named Countries) has auto-postback functionality and places a POST request for the same page whenever you change the selection.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_788_0.png)

FIGURE 18-8 To properly cache pages that post back, you need to vary them by one or more parameters.

With VaryByParam set to None, you'll wait 30 seconds (or whatever the cache duration is) to have your country selection processed. It is a bit frustrating: no matter which selection you make, it is blissfully ignored and the same page is displayed.

Two points clearly emerge from this discussion. First, pages with static content are a much better fit for caching than interactive pages. Second, the postback mechanism returns a bunch of form parameters. You need to vary the cached copies of the page by the most critical of them. Varying by the selected countries is exactly what we need. The directive shown next stores each country-specific page for 30 seconds:

```
<%@ OutputCache VaryByParam="Countries" Duration="30" %>
```

The bottom line is that enabling page output caching might not be painless for interactive pages. It is free of pain and charge for relatively static pages like those describing a product, a customer, or some news.

> **Caution** A cached ASP.NET page is served more quickly than a processed page, but not as quickly as a static HTML page. However, the response time is nearly identical if the ASP.NET page is kernel-cached in IIS. Unfortunately, IIS doesn't store in its kernel-level cache ASP.NET pages requested via a POST verb and, more importantly, pages with VaryByParam or VaryByHeader. In the end, postback pages have very few chances to be cached in the IIS kernel. They are cached in the ASP.NET Cache, in downstream caching servers, or both.

## Vary by Headers

The VaryByHeader attribute and the HttpCachePolicy's VaryByHeaders property allow you to cache multiple versions of a page, according to the value of one or more HTTP headers that you specify.

If you want to cache pages by multiple headers, include a semicolon-delimited list of header names. If you want to cache a different version of the page for each different header value, set the VaryByHeader attribute to an asterisk (*). For example, the following declaration caches for one-minute pages based on the language accepted by the browser. Each language will have a different cached copy of the page output.

```
<%@ OutputCache Duration="60" VaryByParam="None"
VaryByHeader="Accept-Language" %>
```

If you opt for a programmatic approach, here's the code to use that leverages the VaryByHeaders property of the HttpCachePolicy class:

```
Response.Cache.VaryByHeaders["Accept-Language"] = true;
```

If you want to programmatically vary the pages in the cache by all HTTP header names, use the VaryByUnspecifiedParameters method of the HttpCacheVaryByHeaders class:

```
HttpCacheVaryByHeaders.VaryByUnspecifiedParameters();
```

The preceding code is equivalent to using the asterisk with the VaryByHeader attribute.

## Vary by Custom Strings

The VaryByCustom attribute in the @OutputCache directive allows you to vary the versions of page output by the value of a custom string. The string you assign to the VaryByCustom attribute simply represents the description of the algorithm employed to vary page outputs. The string is then passed to the GetVaryByCustomString method, if any, in the global.asax file. The method takes the string and returns another string that is specific to the request. Let's examine a concrete example—varying pages by the type of device that requests the page. You use, say, the string device with the VaryByCustom attribute:

```
<%@ OutputCache Duration="60" VaryByParam="None" VaryByCustom="device" %>
```

Next, you add your application-specific GetVaryByCustomString method in the global.asax file. Here's a possible implementation:

```
public override String GetVaryByCustomString(HttpContext context, String custom)
{
    if (custom == "device")
        return context.Request.Browser.Type;
    return base.GetVaryByCustomString(context, custom);
}
```

The output of the page is varied by user agent string. You can use any other custom information as long as the information is available through the HttpContext class. You can't use information that is known only when the page is loaded, such as the theme. Custom information gathered by a custom HTTP module might be used if the HTTP module parks the information in the Items collection of the HttpContext object, and as long as the HTTP module is triggered before the request to resolve the page output cache is made.

Nicely enough, the feature just described—varying pages by user agent strings—has been natively available since ASP.NET 1.0. The only difference is that it uses the keyword browser instead of device. In other words, the following code is perfectly acceptable and leverages the implementation of GetVaryByCustomString on the base HttpApplication class:

```
<%@ OutputCache Duration="60" VaryByParam="None" VaryByCustom="browser" %>
```

You use the SetVaryByCustom method on the HttpCachePolicy class if you don't like the declarative approach:

```
Response.Cache.SetVaryByCustom("browser");
```

## Caching Portions of ASP.NET Pages

The capability of caching the output of Web pages adds a lot of power to your programming arsenal, but sometimes caching the entire content of a page is not possible or it's just impractical. Some pages, in fact, are made of pieces with radically different features as far as cacheability is concerned. In these situations, being able to cache portions of a page is an incredible added value.

If caching the entire page is impractical, you can always opt for partial caching. Partial caching leverages the concept of ASP.NET user controls—that is, small, nested pages that inherit several features of the page. In particular, user controls can be cached individually based on the browser, GET and POST parameters, and the value of a particular set of properties.

Let's start with a quick introduction of user controls.

## What's a User Control, Anyway?

A user control is a Web form saved to a distinct file with an .ascx extension. The similarity between user controls and pages is not coincidental. You create a user control in much the same way you create a Web form, and a user control is made of any combination of server and client controls sewn together with server and client script code. After it is created, the user control can be inserted in an ASP.NET page like any other server control. ASP.NET pages see the user control as an atomic, encapsulated component and work with it as with any other built-in Web control.

The internal content of the user control is hidden to the host page. However, the user control can define a public programming interface and filter access to its constituent controls via properties, methods, and events.

User controls and pages have so much in common that transforming a page, or a part of it, into a user control is no big deal. You copy the portion of the page of interest to a new .ascx file and make sure the user control does not contain any of the following tags: <html>, <body>, or <form>. You complete the work by associating a code-behind file (or a <script runat="server"> block) to code the expected behavior of the user control. Finally, you add a @Control directive in lieu of the @Page directive. Here's an example of a user control:

```
<%@ Control Language="C#" CodeBehind="Message.ascx.cs" Inherits="Message" %>
<span style="color:<%= ForeColor%>"><%= Text%></span>
```

Here's the related code-behind class:

```
public partial class Message : System.Web.UI.UserControl
{
    public String ForeColor;
    public String Text;
}
```

To insert a user control into an ASP.NET page, you drag it from the project onto the Web form, when in design mode. Visual Studio .NET registers the user control with the page and prepares the environment for you to start adding code.

```
<%@ Page Language="C#" CodeBehind="Test.aspx.cs" Inherits="TestUserCtrl" %>
<%@ Register Src="Message.ascx" TagName="Message" TagPrefix="x" %>
<html><body>
<form id="form1" runat="server">
    <x:Message ID="Message1" runat="server" />
</form>
</body></html>
```

In the page code-behind class, you work the Message1 variable as you would do with any other server control:

```
protected void Page_Load(Object sender, EventArgs e)
{
    Message1.ForeColor = "blue";
    Message1.Text = "Hello world";
}
```
