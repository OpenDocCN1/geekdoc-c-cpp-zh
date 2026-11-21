# The Transfer method of the HttpServerUtility class

| Method | Description |
| :--- | :--- |
| Transfer(URL) | Terminates the execution of the current page and transfers control to the page at the specified URL. |

# The Redirect and RedirectPermanent methods of the HttpResponse class

| Method | Description |
| :--- | :--- |
| Redirect(URL) | Redirects the client to the specified URL and terminates the execution of the current page. |
| RedirectPermanent(URL) | Permanently redirects to the specified URL and terminates the execution of the current page. |

# Code that transfers control to another page

```
Server.Transfer("Cart.aspx");
```

# Code that redirects the client to another page

```
Response.Redirect("Cart.aspx");
```

# Code that permanently redirects the client to another page

```
Response.RedirectPermanent("Customer/Products.aspx");
```

# Description

+   * The Transfer method is a member of the HttpServerUtility class, which contains helper methods for processing web requests. To refer to this class, you use the Server property of the page.
+   * The Redirect and RedirectPermanent methods are members of the HttpResponse class, which contains information about the response. To refer to this class, you use the Response property of the page.
+   * When you use the Transfer method, the current page is terminated and a new page is processed in its place. This processing is efficient because it takes place on the server, but the URL in the browser's address bar isn't updated.
+   * When you use the Redirect method, the server sends a special message to the browser called an HTTP redirect message. Then, the browser sends an HTTP request to the server that requests the new page. This requires an extra round trip, but the URL for the current page is shown in the browser's address bar.
+   * If you change the name or location of a page, you can use the RedirectPermanent method to identify the new URL for the page. Then, search engines will store that URL and use it to display the page when they receive a request for the old URL.