
## Common members of the HttpCookieCollection class

| Indexer | Description |
|---|---|
| [name] | The cookie with the specified name. |
| Property | Description |
| Count | The number of cookies in the collection. |
| Method | Description |
| Add(cookie) | Adds a cookie to the collection. |
| Clear() | Removes all cookies from the collection. |
| Remove(name) | Removes the cookie with the specified name from the collection. |

## A method that creates a new cookie and adds it to the HttpResponse object

```csharp
private void AddCookie()
{
    HttpCookie nameCookie = new HttpCookie("UserName", txtUserName.Text);
    nameCookie.Expires = DateTime.Now.AddYears(1);
    Response.Cookies.Add(nameCookie);
}
```

## A method that retrieves the value of a cookie from the HttpRequest object

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    if ((Request.Cookies["UserName"] == null))
    lblUserName.Text = "Welcome back, "
    + Request.Cookies["UserName"].Value + ".";
}
```

## A method that deletes a persistent cookie

```csharp
private void deleteCookie()
{
    HttpCookie nameCookie = new HttpCookie("UserName");
    nameCookie.Expires = DateTime.Now.AddSeconds(-1);
    Response.Cookies.Add(nameCookie);
}
```

## Description

- Cookies are managed in collections defined by the HttpCookieCollection class.
- To access the cookies collection for a request or response, use the Cookies property of the HttpRequest or HttpResponse object. To refer to these objects, use the Request and Response properties of the page.
- To delete a persistent cookie, create a cookie with the same name as the cookie you want to delete and set its Expires property to a time that has already passed. Then, when the client's system detects that the cookie has expired, it deletes it.

## How to enable or disable cookies

If an application relies on the use of cookies, you'll want to be sure that cookies are enabled in your browser as you test the application. Conversely, to test an application that's intended to work even if cookies have been disabled, you'll need to disable cookies in your browser. To do that, you can use the techniques presented in figure 8-11.

If you're using Internet Explorer, you use a slider control to determine what cookies are allowed. The default setting is Medium, which enables both session and persistent cookies. To disable both types of cookies, you can select a privacy setting that blocks all cookies. Alternatively, you can use the dialog box that's displayed when you click the Advanced button to override the default settings so your browser accepts session cookies but disables persistent cookies.

This figure also describes how to enable or disable cookies if you're using Google Chrome or Mozilla Firefox. Although these techniques differ from browser to browser and they may change in later browser versions, you should be able to figure out what you need to do for any browser that you use.

## An Internet Explorer dialog box with disabled cookies

![](img/5851b0288f4f8850a77a096ee3768af3_306_0.png)

## How to enable or disable cookies for Internet Explorer

- 1. Select the Tools>Internet Options command.
- 2. Select the Privacy tab, then use the slider control to set the security level to accept or block cookies.
- 3. To enable or disable persistent cookies and session cookies separately, click the Advanced button and select from the advanced privacy settings.

## How to enable or disable cookies for Google Chrome

- 1. Click the menu icon to the right of the address bar, and then select Settings.
- 2. Scroll to the bottom of the page and click on the Show Advanced Settings link.
- 3. Select Privacy and then Content Settings, then select the Block Sites From Setting Any Data button.

## How to enable or disable cookies for Mozilla Firefox

- 1. Select the Tools>Options command from the menu bar.
- 2. Click the Privacy icon, then select the Use Custom Settings for History option from the Firefox Will drop-down list.
- 3. Check or uncheck the Accept Cookies From Sites option, and select an item from the Keep Until drop-down list.

## How to use URL encoding

URL encoding provides another way to maintain state by storing information in a page on the client. This information is stored in a query string that’s added to the end of the URL, as shown in figure 8-12. Since using query strings is a common technique, you’ve probably seen them used on search sites like Google and shopping sites like Ebay and Amazon.

At the top of this figure, you can see two URLs that include query strings. The first one includes a single attribute named cat (for category), and the second one includes two attributes named cat and prod. As you can see, you add a query string by coding a question mark after the URL. Then, you code the name of the first attribute, an equal sign, and the value you want to assign to the attribute. To include another attribute, you code an ampersand (&), followed by the name and value of the attribute.

In most cases, you’ll use query strings within hyperlinks or anchor (<a>) elements to pass information from one page of an application to another. The second example in this figure shows how to use query strings with hyperlinks. Here, the NavigateUrl attribute of the hyperlink indicates that it will link to a page named Product.aspx. In addition, the URL includes a query string that contains a Category and a product value. The Product page can then use these values to display information for the specified product.

You use query strings with anchor elements in the much the same way. This is illustrated in the third example in this figure. Here, the href attribute specifies the URL with the query string.

To retrieve the values included in a query string, you use the QueryString property of the Request object as illustrated in the fourth example. The two statements in this example retrieve the two values passed by the query string in the second and third examples.

The fifth example shows that you can also use query strings in the URLs that you code for Redirect, RedirectPermanent, or Transfer methods. Here, the URL contains a query string with a single attribute that contains a category ID. You should also realize that you can code query strings in the PostBackUrl attribute of a button control, although you’re not likely to do that.

The last example shows a relatively new way to store information in a URL. This type of URL is often called an SEO-friendly URL, or just a friendly URL, because search engines won’t archive the query strings in normal URLs. With friendly URLs, though, the search engines will archive the entire URLs. They are also called friendly URLs because they’re easier for users to read and remember.

Although SEO-friendly URLs require some additional coding, ASP.NET has a routing framework that makes them easy to work with. You’ll learn more about this in chapter 11.

## Two URLs with query strings

```
~/Order.aspx?cat=costumes
~/Order.aspx?cat=props&prod=rat01
```

## A hyperlink with a URL that includes a query string

```
<asp:Hyperlink ID="Hyperlink1" runat="server"
NavigateUrl="~/Product.aspx?cat=fx&amp;prod=fog01">Fog machine
</asp:HyperLink>
```

## An anchor element with a URL that includes a query string

```
<a href="product.aspx?cat=fx&prod=fog01">Fog machine</a>
```

## Statements that retrieve the values of the query string attributes

```
string categoryID = Request.QueryString["cat"];
string productID = Request.QueryString["prod"];
```

## Code that uses a URL with a query string in a Redirect method

```
Response.Redirect("~/Order.aspx?cat=" + categoryID);
```

## A SEO-friendly URL

```
~/Order.aspx/props/rat01
```

## Description

- When you use URL encoding, a query string that consists of attribute/value pairs is added to the end of a URL. Query strings are frequently used in hyperlinks and anchor <> elements to pass information from one page of an application to another or to display different information on the same page.

- Query strings can also be used in the URLs that are specified for Response.Redirect, Response.RedirectPermanent, or Server.Transfer calls, and they can be used in the PostBackUrl property of a button control.

- When you use a hyperlink, an anchor element, or a Redirect or Transfer method that specifies a URL for the current page, the page is processed as if it’s being requested for the first time.

- To code a query string, follow the URL with a question mark, the name of the attribute, an equal sign, and a value. To code two or more attributes, separate them with ampersands (&) and don’t include any spaces in the query string.

- To retrieve the value of a query string attribute, use the QueryString property of the HttpRequest object and specify the attribute name. To refer to the HttpRequest object, use the Request property of the page.

- Different browsers impose different limits on the number of characters in the query string of a URL. Most browsers provide for a URL with at least 2000 characters, however.

- A recent development with URL encoding is SEO-friendly URLs that can improve search engine optimization. You’ll learn more about them in chapter 11.
