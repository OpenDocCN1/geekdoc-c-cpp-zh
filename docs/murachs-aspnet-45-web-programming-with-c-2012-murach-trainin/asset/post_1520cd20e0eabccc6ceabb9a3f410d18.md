
## The aspx file for the Order page (Order.aspx)

```aspx
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Order.aspx.cs" Inherits="Order" %>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
<title>Chapter 4: Shopping Cart</title>
<link href="Styles/Main.css" rel="stylesheet" />
<link href="Styles/Order.css" rel="stylesheet" />
</head>
<body>
<header>
<img src="Images/banner.jpg" alt="Halloween Store" />
</header>
<section>
<form id="form1" runat="server">
<asp:DropDownList id="ddlProducts" runat="server">
</asp:DropDownList>
<asp:DataList ID="dlProducts" runat="server" DataSourceID="SqlDataSource1" DataTextField="Name" DataValueField="ProductID">
</asp:DataList>
<asp:SqlDataSource ID="SqlDataSource1" runat="server" ConnectionString="<%$ ConnectionStrings:HalloweenConnectionString %>" SelectCommand="SELECT [ProductID], [Name], [ShortDescription], [LongDescription], [ImageFile], [UnitPrice] FROM [Products] ORDER BY [Name]">
</asp:SqlDataSource>
<div id="productData">
<asp:Label ID="lblName" runat="server"></asp:Label>
<asp:Label ID="lblShortDescription" runat="server"></asp:Label>
<asp:Label ID="lblLongDescription" runat="server"></asp:Label>
<asp:Label ID="lblUnitPrice" runat="server"></asp:Label>
<label id="lblQuantity">Quantity&nbsp;</label>
<asp:TextBox ID="txtQuantity" runat="server"></asp:TextBox>
<asp:RequiredFieldValidator ID="RequiredFieldValidator1" CssClass="validator" runat="server" Display="Dynamic" ControlToValidate="txtQuantity" ErrorMessage="Quantity is a required field."></asp:RequiredFieldValidator>
<asp:RangeValidator ID="RangeValidator1" CssClass="validator" runat="server" Display="Dynamic" ControlToValidate="txtQuantity" ErrorMessage="Quantity must range from 1 to 500." MinimumValue="1" MaximumValue="500" Type="Integer"></asp:RangeValidator>
<asp:Button ID="btnAdd" runat="server" Text="Add to Cart" OnClick="btnAdd_Click" />
<asp:Button ID="btnCart" runat="server" Text="Go to Cart" PostBackUrl="~/Cart.aspx" CausesValidation="False" />
</div>
</form>
<asp:Image ID="imgProduct" runat="server" />
</section>
</body>
</html>
```

Figure 4-18 The aspx code for the Order page

## The C# code for the Order page

Figure 4-19 presents the code for the Order page’s code-behind file, Order.aspx.cs. This code starts by declaring a class-level variable that will hold a Product object that represents the item that the user has selected from the drop-down list. This variable is assigned a Product object by the second statement in the Page_Load method, which gets the Product object by calling the GetSelectedProduct method.

The Page_Load method starts by calling the DataBind method of the drop-down list if the page is being loaded for the first time (IsPostBack isn’t True). This method binds the drop-down list to the SQL data source, which causes the data source to retrieve the data specified in its SelectCommand property.

Then, the Page_Load method calls the GetSelectedProduct method, which is coded in this file. This method gets the data for the selected product from the SQL data source and returns a Product object. That object is stored in the selectedProduct variable, which is available to all of the methods in this class.

Finally, the Page_Load method formats the labels and the image control to display the data for the selected product. At that point, the Order page is sent back to the user’s browser.

For many applications, you don’t need to call the DataBind method in the Page_Load method when you use data binding. Instead, you let ASP.NET automatically bind any data-bound controls. Unfortunately, this automatic data binding doesn’t occur until after the Page_Load method has been executed. In this case, because the GetSelectedProduct method won’t work unless the drop-down list has already been bound, the application calls the DataBind method to force the data binding to occur earlier than it normally would.

