
## Common members of the StateBag class

| Indexer | Description |
|---|---|
| [name] | The value of the view state item with the specified name. If you set the value of an item that doesn't exist, that item is created. |
| Property | Description |
| Count | The number of items in the view state collection. |
| Keys | A collection of keys for all of the items in the view state collection. |
| Values | A collection of values for all of the items in the view state collection. |
| Method | Description |
| Add(name, value) | Adds an item to the view state collection. If the item already exists, its value is updated. |
| Clear() | Removes all items from the view state collection. |
| Remove(name) | Removes the item with the specified name from the view state collection. |

## A statement that adds or updates a view state item

```
ViewState.Add("TimeStamp", DateTime.Now);
```

## Another way to add or update a view state item

```
ViewState["TimeStamp"] = DateTime.Now;
```

## A statement that retrieves the value of a view state item

```
DateTime timeStamp = (DateTime) ViewState["TimeStamp"];
```

## A statement that removes an item from view state

```
ViewState.Remove("TimeStamp");
```

## Description

- View state is implemented with a view state object that's defined by the StateBag class. This class defines a collection of view state items.
- Although the form and control properties are automatically saved in view state, you can also save other data in view state.
- To access the view state object for a page, you use the ViewState property of the page.

## How to use session state

In chapter 4, you learned some basic skills for using session state to save data across round trips to the browser. The topics that follow review and expand on that information.

## How to work with session state

As you have learned, ASP.NET uses session state to track the state of each user of an application. To do that, it creates a session state object that contains a unique session ID for each user's session. This ID is passed back to the browser as part of a response and returned to the server with the next request. ASP.NET can then use the session ID to get the session state object that's associated with the request.

To manage a user session, you can store data in the session state object as shown in figure 8-3. Since you've already seen how session state is used in the Shopping Cart application, you shouldn't have any trouble understanding these examples. The first one adds or updates a session state item named EMail. The second one retrieves the value of the EMail item and stores it in a string variable. And the third one removes the EMail item from session state.

All three of these examples assume that session state is being accessed from the code-behind file of a web page. In that case, you refer to the session state object by using the Session property of the page. To access session state from outside of a web page, however, you use the Session property of the HttpContext object for the current request as illustrated in the fourth example.

## Common members of the HttpSessionState class

| Indexer | Description |
|---|---|
| [name] | The value of the session state item with the specified name. If you set the value of an item that doesn't exist, that item is created. |
| Property | Description |
| SessionID | The unique ID of the session. |
| Count | The number of items in the session state collection. |
| Method | Description |
| Add(name, value) | Adds an item to the session state collection. If the item already exists, its value is updated. |
| Clear() | Removes all items from the session state collection. |
| Remove(name) | Removes the item with the specified name from the session state collection. |

## A statement that adds or updates a session state item

```
Session["Email"] = email;
```

## A statement that retrieves the value of a session state item

```
string email = Session["Email"].ToString();
```

## A statement that removes an item from session state

```
Session.Remove("Email");
```

## A statement that retrieves a session state item from a non-page class

```
string email = HttpContext.Current.Session["Email"].ToString();
```

## Description

- ASP.NET uses session state to track the state of each user of an application. To do that, it creates a session state object that contains a session ID. This ID is passed to the browser and then back to the server with the next request so the server can identify the session state object associated with that request.
- Because session state sends only the session ID to the browser, it doesn't slow response time. By default, though, session state objects are maintained in server memory so they can slow performance on the server side.
- To work with the data in session state, you use the HttpSessionState class, which defines a collection of session state items.
- To access the session state object from the code-behind file for a web form, use the Session property of the page.
- To access the session state object from a class other than a code-behind file, use the Current property of the HttpContext class to get the HttpContext object for the current request. Then, use the Session property to get the session state object.

## When to save and retrieve session state items

Most ASP.NET developers use session state in a consistent way. First, an application retrieves data from session state and stores it in variables. Then, the application uses these variables when it processes the user events. Finally, the application saves the updated variables back to session state so they can be retrieved the next time the page is posted back to the server.

If an item in session state is used within a single method in an application, you can retrieve, process, and save that item within that method. However, it's more common for an application to use a session state item in two or more methods. Because of that, it makes sense to retrieve the item when the application first starts and save it just before it ends. To do that, you can use the Load and PreRender events of the page, as shown in figure 8-4.

The first two examples in this figure are taken from the Shopping Cart application of chapter 4 so you shouldn't have any trouble understanding them. The first example uses the GetCart method of the CartItemList class to get a CartItemList object from the session state object, and it stores it in a variable named cart. The second example updates the cart by removing an item from it if an item in the cart is selected.

The third example shows how to use an event handler for the PreRender event to update an item named "Count" with the value of a variable named sessionCount. Note, however, that this event handler is only needed because sessionCount is a value-based variable, which means that the value is actually stored in the variable.

In contrast, if you update a reference-type variable such as a string or other object variable, the session state item is updated automatically when you update the object. That's because the variable contains a pointer to the object, not the data itself. Then, since the session state item also contains a pointer to that object, you don't have to update the session state item explicitly. That's the way the CartItemList object in the session state object is handled in the first two examples in this figure.

## The event handlers that can be used to get and save session state data

| Event | Handler name | Description |
|---|---|---|
| Load | Page_Load | This event occurs when a page is requested from the server, after all controls have been initialized and view state has been restored. You can use the handler for this event to test whether the session state object already exists, to get data from it if it does, and to create one if it doesn't. |
| PreRender | Page_PreRender | This event occurs after all the control events for the page have been processed but before the HTML that will be sent back to the browser is generated. You can use it to update value-type variables in the object, but you don't need to do that for reference-type variables. |

## A Load event handler that gets the session state object named cart

```
private CartItemList cart;
protected void Page_Load(object sender, EventArgs e)
{
    //retrieve cart object from session state on every post back
    cart = CartItemList.GetCart();
    ...
    ...
}
```

## A Click event handler that updates the cart object

```
protected void btnRemove_Click(object sender, EventArgs e)
{
    //if cart contains items and user has selected an item...
    if (cart.Count > 0) {
        if (lstCart.SelectedIndex > -1) {
            //remove selected item from cart and re-display cart
            cart.RemoveAt(lstCart.SelectedIndex);
            this.DisplayCart();
        }
        else //if no item is selected, notify user
            lblMessage.Text = "Please select an item to remove.";
    }
}
```

## A PreRender event handler that updates a value in the cart object

```
protected void Page_PreRender(object sender, EventArgs e)
{
    cart["Count"] = sessionCount;
}
```

## Description

- You only need to update a session state item explicitly if it's stored in a value-type variable. If it's stored in a reference-type variable, the session state item is updated when the variable is updated because the variable is a pointer to the object that's updated.
