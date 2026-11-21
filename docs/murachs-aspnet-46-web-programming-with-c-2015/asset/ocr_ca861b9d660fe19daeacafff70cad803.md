# The C# code

Figure 7-14 shows some of the C# code in the code-behind file for the page.
This is like the code you reviewed in the previous chapter, with two exceptions.

First, the GetCustomerData method not only gets the data for the contact
information and the billing address, but also the data for the shipping address.
As you can see, though, the information it gets for the shipping data depends
on whether the Same as Billing Address checkbox is checked. If it is, the
GetCustomerData method uses the billing address information it just added
to the customer object to fill the shipping address properties. Otherwise, the
GetCustomerData method retrieves the shipping information from the shipping
data controls on the page.

Second, the last event handler in this figure is executed when the
CheckedChanged event of the check box occurs. This event occurs when the user
checks or unchecks the box. To cause a postback when the check box is changed,
its AutoPostBack property has been set to True. Also, the CausesValidation
property of a check box is set to False by default, so checking the box won’t
cause validation.

Within this event handler, you can see a series of statements that set the
value of the Enabled property for the shipping-address fields and the required
field validators for those fields. To do that, the Not operator (!) is used to toggle
the values so they become true if they’re false and false if they’re true.

You could take this code one step further and set the values in the shipping
fields to empty strings when the box is checked. That would remove any data
that might be in those fields.

You could also use JavaScript and jQuery to handle the CheckedChanged
event on the client instead of on the server. Then, a round trip wouldn’t be
required each time the user changes the check box, and you wouldn’t need the
CheckedChanged event handler in the code-behind file. Since this is a better way
to handle the check box changes, this is one more reason for learning how to use
JavaScript and jQuery.