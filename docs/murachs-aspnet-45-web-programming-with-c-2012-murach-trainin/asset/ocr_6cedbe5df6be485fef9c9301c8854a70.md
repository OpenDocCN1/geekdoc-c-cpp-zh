# The aspx code for the Cart content page

```
<%@ Page Title="Your Shopping Cart" Language="C#"
    MasterPageFile="~/Site.master" AutoEventWireup="true"
    CodeFile="Cart.aspx.cs" Inherits="Cart" %>
<%@ MasterType VirtualPath="~/Site.master" %>

<asp:Content ID="headContent" ContentPlaceHolderID="headPlaceHolder"
    runat="Server">
    <link href="Styles/Cart.css" rel="stylesheet" />
</asp:Content>

<asp:Content ID="formContent" ContentPlaceHolderID="formPlaceHolder"
    runat="Server">
    <asp:ListBox ID="lstCart" runat="server"/><asp:ListBox>
    <div id="cartButtons">
        <asp:Button ID="btnRemove" runat="server" CssClass="button"
            Text="Remove Item" OnClick="btnRemove_Click" /><br />
        <asp:Button ID="btnEmpty" runat="server" CssClass="button"
            Text="Empty Cart" OnClick="btnEmpty_Click" />
    </div>
    <div id="shopButtons">
        <asp:Button ID="btnContinue" runat="server" CssClass="button"
            PostBackUrl="~/Order.aspx" Text="Continue Shopping" />
        <asp:Button ID="btnCheckOut" runat="server" CssClass="button"
            Text="Check Out" OnClick="btnCheckOut_Click" />
    </div>
    <div>
        <p id="message">
            <asp:Label ID="lblMessage" runat="server"
                EnableViewState="False"/><asp:Label>
        </p>
    </div>
</asp:Content>

<asp:Content ID="footerContent"
    runat="server" contentplaceholderid="footerPlaceHolder">
</asp:Content>
```

# The load event for the Cart content page

```
protected void Page_Load(object sender, EventArgs e) {
    cart = CartItemList.GetCart();
    if (!IsPostBack) {
        this.DisplayCart();
    }
    this.Master.PageHiText = "Your Shopping Cart";
}
```

# Description

+   - The Cart page adds a value to the Title attribute of the Page directive. As a result, that value, rather than the master page’s title value, will be shown in the browser.
+   - The Cart page has overridden the master page’s default footer content, but it hasn’t replaced it with anything. As a result, the footer won’t be displayed.
+   - The Cart page’s C# code sets a value for the master page’s PageHiText public property, so an h1 element will be displayed at the top of the form.