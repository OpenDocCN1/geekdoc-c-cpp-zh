# The start of the aspx code for the CheckOut page

```
<asp:ValidationSummary ID="ValidationSummary1" runat="server"
    CssClass="text-danger summary"
    HeaderText="Please correct these entries: " />
<h3>Contact Information</h3>
<div class="form-group">
    <label class="control-label col-sm-3">Email Address:</label>
    <div class="col-sm-5">
        <asp:TextBox ID="txtEmail1" runat="server" CssClass="form-control"
            TextMode="Email"></asp:TextBox></div>
    <div class="col-sm-4">
        <asp:RequiredFieldValidator ID="rfvEmail1" runat="server"
            ErrorMessage="Email address" CssClass="text-danger"
            Display="Dynamic" ControlToValidate="txtEmail1">Required
        </asp:RequiredFieldValidator>
        <asp:RegularExpressionValidator ID="revEmail1" runat="server"
            ErrorMessage="Email address" CssClass="text-danger"
            Display="Dynamic"
            ValidationExpression="\w+([-+.']\w+)*@\w+([-.]\w+)*\.\w+([-.]\w+)*"
            ControlToValidate="txtEmail1">Must be a valid email address
        </asp:RegularExpressionValidator></div></div>
<div class="form-group">
    <label class="control-label col-sm-3">Email Re-entry:</label>
    <div class="col-sm-5">
        <asp:TextBox ID="txtEmail2" runat="server" CssClass="form-control"
            TextMode="Email"></asp:TextBox></div>
    <div class="col-sm-4">
        <asp:RequiredFieldValidator ID="rfvEmail2" runat="server"
            ErrorMessage="Email re-entry" CssClass="text-danger"
            Display="Dynamic" ControlToValidate="txtEmail2">Required
        </asp:RequiredFieldValidator>
        <asp:CompareValidator ID="cvEmail2" runat="server"
            ErrorMessage="Email re-entry" CssClass="text-danger"
            Display="Dynamic" ControlToValidate="txtEmail2"
            ControlToCompare="txtEmail1">Must match first email address
        </asp:CompareValidator></div></div>
```

# The start of the aspx code for the shipping-address portion of the page

```
<div class="form-group">
    <div class="col-sm-offset-3 col-sm-9">
        <asp:CheckBox ID="chkSameAsBilling" runat="server"
            AutoPostBack="True"
            OnCheckedChanged="chkSameAsBilling_CheckedChanged" />
        <label>Same as billing address</label></div></div>
<div class="form-group">
    <label class="control-label col-sm-3">Address:</label>
    <div class="col-sm-5">
        <asp:TextBox ID="txtShipAddress" runat="server"
            CssClass="form-control"></asp:TextBox></div>
    <div class="col-sm-4">
        <asp:RequiredFieldValidator ID="rfvShipAddress" runat="server"
            ErrorMessage="Shipping address" Text="Required"
            CssClass="text-danger" Display="Dynamic"
            ControlToValidate="txtShipAddress">
        </asp:RequiredFieldValidator></div></div>
```