# The normal postback pattern for a page

+   • The browser sends a POST request for a page.
+   • The server handles the request and returns a 200 HTTP response code (OK) and the HTML for the page, which is stored in the browser's cache.

# The C# code for a method that uses the normal postback pattern

```
protected void btnRemove_Click(object sender, EventArgs e) {
    if (cart.Count > 0) {
        if (lstCart.SelectedIndex > -1) {
            cart.RemoveAt(lstCart.SelectedIndex);
            this.DisplayCart();
        }
        else {
            lblMessage.Text = "Please select the item you want to remove.";
        }
    }
}
```

# The Post-Redirect-Get (PRG) pattern for a page

+   • The browser sends a POST request for a page.
+   • The server handles the request and returns a 302 HTTP response code (Found) that tells the browser to redirect to the URL that's included in the response. Then, since no HTML is returned with the response, the page isn't stored in the browser's cache.
+   • The browser sends a GET request for the URL that was returned.
+   • The server returns a 200 HTTP response code (OK) and the HTML for the page, which is stored in the browser's cache.

# The C# code for a method that uses the PRG pattern

```
protected void btnRemove_Click(object sender, EventArgs e) {
    if (cart.Count > 0) {
        if (lstCart.SelectedIndex > -1) {
            cart.RemoveAt(lstCart.SelectedIndex);
            Response.Redirect("~/Cart.aspx");
        }
        else {
            lblMessage.Text = "Please select the item you want to remove.";
        }
    }
}
```

# Description

+   • The PRG pattern works because a page isn't put into the browser's cache until after it has been updated.
+   • The PRG pattern is easy to implement, and it also fixes the Refresh button problem.
+   • The disadvantages of using the PRG pattern is that it requires two roundtrips instead of one and it doesn't preserve view state.