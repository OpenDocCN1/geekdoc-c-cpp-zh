
- 7. In the Customer Reference box, type C1234.

- 8. In the Privilege Level combo box, click Premium.

- 9. Using the Tickets slider control, click the slider and drag it to the right side of the control. This specifies 10 tickets.

- 10. On the File menu, click Purchase.

The application displays a message box with the text “Purchasing 10 tickets for Premium customer: C1234 for event: Little Mudford Festival.” Notice that the application doesn’t check whether the number of tickets exceeds the number allowed by the customer’s privilege level.

- 11. Click OK, and then close the form and return to Visual Studio 2010.

Currently, this form is not very useful. It does not validate the data entered by the user, and the slider control makes it difficult to determine exactly how many tickets the user has selected until the user clicks the Purchase button. (You have to count the ticks underneath the control.) This second problem is the easiest to fix, so you will start with that. In the next exercise, you will add a TextBox control to the form and use data binding to display the current value of the slider in this control.

## Use data binding to display the number of tickets requested

- 1. In Solution Explorer, double-click the TicketForm.xaml file.

- 2. From the Toolbox, add a TextBox control to the form and place it to the right of the slider control. In the Properties window, set the properties of this control to the values shown in the following table.

| Property | Value |
| :--- | :--- |
| Name | tickets |
| Height | 23 |
| Width | 25 |
| Margin | 380, 170, 0, 0 |
| IsReadOnly | True (selected) |
| TextAlignment | Right |
| HorizontalAlignment | Left |
| VerticalAlignment | Top |

- 3. In the XAML pane, edit the definition of the tickets TextBox control. Add the TextBox.Text child element as shown next in bold type, making sure you replace the closing delimiter tag ( /> ) for the TextBox control with an ordinary delimiter ( > ) and that you add a closing </TextBox> tag:

```
<TextBox Height="23" HorizontalAlignment="Left" Margin="380,170,0,0"
       Name="tickets" VerticalAlignment="Top" Width="25" TextAlignment="Right"
       IsReadOnly="True" IsTabStop="True">
  <TextBox.Text>
  </TextBox.Text>
</TextBox>
```

- 4. In the TextBox.Text child element, add the Binding element shown here in bold:

```
<TextBox ... >
  <TextBox.Text>
    <Binding ElementName="numberOfTickets" Path="Value" />
  </TextBox.Text>
</TextBox>
```

This Binding element associates the Text property of the TextBox control with the Value property of the Slider control. (The Slider control is named numberOfTickets.) When the user changes this value, the TextBox will be updated automatically. Notice that the TextBox control displays the value 0 in the Design View window—this is the default value of the Slider control.

- 5. On the Debug menu, click Start Without Debugging.

- 6. When the form appears, drag the slider on the Slider control and verify that the number of tickets appears in the TextBox control to the right.

- 7. Close the form and return to Visual Studio.

You can now turn your attention to validating the data that the user enters. There are many approaches you can take, but in cases such as this, the recommended approach involves creating a class that can model the entity that you are entering the data for. You can add the validation logic to this class, and then bind the properties in the class to the various fields on the form. If you enter invalid data on the form, the validation rules in the class can throw an exception that you can capture and display on the form.

You will start by creating a class to model a customer's order, and then learning how to use this class to ensure the user always specifies an event and enters a reference number for the customer.

## Create the TicketOrder class with validation logic for specifying an event and enforcing the entry of a customer reference number

- 1. In Solution Explorer, right-click the OrderTickets project, point to Add, and then click Class.

- 2. In the Add New Item – OrderTickets dialog box, in the Name text box, type TicketOrder.cs and then click Add.

- 3. In the Code and Text Editor window displaying the TicketOrder.cs file, add the private eventName and customerReference fields shown here in bold type to the TicketOrder class:

```
class TicketOrder
{
    private string eventName;
    private string customerReference;
}
```

