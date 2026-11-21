
## How to use session state

In chapter 1, you learned that HTTP is a stateless protocol. You also learned that ASP.NET uses session state to keep track of each user session and that you can use session state to maintain program values across executions of an application. Now, you'll learn how to use session state.

### How session state works

Figure 4-12 shows how session state solves the problem of state management for ASP.NET applications. As you can see, session state tracks individual user sessions by creating a session state object for each user's session. This object contains a session ID that uniquely identifies the session. This session ID is passed back to the browser along with the HTTP response. Then, if the browser makes another request, the session ID is included in the request so ASP.NET can identify the session. ASP.NET then matches the session with the session state object that was previously saved.

By default, ASP.NET sends the session ID to the browser as a cookie. Then, when the browser sends another request to the server, it automatically includes the cookie that contains the session ID with the request. In section 2, you'll learn more about how cookies work. You'll also learn how to implement session state by including the session ID in the URL for a page instead of in a cookie.

Although ASP.NET automatically uses session state to track user sessions, you can also use it to store your own data across executions of an application. This figure lists three typical reasons for doing that. First, you can use session state to maintain information about the user. After a user logs in to an application, for example, you can use the login information to retrieve information about the user from a file or a database. Then, you can store that information in the session state object so it's available each time the application is executed.

Second, you can use session state to save objects that the user is working with. To illustrate, consider a maintenance application that lets the user change customer records. In that case, you can save the customer record that's currently being modified in the session state object so it's available the next time the application is executed.

Third, you can use session state to keep track of the operation a user is currently performing. For example, if a maintenance application lets the user add or change customer records, you can save an item in the session state object that indicates if the user is currently adding or changing a record. That way, the application can determine how to proceed each time it's executed.

## How ASP.NET maintains the state of a session

![](img/5cb033197cf93d63092d2de16fc45438_170_0.png)

### Typical uses for session state

- To keep information about the user, such as the user’s name or whether the user has registered.
- To save objects the user is working with, such as a shopping cart or a customer record.
- To keep track of pending operations, such as what steps the user has completed while placing an order.

### Description

- ASP.NET uses *session state* to track the state of each user of an application. To do that, it creates a *session state object*.
- The session state object includes a *session ID* that’s sent back to the browser as a *cookie*. Then, the browser automatically returns the session ID cookie to the server with each request so the server can associate the browser with an existing session state object.
- If you want your application to work on browsers that don’t support cookies, you can configure ASP.NET to encode the session ID in the URL for each page of the application. You’ll learn more about this in chapter 8.
- You can use the session state object to store and retrieve items across executions of an application.

## How to work with data in session state

Figure 4-13 shows how you can use the session state object to store application data. To do that, you use the members of this object, which is created from the HttpSessionState class. To access this object from a web form, you use the Session property of the page.

The session state object contains a collection of items that consist of the item names and their values. One way to add an item to this collection is to use the indexer as shown in the first example. Here, an object named cart is assigned to a session state item named Cart. If the Cart item doesn't exist when this statement is executed, it will be created. Otherwise, the value of the Cart item will be updated.

Another way to add an item to the session state collection is to use the Add method, as in the second example. Here again, if the item already exists, it's updated when the Add method is executed. Otherwise, it's added to the collection.

You can also use the indexer to retrieve the value of an item from the session state collection, as in the third example. Here, the value of the Cart item is retrieved and assigned to the cart variable. Since the value of a session state item is stored as an Object type, you typically cast it to the appropriate type. In this example, the value of the Cart item is cast to a SortedList and the cart variable that it's assigned to is defined as a SortedList.

Because the session state object uses valuable server memory, you should avoid using it to store large items. Or, if you must store large items in session state, you should remove the items as soon as you're done with them. To do that, you use the Remove method as in the fourth example in this figure.

The first four examples in this figure use the Session property of the page to access the session state object. Because Session is a property of the System.Web.UI.Page class, however, you can only use this property from a class that inherits the System.Web.UI.Page class. In other words, you can only use it from a code-behind file for a page.

To access session state from a class that doesn't inherit the System.Web.UI.Page class, such as a database or business class, you use the Session property of the HttpContext object for the current request. To get this HttpContext object, you use the Current property of the HttpContext class as illustrated in the last example in this figure.

## Common members of the HttpSessionState class

| Property | Description |
|---|---|
| SessionID | The unique ID of the session. |
| Count | The number of items in the session state collection. |
| Indexer | Description |
| [name] | The value of the session state item with the specified name. |
| Method | Description |
| Add(name, value) | Adds an item to the session state collection. |
| Clear() | Removes all items from the session state collection. |
| Remove(name) | Removes the item with the specified name from the session state collection. |

### A statement that adds or updates a session state item

```
Session["Cart"] = cart;
```

### Another way to add or update a session state item

```
Session.Add("Cart", cart);
```

### A statement that retrieves the value of a session state item

```
SortedList cart = (SortedList) Session["Cart"];
```

### A statement that removes an item from session state

```
Session.Remove("Cart");
```

### A statement that retrieves the value of a session state item from a class that doesn't inherit System.Web.UI.Page

```
SortedList cart = (SortedList) HttpContext.Current.Session["Cart"];
```

### Description

- The session state object is created from the HttpSessionState class, which defines a collection of session state items.
- To access the session state object from the code-behind file for a web form, use the Session property of the page.
- To access the session state object from a class other than the code-behind file for a web form, use the Current property of the HttpContext class to get the HttpContext object for the current request. This object contains information about the HTTP request. Then, you can use its Session property to get the session state object.
- By default, session state objects are maintained in server memory. As a result, you should avoid storing large items in session state.
