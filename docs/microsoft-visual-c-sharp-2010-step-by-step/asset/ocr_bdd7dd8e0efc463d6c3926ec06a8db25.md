```
</ExceptionValidationRule />
<Binding.ValidationRules>
</Binding>
</Slider.Value>
</Slider>
```

5. On the View menu, click **Code** to switch to the **Code and Text Editor** window displaying the TicketForm.xaml.cs file.

6. Change the code in the `purchaseTickets_Click` method, as shown here in bold type:

```
private void purchaseTickets_Click(object sender, RoutedEventArgs e)
{
    Binding ticketOrderBinding =
        BindingOperations.GetBinding(PrivilegeLevel, ComboBox.TextProperty);
    TicketOrder ticketOrder = ticketOrderBinding.Source as TicketOrder;
    MessageBox.Show(ticketOrder.ToString(), "Purchased");
}
```

This code displays the details of the order in the message box. (It still does not actually save the ticket order anywhere.) The static `GetBinding` method of the `BindingOperations` class returns a reference to the object to which the specified property is bound. In this case, the `GetBinding` method retrieves the object bound to the `Text` property of the title combo box. This should be the same object referred to by the `orderData` resource. In fact, the code could have queried any of the bound properties of the `eventList`, `customerReference`, `privilegeLevel`, or `numberOfTickets` controls to retrieve the same reference. The reference is returned as a `Binding` object. The code then casts this `Binding` object into a `TicketOrder` object before displaying its details.

You can now run the application again and see how the validation performs.

# Run the application, and test the validation

+   1. On the **Debug** menu, click **Start Without Debugging** to build and run the application.

+   2. In the **Privilege Level** combo box, click **Premium**.

+   3. Set the **Tickets** slider to 5.
+   
+   The `CheckPrivilegeAndNumberOfTickets` method in the `TicketOrder` class generates an exception because the privilege level and the number of tickets do not match. The **Tickets** slider is highlighted with a red border. Rest the mouse pointer on the **Tickets** slider, and verify that the ScreenTip text “Too many tickets for this privilege level” appears.

+   4. In the **Privilege Level** combo box, click **Executive**.
+   
+   Although the privilege level is now sufficient to enable the customer to order 5 tickets, the slider remains highlighted.

+   5. Set the **Tickets** slider to 6.