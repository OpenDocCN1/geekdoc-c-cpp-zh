# The page events that can be used to get and save session state data

| Event | Handler name | Description |
|---|---|---|
| Load | Page_Load | This event occurs when a page is requested from the server, after all controls have been initialized and view state has been restored. You can use the handler for this event to test whether the session state object already exists, to get data from it if it does, and to create one if it doesn't. |
| PreRender | Page_PreRender | This event occurs after all the control events for the page have been processed but before the HTML that will be sent back to the browser is generated. You can use it to update value-type variables in the object, but you don't need to do that for reference-type variables. |

# A Load event handler that gets the session state object named cart

```
private CartItemList cart;
protected void Page_Load(object sender, EventArgs e)
{
    cart = CartItemList.GetCart();
    if (!IsPostBack) DisplayCart();
}
```

# A Click event handler that updates the cart object

```
protected void btnRemove_Click(object sender, EventArgs e)
{
    if (cart.Count > 0)
    {
        if (lstCart.SelectedIndex > -1)
        {
            cart.RemoveAt(lstCart.SelectedIndex);
            DisplayCart();
        }
        else
        {
            lblMessage.Text = "Please select the item you want to remove.";
        }
    }
}
```

# A PreRender event handler that updates a value in the cart object

```
protected void Page_PreRender(object sender, EventArgs e)
{
    cart["Count"] = sessionCount;
}
```

# Description

+   - You only need to update a session state item explicitly if it's stored in a value-type variable, like an integer. If it's stored in a reference-type variable, like a custom object, the session state item is updated when the variable is updated. That's because the variable is a pointer to the object that's updated.