If the user clicks the Add to Cart button, the btnAdd_Click method is executed. After checking that the page is valid, this method calls the GetCart method of the CartItemList class to get the cart that’s stored in session state. Remember that if a cart doesn’t already exist in session state, this method creates a new CartItemList object and stores it in session state. Also remember that GetCart is a static method, so you call it from the class rather than an object created from the class.

Next, this method determines whether the cart already contains an item for the selected product. To do that, it uses the indexer of the CartItemList object to get the CartItem object with the product ID of the product. If an item isn’t found with this product ID, the AddItem method of the CartItemList object is called to add an item with the selected product and quantity to the list. In contrast, if an item is found with the product ID, the AddQuantity method of the CartItem object is called to add the quantity to the item. Finally, this method uses Response.Redirect to go to the Cart.aspx page.

## The code-behind file for the Order page (Order.aspx.cs)

```csharp
using System;
using System.Web.UI;
using System.Data;
public partial class Order : System.Web.UI.Page
{
    private Product selectedProduct;
    protected void Page_Load(object sender, EventArgs e) {
        //bind drop-down list on first load
        //get and show product on every load
        if (!IsPostBack) ddlProducts.DataBind();
        selectedProduct = this.GetSelectedProduct();
        lblName.Text = selectedProduct.Name;
        lblShortDescription.Text = selectedProduct.ShortDescription;
        lblLongDescription.Text = selectedProduct.LongDescription;
        lblUnitPrice.Text = selectedProduct.UnitPrice.ToString("c") + " each";
        imgProduct.ImageUrl = "Images/Products/" + selectedProduct.ImageFile;
    }
    private Product GetSelectedProduct() {
        //get row from GridDataSource based on value in dropdown list
        DataView productsTable = (DataView)
        SqlDataSource1.Select(DataSourceSelectArguments.Empty);
        productsTable.RowFilter = string.Format("ProductID = '{0}'",
        ddlProducts.SelectedValue);
        DataRowView row = (DataRowView)productsTable[0];
        //create a new product object and load data from row
        Product p = new Product();
        p.ProductID = row["ProductID"].ToString();
        p.Name = row["Name"].ToString();
        p.ShortDescription = row["ShortDescription"].ToString();
        p.LongDescription = row["LongDescription"].ToString();
        p.UnitPrice = (decimal)row["UnitPrice"];
        p.ImageFile = row["ImageFile"].ToString();
        return p;
    }
    protected void btnAdd_Click(object sender, EventArgs e) {
        if (Page.IsValid) {
            //get cart from session state and selected item from cart
            CartItemList cart = CartItemList.GetCart();
            CartItem cartItem = cart[selectedProduct.ProductID];
            //if item isn't in cart, add it; otherwise, increase its quantity
            if (cartItem == null) {
                cart.AddItem(selectedProduct,
                Convert.ToInt32(txtQuantity.Text));
            } else {
                cartItem.AddQuantity(Convert.ToInt32(txtQuantity.Text));
            }
            Response.Redirect("Cart.aspx");
        }
    }
}
```

## The aspx code for the Cart page

Figure 4-20 shows the aspx code for the second page of the Shopping Cart application, Cart.aspx, which is rendered in figure 4-1. Here, the shopping cart is displayed in a ListBox control, and the CSS in the external style sheet for this page causes the Remove and Empty buttons to flow to the right of the list box.

These two buttons, as well as the CheckOut button, use an OnClick attribute to name the event handler that’s executed when the button is clicked. In contrast, the Continue button uses the PostBackUrl attribute to return to the Order.aspx page. All four buttons are styled by a CSS rule set for the button class.

The lblMessage label is used to display messages to the user. Notice here that the EnableViewState property of this label is set to False. That way, the value of this label isn’t maintained between HTTP requests. So if an error message is displayed in this label, it won’t be displayed the next time the page is displayed.
