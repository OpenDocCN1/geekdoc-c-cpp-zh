+   7. In the Customer Reference box, type C1234.
+   8. In the Privilege Level combo box, click Premium.
+   9. Using the Tickets slider control, click the slider and drag it to the right side of the control. This specifies 10 tickets.
+   10. On the File menu, click Purchase.
+   
+   The application displays a message box with the text "Purchasing 10 tickets for Premium customer: C1234 for event: Little Mudford Festival." Notice that the application doesn't check whether the number of tickets exceeds the number allowed by the customer's privilege level.
+   11. Click OK, and then close the form and return to Visual Studio 2010.

Currently, this form is not very useful. It does not validate the data entered by the user, and the slider control makes it difficult to determine exactly how many tickets the user has selected until the user clicks the Purchase button. (You have to count the ticks underneath the control.) This second problem is the easiest to fix, so you will start with that. In the next exercise, you will add a TextBox control to the form and use data binding to display the current value of the slider in this control.

# Use data binding to display the number of tickets requested

+   1. In Solution Explorer, double-click the TicketForm.xaml file.
+   2. From the Toolbox, add a TextBox control to the form and place it to the right of the slider control. In the Properties window, set the properties of this control to the values shown in the following table.

| Property | Value |
|---|---|
| Name | tickets |
| Height | 23 |
| Width | 25 |
| Margin | 380, 170, 0, 0 |
| IsReadOnly | True (selected) |
| TextAlignment | Right |
| HorizontalAlignment | Left |
| VerticalAlignment | Top |