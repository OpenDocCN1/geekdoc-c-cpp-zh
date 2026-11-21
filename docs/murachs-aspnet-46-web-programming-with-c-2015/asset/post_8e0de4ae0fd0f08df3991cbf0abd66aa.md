
## The aspx code for the Cart page

Figure 4-19 shows the aspx code in the container div for the second page of the Shopping Cart application, Cart.aspx, also shown in figure 4-1. Here, the shopping cart is displayed in a ListBox control, and the Bootstrap columns for this page causes the Remove and Empty buttons to flow to the right of the list box.

These two buttons, as well as the CheckOut button, use an OnClick property to name the event handler that's executed when the button is clicked. In contrast, the Continue button uses the PostBackUrl property to return to the Order.aspx page. All four buttons are styled using the Bootstrap button classes.

The lblMessage label is used to display messages to the user. Notice here that the EnableViewState property of this label is set to False. That way, the value of this label isn't maintained between HTTP requests. So if an error message is displayed in this label, it won't be displayed the next time the page is displayed.

## The container div of the aspx file for the Cart page (Cart.aspx)

```html
<div class="container">
<header class="jumbotron"><%-- image set in site.css --%></header>
<main><form id="form1" runat="server" class="form-horizontal">
<div class="row"><%-- row 1 --%>
<div class="col-sm-12"><h1>Your shopping cart</h1></div>
<div class="col-sm-6"><%-- cart display column --%>
<div class="form-group">
<div class="col-sm-12"><asp:ListBox ID="lstCart" runat="server" CssClass="form-control"></asp:ListBox></div>
</div>
</div>
<div class="col-sm-6"><%-- cart edit buttons column --%>
<div class="form-group">
<div class="col-sm-12"><asp:Button ID="btnRemove" runat="server" Text="Remove Item" OnClick="btnRemove_Click" CssClass="btn" /></div>
<div class="col-sm-12"><asp:Button ID="btnEmpty" runat="server" Text="Empty Cart" OnClick="btnEmpty_Click" CssClass="btn" /></div>
</div>
</div>
</div><%-- end of row 1 --%>
<div class="row"><%-- row 2 --%>
<div class="col-sm-12">
<div class="form-group"><%-- message label --%>
<asp:Label ID="lblMessage" runat="server" EnableViewState="False" CssClass="text-info col-sm-12"></asp:Label>
</div>
<div class="form-group"><%-- buttons --%>
<div class="col-sm-12">
<asp:Button ID="btnContinue" runat="server" PostBackUrl="~/Order.aspx" Text="Continue Shopping" CssClass="btn" />
<asp:Button ID="btnCheckOut" runat="server" Text="Check Out" OnClick="btnCheckOut_Click" CssClass="btn" />
</div>
</div>
</div>
</div><%-- end of row 2 --%>
</form></main>
</div>
```

### Description

- The Cart.aspx page uses a list box to display the shopping cart.
- The lblMessage server control has its EnableViewState property set to False so messages set by the C# code will clear when the page posts back.
- The btnContinue button uses cross-page posting to post back to the Order.aspx page. The other buttons post back to the Cart page, where the event handler specified by the OnClick property of the button is executed.

## The C# code for the Cart page

Figure 4-20 presents the code-behind file for the Cart page. Like the Order page, this code starts with a series of using directives that Visual Studio added when the page was created. Also like the Order page, the remaining code is stored within the Ch04Cart namespace.

The code for the Cart class starts by declaring a class-level variable that will hold the CartItemList object for the shopping cart. Then, each time the page is loaded, the Page_Load method calls the GetCart method of the CartItemList class to retrieve the shopping cart from session state and store it in this variable.

If the page is being loaded for the first time, the Page_Load method also calls the DisplayCart method. This method starts by clearing the list box that will display the shopping cart items. Then, it uses a for loop to add an item to the list box for each item in the shopping cart list. Notice that this statement uses the Count property of the CartItemList object to get the number of CartItem objects in the cart, and the Display method of the CartItem objects to get the strings to display in the list box control.