- 4. Add the following public EventName property to the TicketOrder class as shown in bold type, based on the eventName field you added in the previous step:

```
class TicketOrder
{
    ...
    public string EventName
    {
        get { return this.eventName; }
        set
        {
            if (String.IsNullOrEmpty(value))
            {
                throw new ApplicationException
                ("Specify an event");
            }
            else
            {
                this.eventName = value;
            }
        }
    }
}
```

The property set accessor examines the value supplied for the event name, and if it is empty, it raises an exception with a suitable message.

- 5. Add the following public CustomerReference property to the TicketOrder class as shown in bold type:

```
class TicketOrder
{
    ...
    public string CustomerReference
    {
        get { return this.customerReference; }
        set
        {
            if (String.IsNullOrEmpty(value))
            {
                throw new ApplicationException
                ("Specify the customer reference number");
            }
            else
            {
                this.customerReference = value;
            }
        }
    }
}
```

This property is similar to the EventName property. The property set accessor examines
the value supplied for the customer reference number, and if it is empty, it raises an
exception.

Now that you have created the TicketOrder class, the next step is to bind the
customerReference text box on the form to the CustomerReference property of the class.

## Bind the text box control on the form to the property in the TicketOrder class

- 1. In Solution Explorer, double-click the TicketForm.xaml file to display the form in the Design View window.

- 2. In the XAML pane, add the XML namespace declaration shown here in bold type to the Window definition:

```
<Window x:Class="OrderTickets.TicketForm"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:ticketOrders="clr-namespace:OrderTickets"
Title="Ticket Orders" Height="250" Width="480" ResizeMode="NoResize">
...
```

This declaration is similar to a using statement in Microsoft C# code. It enables you to
reference the types in the OrderTickets namespace in the XAML code for the window.

- 3. Add the following Window.Resources element shown in bold type to the window:

```
<Window x:Class="OrderTickets.TicketForm"
... .ResizeMode="NoResize">
<Window.Resources>
<ticketOrders:TicketOrder x:Key="orderData" />
</Window.Resources>
<Grid>
...
```

This resource creates a new instance of the TicketOrder class. You can reference this instance by using the key value, orderData, elsewhere in the XAML definition of the window.

- 4. Find the definition of the customerReference text box in the XAML pane, and modify it as shown here in bold type, making sure you replace the closing delimiter tag (/>) for the TextBox control with an ordinary delimiter (>) and that you add a closing </TextBox> tag:

```
<TextBox Height="23" HorizontalAlignment="Left" Margin="156,78,0,0"
 Name="customerReference" VerticalAlignment="Top" Width="205">
 <TextBox.Text>
 <Binding Source="{StaticResource orderData}"
 Path="CustomerReference" />
 </TextBox.Text>
 </TextBox>
```

This code binds the data displayed in the Text property of this text box to the value in the CustomerReference property of the orderData object. If the user updates the value in the customerReference text box on the form, the new data is automatically copied to the orderData object. Remember that the CustomerReference property in the TicketOrder class checks that the user has actually specified a value.

- 5. Modify the definition of the binding you added in the preceding step, and add a Binding.ValidationRules child element, as shown here in bold type:

```
<TextBox Height="23" HorizontalAlignment="Left" Margin="156,78,0,0"
 Name="customerReference" VerticalAlignment="Top" Width="205">
 <TextBox.Text>
 <Binding Source="{StaticResource orderData}"
 Path="CustomerReference">
 <Binding.ValidationRules>
 <ExceptionValidationRule />
 </Binding.ValidationRules>
 </Binding>
 </TextBox.Text>
 </TextBox>
```

The ValidationRules element of a binding enables you to specify the validation that the application should perform when the user enters data in this control. The ExceptionValidationRule element is a built-in rule that checks for any exceptions thrown by the application when the data in this control changes. If it detects any exceptions, it highlights the control so that the user can see there is a problem with the input.
