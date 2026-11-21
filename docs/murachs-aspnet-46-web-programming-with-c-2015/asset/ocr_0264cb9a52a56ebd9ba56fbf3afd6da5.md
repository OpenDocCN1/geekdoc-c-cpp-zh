# The aspx file for the Order page (continued)

```
<div class="row"><%-- row 2 --%>
    <div class="col-sm-12">
        <div class="form-group">
            <label class="col-sm-1">Quantity:</label>
            <div class="col-sm-3">
                <asp:TextBox ID="txtQuantity" runat="server"
                    CssClass="form-control"></asp:TextBox></div>
            <div class="col-sm-8">
                <asp:RequiredFieldValidator ID="RequiredFieldValidator1"
                    runat="server" ControlToValidate="txtQuantity"
                    CssClass="text-danger" Display="Dynamic"
                    ErrorMessage="Quantity is a required field.">
                </asp:RequiredFieldValidator>
                <asp:RangeValidator ID="RangeValidator1" runat="server"
                    ControlToValidate="txtQuantity"
                    CssClass="text-danger" Display="Dynamic"
                    ErrorMessage="Quantity must range from 1 to 500."
                    MaximumValue="500" MinimumValue="1" Type="Integer">
                </asp:RangeValidator></div>
        </div>
        <div class="form-group">
            <div class="col-sm-12">
                <asp:Button ID="btnAdd" runat="server" Text="Add to Cart"
                    OnClick="btnAdd_Click" CssClass="btn" />
                <asp:Button ID="btnCart" runat="server" Text="Go to Cart"
                    PostBackUrl="~/Cart.aspx" CausesValidation="False"
                    CssClass="btn" /></div>
        </div>
    </div>
</div><%-- end of row 2 --%>
</form></main>
</div>
</body>
</html>
```

# Description

+   - The Order page and the Cart page that you'll see in figure 4-19 use Bootstrap for most of their formatting as described in chapter 3.
+   - The drop-down list is bound to a SqlDataSource control that retrieves product data from the Halloween database. The AutoPostBack property for this list is set to True so the page will post back to the server when a different product is selected and the product for that data can be retrieved and displayed.
+   - The Go to Cart button uses the PostBackUrl property so the Cart page is displayed when the button is clicked.