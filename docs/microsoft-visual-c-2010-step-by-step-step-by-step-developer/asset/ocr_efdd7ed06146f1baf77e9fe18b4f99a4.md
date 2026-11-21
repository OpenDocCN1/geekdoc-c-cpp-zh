Verify that the red highlighting disappears. The validation occurs only when you change the value in a control, not when you change the value of a different control.

+   6. In the Privilege Level combo box, click Standard.

The combo box is highlighted. If you hover the mouse cursor over the combo box, it should display the message “Privilege level too low for this number of tickets.”

+   7. Set the Tickets slider to 5.

The slider control is now also highlighted.

+   8. On the File menu, click Purchase.

A message box appears, displaying the privilege level (Standard) and the number of tickets (5) for the order. Additionally, the event and customer reference are both blank. Although the form contains erroneous and missing data, you can still make the purchase!

+   9. Click OK, and then type C1234 in the customerReference text box, but do not click away from this text box.

+   10. On the File menu, click Purchase again.

The message box does not include the customer reference. This happens because the customerReference text box on the form has not lost the focus. Remember from earlier that data binding validation for a text box occurs only when the user clicks another control on the form. The same applies to the data itself; by default, it is copied to the orderDetails object only when the text box loses the focus. In fact, it is the act of copying the data from the form to the orderDetails object that triggers the validation.

+   11. Click OK, and then click the Event combo box and select Little Mudford Festival.

+   12. On the File menu, click Purchase.

This time, the message box displays all the details from the form.

+   13. Click OK, close the application, and return to Visual Studio 2010.

You can see from this exercise that although the validation successfully cross-checks the Privilege Level and Tickets controls, there is still more work to be done before the application is usable.

# Changing the Point at Which Validation Occurs

The issues with the application are that the validation is performed at the wrong time, is inconsistently applied, and does not actually prevent the user from providing inconsistent data. You just need an alternative approach to handling the validation. The solution is to check the user’s input only when the user attempts to make the purchase. This way, you can ensure the user has finished entering all the data and that it is consistent. If there are any problems,