If the user clicks the Remove Item button, the btnRemove_Click method is executed. This method begins by making sure that the cart contains at least one item and that an item in the shopping cart list box is selected. If so, the RemoveAt method of the CartItemList object is used to delete the selected item from the shopping cart. Then, the DisplayCart method is called to refresh the items in the list box. If not, the user is notified to select an item to remove.

If the user clicks the Empty Cart button, the btnEmpty_Click method is executed. This method calls the Clear method of the CartItemList object to clear the shopping cart. Then, it calls the Clear method of the Items collection of the list box to clear that list.

Please note, though, that instead of using the Clear method to clear the list box, this method could call the DisplayCart method. Similarly, the btnRemove_Click method could use the Remove method of the Items collection of the list box to remove the item at the selected index instead of calling the DisplayCart method. This just shows that there is usually more than one way that methods like these can be coded.

Also note that the Cart page doesn't contain a method for the Click event of the Continue Shopping button. That's because this button uses the PostBackUrl property to post directly to the Order.aspx page. As a result, the Cart page isn't executed if the user clicks the Continue Shopping button.

## The code-behind file for the Cart page (Cart.aspx.cs)

```csharp
// default using directives

namespace Ch04Cart
{
    public partial class Cart : System.Web.UI.Page
    {
        private CartItemList cart;

        protected void Page_Load(object sender, EventArgs e)
        {
            // retrieve cart object from session state on every postback
            cart = CartItemList.GetCart();
            // on initial page load, add cart items to list control
            if (!IsPostBack) this.DisplayCart();
        }

        protected void btnRemove_Click(object sender, EventArgs e)
        {
            // if cart contains items and user has selected an item...
            if (cart.Count > 0) {
                if (lstCart.SelectedIndex > -1) {
                    // remove selected item from cart and re-display cart
                    cart.RemoveAt(lstCart.SelectedIndex);
                    this.DisplayCart();
                }
                else { // if no item is selected, notify user
                    lblMessage.Text = "Please select the item to remove.";
                }
            }
        }

        private void DisplayCart()
        {
            // remove all current items from list control
            lstCart.Items.Clear();

            // loop through cart and add each item's display value to the list
            for (int i = 0; i < cart.Count; i++) {
                lstCart.Items.Add(cart[i].Display());
            }
        }

        protected void btnEmpty_Click(object sender, EventArgs e)
        {
            // if cart has items, clear both cart and list control
            if (cart.Count > 0) {
                cart.Clear();
                lstCart.Items.Clear();
            }
        }

        protected void btnCheckOut_Click(object sender, EventArgs e)
        {
            lblMessage.Text = "Sorry, that function hasn't been "
                + "implemented yet.";
        }
    }
}
```

## The custom CSS for the Shopping Cart application

The Shopping Cart application uses Bootstrap CSS classes for most of its layout and styling. However, it also uses a custom style sheet that overrides some of the Bootstrap styles and adds two new rule sets. You can see this style sheet in figure 4-21.

The first four rule sets in this style sheet override styles in the Bootstrap style sheet. The first rule set changes the container class by adding a solid grey border around it and adding space between the border and the top of the browser. If you look at the browser window in figure 4-1, you can see how these styles affect the appearance of the page.

The second rule set changes the jumbotron class by making the banner image the background. Then, it makes the image size responsive to changes in the viewport size by setting the background-size property to 100%. Finally, it adds space above the jumbotron. Again, you can look back at figure 4-1 to see how these styles affect the appearance of the jumbotron.

The third rule set changes the btn class by setting the margin-bottom property to 1em. This adds space below each button that is assigned to this class. That makes the buttons lay out better when the viewport narrows and the buttons stack on top of each other.

The fourth rule set overrides the Bootstrap style for label elements so they are a normal font weight. This is necessary if you don't want a label to be bold, since that's the Bootstrap default for label elements.

The last two rules sets in this style sheet are for two of the server controls on the form. These rules sets select the controls by id. The first one makes the text for the label that displays the unit price bold. The second one sets the minimum height of the list box that displays the cart items to 8em.
