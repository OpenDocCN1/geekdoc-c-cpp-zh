
## A CheckOut page that uses validation controls

Now, to show you how the validation controls work in a complete application, this chapter ends by presenting a CheckOut page that uses most of the validation controls.

### The user interface

Figure 7-12 presents the user interface for the CheckOut page. At the top of this page, you can see a validation summary control that lists the fields that need to be corrected. Then, to the right of those fields, you can see the error messages that describe what’s wrong.

In the shipping-address portion of the page, you can see the check box that determines whether the shipping address is the same as the billing address. If the user checks this box, the page is posted to the server, the four shipping-address fields and their validators are disabled, and the page is returned to the browser. If the user unchecks this box, this process is reversed. Either way, when the user clicks the Check Out button, the appropriate validators are executed. In this figure, the shipping fields and their validators aren’t enabled so only the other validators are executed when the user clicks the Check Out button.

## The Check Out page with validation

![](img/5851b0288f4f8850a77a096ee3768af3_276_0.png)

### Description

- This web form has a validation control at the top of the form that doesn't show unless the validators detect errors.
- This form uses required field validators, one compare validator, and regular expression validators.
- When the user clicks on the check box that indicates whether the shipping address is the same as the billing address, the page is posted to the server and the text boxes and validators for the shipping fields are either enabled or disabled.

### The aspx code

Figure 7-13 presents some of the aspx code for the Check Out page. Here, the validation summary control is at the top of the form so its content is displayed prominently on the page. This is followed by the labels, controls, and validators for the user entries.

As you can see, the validators for all of the fields have one message in the ErrorMessage attribute and another in the text content for the field. As a result, the first message is displayed in the validation summary control, and the second message is displayed in the validator.

If you look down the page to the first required field validator for the shipping-address portion of the page, you can see another way to provide the message that’s displayed in the validator. Here, the Text attribute for the validator is used to store the message.

The first block of code in this figure also illustrates the use of a regular expression validator and a compare validator. In the regular expression validator for the first email address entry, the regular expression is one that is provided by the Regular Express Editor. So even though it’s long and complicated, you can trust it to do its job.

In the compare validator, the email address entry in the related text box is compared with the address in the preceding text box. Because the Operator attribute isn’t specified, an equal comparison is assumed. As a result, the error messages are displayed if the entries in the first two text boxes aren’t equal.

In the aspx code for the shipping-address portion of the page, you can see the code for the check box that determines whether the shipping address is different from the billing address. This control is coded within a div element so CSS can be used to format the input and label elements that are generated for the check box as shown in the previous figure. Without the div element and the CSS, the label would be floated ahead of the check box, and the result would be a mess.

To make this form work right, the AutoPostBack attribute of the check box is set to true. Also, by default, its CausesValidation property is set to False. As a result, the page is posted back to the server when this button is checked or unchecked.

### The start of the aspx code for the CheckOut page

```
<h1>Checkout Page 1</h1>
<form id="form1" runat="server" defaultfocus="txtEmail"
defaultbutton="btnCheckOut">
<asp:ValidationSummary ID="ValidationSummary1" runat="server"
HeaderText="Please correct these entries" BorderColor="Black"
BorderStyle="Solid" BorderWidth="1px" />
<h2>Contact information</h2>
<label>Email address: </label>
<asp:TextBox ID="txtEmail1" runat="server" CssClass="entry">
<asp:RequiredFieldValidator ID="rfvEmail1" runat="server"
CssClass="validator" ErrorMessage="First email address"
Display="Dynamic" ControlToValidate="txtEmail1" >Required
</asp:RequiredFieldValidator>
<asp:RegularExpressionValidator ID="revtxtEmail1" runat="server"
ErrorMessage="First email address" CssClass="validator"
Display="Dynamic" ValidationExpression=
"\w+([-+.']\w+)*@\w+([-.]\w+)*\.\w+([-.]\w+)*"
ControlToValidate="txtEmail1" >Must be a valid email address
</asp:RegularExpressionValidator>
<label>Re-enter: </label>
<asp:TextBox ID="txtEmail2" runat="server" CssClass="entry">
<asp:RequiredFieldValidator ID="rfvEmail2" runat="server"
ErrorMessage="Second email address" CssClass="validator"
Display="Dynamic" ControlToValidate="txtEmail2">Required
</asp:RequiredFieldValidator>
<asp:CompareValidator ID="cvEmail1" runat="server"
ErrorMessage="Second email address"
ControlToCompare="txtEmail1" ControlToValidate="txtEmail2"
CssClass="validator" Display="Dynamic">Must match first entry
</asp:CompareValidator><br />
```

### The start of the aspx code for the shipping-address portion of the page

```
<h2>Shipping address</h2>
<div id="sameAsBilling">
<asp:CheckBox ID="chkSameAsBilling" runat="server"
Text="Same as billing address" AutoPostBack="True"
OnCheckedChanged="chkSameAsBilling_CheckedChanged"/><br /><br />
</div>
<label>Address: </label>
<asp:TextBox ID="txtShipAddress" runat="server" CssClass="entry">
<asp:RequiredFieldValidator ID="rfvShipAddress" runat="server"
ErrorMessage="Shipping address" CssClass="validator"
Display="Dynamic" ControlToValidate="txtShipAddress"
Text="Required"/></asp:RequiredFieldValidator><br />
<label>City: </label>
<asp:TextBox ID="txtShipCity" runat="server" CssClass="entry">
<asp:RequiredFieldValidator ID="rfvShipCity" runat="server"
ErrorMessage="Shipping city" CssClass="validator"
Display="Dynamic" ControlToValidate="txtShipCity"
Text="Required"/></asp:RequiredFieldValidator><br />
```

### The C# code

Figure 7-14 shows some of the C# code in the code-behind file for the page. This is like the code you reviewed in the previous chapter with two exceptions.

First, the GetCustomerData method not only gets the data for the contact information and the billing address, but also the data for the shipping address. This is done by the shaded lines in the GetCustomerData method that add the shipping fields to the customer object.

Second, the last event handler in this figure is executed when the CheckedChanged event of the check box occurs. This event occurs when the user checks or unchecks the box. To cause a postback when the check box is changed, its AutoPostBack property has been set to True. Also, the CausesValidation property of a check box is set to False by default, so also checking the box won't cause validation.

Within this event handler, you can see an if statement that tests whether the check box is not checked. If it isn't, the code that follows sets the Enabled properties of both the text boxes and the validators for the shipping-address fields to true. If the box is checked, though, this code sets the Enabled properties for the text boxes and validators to false. This means that the user can only enter data in these fields when the box isn't checked.

You could empty this code one step further and set the values in the shipping fields to empty strings when the box is checked. That would remove any data that might be in those fields. You could also modify the code in the GetCustomerData method so it uses an if statement to put the billing entries into the shipping properties of the customer object if the check box is checked. That way, the same data would be in the billing fields and the shipping fields. As it is, the shipping fields will be null when the check box is checked.

You could also use JavaScript and jQuery to handle the check box event on the client instead of the server, including enabling or disabling fields. Then, a round trip wouldn't be required each time the user changes the check box, and you wouldn't need the CheckedChanged event handler in the code-behind file. Since this is a better way to handle the check box changes, this is one more reason for learning how to use JavaScript and jQuery.
