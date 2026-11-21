
## A dialog box that may be displayed for secure connections

![](img/5851b0288f4f8850a77a096ee3768af3_626_0.png)

## A URL that requests a secure connection for IIS Express

https://localhost:44300/CheckOut1.aspx

## A web.config file that defines secure and unsecure path settings

```
<?xml version="1.0"?>
<configuration>
	<appSettings>
		<add key="SecureAppPath" value="//localhost:44300/" />
		<add key="UnsecureAppPath" value="//localhost:49565/" />
	</appSettings>
	<.
	.
	.</configuration>
```

## Code that retrieves the secure application path from the web.config file

```
string url = "https:"
	+ ConfigurationManager.AppSettings["SecureAppPath"] + "CheckOut1.aspx";
Response.Redirect(url);
```

## Code that returns to an unsecured connection

```
string url = "http:"
	+ ConfigurationManager.AppSettings["UnSecureAppPath"] + "Order.aspx";
Response.Redirect(url);
```

## Description

- To request a secure connection, you must use an absolute URL that specifies HTTPS as the protocol. Once you establish a secure connection, you can use relative URLs to continue using the secure connection.
- To return to an unsecured connection after using a secure connection, you must code an absolute URL that specifies the HTTP protocol.
- Instead of coding the application's path into each URL, you can store secure and unsecure paths in the appSettings section of the web.config file. That way, if the paths change, you can change them in just one location.
- You can use the AppSettings property of the ConfigurationManager class within the application to access the elements in the appSettings section of the web.config file.
- Depending on the security settings in your browser, a dialog box may be displayed before a secure connection is established or before a secure connection is closed.
- If your application is using a server other than IIS Express, you can use a single setting in the web.config file that includes the domain name and path for the application.

## How to force a page to use a secure connection

When you build a complete web application, you usually include navigation features such as menus or hyperlinks that guide the user from page to page. Unfortunately, users sometimes bypass your navigation features and access pages in your application directly. For example, a user might bookmark a page in your application and return to it later. Other users might simply type the URL of individual pages in your application into their browser’s address bar. Some users do this innocently; others do it in an attempt to bypass your application’s security features.

Because of that, a page that should use SSL to send or receive sensitive information shouldn’t assume that a secure connection has been established. Instead, it should check for a secure connection and establish one if necessary. To do that, you can use the properties of the HttpRequest class shown in figure 18-5.

To check for a secure connection, you use the IsSecureConnection property. Then, if the connection isn’t secure, you can switch to a secure connection as shown in the first example in this figure. This example uses the same technique that was shown in the previous figure, and it’s appropriate if you’re using IIS Express. Notice that you typically include this code at the beginning of the Load method for the page. That way, you can be sure that no other code is executed until a secure connection is established.

If you’re using a server other than IIS Express, you can use the technique shown in the second example. Here, the URL property is used to retrieve the URL for the page. Then, this URL is modified so it uses the HTTPS protocol. After you do that, you can use the Redirect method to redirect the browser using the new URL.

## Properties of the HttpRequest class for working with secure connections

| Property | Description |
|---|---|
| IsSecureConnection | Returns True if the current connection is secure. Otherwise, returns False. |
| Url | The URL of the current request. |

## A Page_Load method that forces the page to use a secure connection

```
protected void Page_Load(object sender, EventArgs e)
{
    if (!Request.IsSecureConnection)
    {
        string url = "https:"
            + ConfigurationManager.AppSettings["SecureAppPath"]
            + "CheckOut2.aspx";
        Response.Redirect(url);
    }
}
```

## A statement that replaces the HTTP protocol with the HTTPS protocol

```
string url = Request.Url.ToString().Replace("http:", "https:");
```

## Description

- If a page requires the user to enter sensitive information, such as passwords or credit card data, it should make sure that it’s operating on a secure connection. To do that, the page should check the IsSecureConnection property of the HttpRequest object in its Load event handler.
- If the page isn’t using a secure connection, it should switch to a secure connection to protect the privacy of the user’s data. To do that, it can replace the unsecure application path with a secure application path.
- If your application is using a server other than IIS Express, you can switch to a secure connection by replacing the HTTP protocol in the URL to HTTPS and then redirecting the browser to the new URL. To get the current URL, you can use the Url property of the HttpRequest object.

## A Halloween Store application that uses SSL

### The operation of the Halloween Store application

Figure 18-6 shows the five pages of the Halloween Store application. As you can see, this application lets the user select products and display the shopping cart without establishing a secure connection. When the user clicks the Check Out button from the Cart page, however, a secure connection is established. The secure connection is then maintained while the two Check Out pages and the Confirmation page are displayed. When the user clicks the Return to Order Page button, however, the Order page is redisplayed with an unsecured connection.

### The code for the Halloween Store application

Figure 18-7 presents the code for using SSL in the Halloween Store application. At the top of the first page of this figure, you can see the code for the Click event of the Check Out button on the Cart page. (The code for the Click event of the Check Out button on the Order page is identical.) This code creates a URL that uses the HTTPS protocol and the value of the element with the SecureAppPath key that’s specified in the appSettings section of the web.config file. Then, it redirects the browser to the first Check Out page using a secure connection.

In the code for the first Check Out page, you can see that the Load event handler checks if a secure connection has been established. If not, a URL with the HTTPS protocol is created. Then, the browser is redirected to that URL, which uses a secure connection.

If the user clicks the Continue Checkout button, a relative URL is used to display the second Check Out page, which means that the secure connection is maintained. If the user clicks the Cancel or Continue Shopping button, however, the browser is redirected to the Order page with an unsecured connection.

The code for the second Check Out page is shown in part 2 of this figure. Like the first Check Out page, its Load event handler makes sure that a secure connection is established before proceeding. In addition, if the user clicks the Cancel or Continue Shopping button, the Order page is redisplayed with an unsecured connection. If the user clicks the Accept Order button, however, the secure connection is maintained and the Confirmation page is displayed.

Some of the code for the Confirmation page is also shown in this figure. As you can see, if the user clicks the Return to Order Page button on this page, the Order page is redisplayed with an unsecured connection.
