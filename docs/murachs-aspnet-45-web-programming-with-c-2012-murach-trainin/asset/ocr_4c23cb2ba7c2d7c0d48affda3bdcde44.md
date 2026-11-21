# # How to use validation groups

The validation group feature of ASP.NET lets you group validation controls and specify which group should be validated when a page is posted. Figure 7-11 shows how to use these groups.

To illustrate, the web page in this figure provides for a billing address and a shipping address, with a check box to indicate whether the shipping address is the same as the billing address. Then, if the check box is checked, the shipping address isn't required. As a result, the validators for the shipping fields shouldn't be executed. To implement this type of validation, you can use two validation groups: one for the billing fields, the other for the shipping fields.

The first example in this figure shows just one of the shipping address text boxes and a validator that's assigned to a validation group named ShipTo. For the purpose of this example, though, you can assume that the other shipping fields also have validators assigned to the ShipTo group.

The second example shows a button that submits the page. Here, the button specifies ShipTo as its validation group. Because of that, only the shipping fields will be validated when the user posts the form. For this to work, the CausesValidation property of the button must be set to True, but that's the default for a button.

The third example shows how you can invoke the ShipTo validators in your C# code if the check box is left unchecked. Here, the Validate method of the Page class is executed with the name of the validation group as its argument. That causes the Validate method of each validator in the ShipTo group to be executed. As a result, the shipping fields will be validated on the server, but only if the check box isn't checked.

Note that any validation controls that don't have a ValidationGroup attribute are considered part of the default group. The validators in this group are executed only when the page is posted by a button or other control that causes validation but doesn't specify a validation group, or when the Page.Validate method is called without specifying a validation group.

This means that you need two buttons or controls to start the validation for the two groups: one for the default group and one for validation group. Or, you need to use one control to validate the default group on the client, and then you need to validate the validation group only on the server. Since neither alternative is efficient, the use of validation groups has limited application. In fact, you'll see another way to get around this problem in the CheckOut page that's presented next.