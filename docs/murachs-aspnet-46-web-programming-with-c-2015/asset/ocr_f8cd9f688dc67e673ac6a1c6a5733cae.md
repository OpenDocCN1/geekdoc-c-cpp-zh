# How to force a page to use a secure connection

When you build a complete web application, you usually include navigation features such as menus or hyperlinks that guide the user from page to page. Unfortunately, users sometimes bypass your navigation features and access pages in your application directly. For example, a user might bookmark a page in your application and return to it later. Other users might simply type the URL of individual pages in your application into their browser’s address bar. Some users do this innocently; others do it in an attempt to bypass your application’s security features.

Because of that, a page that should use TLS/SSL to send or receive sensitive information shouldn’t assume that a secure connection has been established. Instead, it should check for a secure connection and establish one if necessary. To do that, you can use the properties of the HttpRequest class shown in figure 19-5.

To check for a secure connection, you use the IsSecureConnection property. Then, if the connection isn’t secure, you can switch to a secure connection as shown in the first example in this figure. This example uses the same technique that was shown in the previous figure, and it’s appropriate if you’re using IIS Express. Notice that you typically include this code at the beginning of the Load method for the page. That way, you can be sure that no other code is executed until a secure connection is established.

Note that this technique can be simplified if you’re using a server other than IIS Express. If you’re using IIS on your local computer, for example, no port number is required. Instead, you include the localhost domain name, followed by the application path like this:

```
https://localhost/aspnet_46/Ch19Cart/
```

In this case, you can use the technique shown in the second example. Here, the Url property is used to retrieve the URL for the page. Then, this URL is modified so it uses the HTTPS protocol. After you do that, you can use the Redirect method to redirect the browser using the new URL.