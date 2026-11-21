
## How to redirect or transfer to another page

When you develop an application with two or more pages, you'll need to know how to go from one page to another page. For example, when the user clicks the Add to Cart button on the Order page of the Shopping Cart application, the Cart page should be displayed. Similarly, when the user clicks the Continue Shopping button on the Cart page, the Order page should be displayed. Figure 4-5 presents three ways to do that.

When you use the Transfer method of the HttpServerUtility class, ASP.NET immediately terminates the execution of the current page. Then, it loads and executes the page specified in the Transfer method and returns it to the browser. The drawback to using this method is that when the new page is sent to the browser, the browser has no way of knowing that the application returned a different page. As a result, the URL for the original page is still displayed in the browser's address box. Sometimes that's what you want, but know that this can be confusing to the user and also prevents the user from bookmarking the page.

The Redirect method of the HttpResponse class works somewhat differently. When this method is executed, it sends a special message called an HTTP redirect message back to the browser. This message causes the browser to send a new HTTP request to the server to request the new page. Then, the server processes the page and sends it back to the browser. That way, the URL in the browser's address box matches the page being displayed. Although it requires an extra round trip, the user friendliness of this method usually outweighs the small performance gain that you get when you use the Transfer method. Most of the time, then, this is the method you'll use in your applications.

Unlike the Transfer and Redirect methods, the RedirectPermanent method is typically used when a page is physically moved or renamed within a web application. Suppose, for example, that you create a web application that includes a page named Products.aspx that's stored in the project folder. But later, you decide to create a subfolder named Customer, and you move the Products page to this folder. Then, you can use the RedirectPermanent method as in the third example in this figure to redirect to the page. The main advantage of using this method is that search engines will store the new URL. That way, if the page is requested at the old location, it can be displayed from its new location.

### The Transfer method of the HttpServerUtility class

| Method | Description |
|---|---|
| Transfer(URL) | Terminates the execution of the current page and transfers control to the page at the specified URL. |

### The Redirect and RedirectPermanent methods of the HttpResponse class

| Method | Description |
|---|---|
| Redirect(URL) | Redirects the client to the specified URL and terminates the execution of the current page. |
| RedirectPermanent(URL) | Permanently redirects to the specified URL and terminates the execution of the current page. |

### Code that transfers control to another page

```
Server.Transfer("Cart.aspx");
```

### Code that redirects the client to another page

```
Response.Redirect("Cart.aspx");
```

### Code that permanently redirects the client to another page

```
Response.RedirectPermanent("Customer/Products.aspx");
```

### Description

- The Transfer method is a member of the HttpServerUtility class, which contains helper methods for processing web requests. To refer to this class, you use the Server property of the page.
- The Redirect and RedirectPermanent methods are members of the HttpResponse class, which contains information about the response. To refer to this class, you use the Response property of the page.
- When you use the Transfer method, the current page is terminated and a new page is processed in its place. This processing is efficient because it takes place on the server, but the URL in the browser's address bar isn't updated.
- When you use the Redirect method, the server sends a special message to the browser called an HTTP redirect message. Then, the browser sends an HTTP request to the server that requests the new page. This requires an extra round trip, but the URL for the current page is shown in the browser's address bar.
- If you change the name or location of a page, you can use the RedirectPermanent method to identify the new URL for the page. Then, search engines will store that URL and use it to display the page when they receive a request for the old URL.

## How to use cross-page posting

A fourth way to transfer to a different web page is to use cross-page posting as described in figure 4-6. To use cross-page posting, you specify the URL of another page in the PostBackUrl property of a button control. Then, when the user clicks the button, an HTTP Post message that contains the URL specified by the PostBackUrl property is sent back to the server. As a result, the page with that URL is loaded and executed instead of the page that was originally displayed.

For example, the Go to Cart button on the Order page uses cross-page posting to go to the Cart page. As a result, the PostBackUrl property of this button is set to Cart.aspx as shown in this figure. Then, when the user clicks the Go to Cart button, ASP.NET loads and executes the Cart.aspx page instead of the Order.aspx page.

Notice that the URL in the PostBackUrl property of this control starts with a tilde (~) operator. This operator is added automatically when you set the PostBackUrl property from the Properties window, and you’ll learn more about it in the next topic.

If the user enters data into one or more controls on a page that uses cross-page posting, you can use the PreviousPage property to retrieve the data entered by the user. Usually, you’ll do this in the page’s Load event handler. As the example in this figure shows, you should first check to make sure that the PreviousPage property refers to a valid object. If it doesn’t, it means that either the page isn’t being loaded as the result of a cross-page posting, or the request came from another web application. In either case, no previous page is available.

If the PreviousPage property refers to a valid object, there are two ways you can use it to retrieve data from the previous page. First, you can use the FindControl method to find a control on the previous page. Because this method returns an object, you’ll need to cast it to the appropriate control before you can work with its properties. For example, the code in this figure finds a text box on the previous page, casts it to a text box, and then uses its Text property to retrieve the data that the text box contains.

The other alternative is to use custom properties as in the third example in this figure. This requires code in two more places. First, you must add a custom property in the code-behind file of the previous page. Second, you must add a PreviousPageType directive at the top of the aspx file of the new page, just below the Page directive. Once these two pieces of code are in place, the custom property is available from the PreviousPage object.

Because of the extra programming that’s required to retrieve data entered by the user, cross-page posting is best used when no user input needs to be processed. For instance, since no data needs to be processed when the user clicks the Go to Cart button on the Order page, cross-page posting is used instead of the Response.Redirect or Server.Transfer method. However, the Response.Redirect method is used for the Add to Cart button on the Order page so the selected product and the quantity entered by the user can be easily retrieved.

### The PostBackUrl property of the Button control

| Property | Description |
|---|---|
| PostBackUrl | Specifies the URL of the page that should be requested when the user clicks the button. |

### Members of the Page class used with cross-page posting

| Property | Description |
|---|---|
| PreviousPage | Returns a Page object that represents the previous page. |

| Method | Description |
|---|---|
| FindControl(id) | Returns a Control object with the specified id. You must cast the Control object to a specific control before you can work with it. |

### The aspx code for a button that posts to a different page

```
<asp:Button ID="btnCart" runat="server" Text="Go to Cart" CausesValidation="False" PostBackUrl="~/Cart.aspx" />
```

### How to use the FindControl method to get data from another page

```
if (PreviousPage != null) {
TextBox txtQuantity =
(TextBox) PreviousPage.FindControl("txtQuantity");
lblQuantity.Text = txtQuantity.Text;
}
```

### How to use a custom property to get data from a previous page

### Code that sets a property in the previous page

```
public string QuantityText {
get { return this.txtQuantity.Text; }
}
```

### A PreviousPageType directive in the new page

```
<%@ PreviousPageType VirtualPath="~/Order.aspx" %>
```

### Code in the new page that gets the value from the property

```
if (PreviousPage != null)
lblQuantity.Text = PreviousPage.QuantityText;
```

### Description

- Cross-page posting lets you use the PostBackUrl property of a button to specify the page that should be requested when the user clicks the button.
- When you post to another page, the previous page is available via the PreviousPage property. Then, you use the FindControl method or custom properties to retrieve data entered by the user.
- If you use custom properties, you must set the PreviousPageType directive right below the Page directive at the top of the aspx file.

Figure 4-6 How to use cross-page posting
