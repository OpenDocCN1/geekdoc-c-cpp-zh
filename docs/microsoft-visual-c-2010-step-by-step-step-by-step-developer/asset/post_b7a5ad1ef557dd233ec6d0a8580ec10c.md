
are converting back to a value of the appropriate type for the class. In this case, the ConvertBack method converts the data from a string (displayed in the Text property in the combo box) to the corresponding Title value.

- 5. On the Build menu, click Build Solution. Verify that the solution compiles correctly, and correct any errors and rebuild the solution if necessary.

> Bind the combo box and slider controls on the form to the properties in the TicketOrder class.

- 1. Return to the Design View window displaying the TicketForm.xaml file.

- 2. In the XAML pane, add a PrivilegeLevelConverter object as a resource to the window, and specify a key value of privilegeLevelConverter, as shown in bold type here:

```
<Window.Resources>
    <ticketOrder:TicketOrder x:Key="orderData" />
    <ticketOrder:PrivilegeLevelConverter x:Key="privilegeLevelConverter" />
</Window.Resources>
```

- 3. Locate the definition of the privilegeLevel combo box control, and style the control by using the errorStyle style. After the list of combo box items, add the XAML code shown next in bold type to bind the Text property of the combo box to the Title property in the orderData object, specifying the titleConverter resource as the object providing the converter methods:

```
<ComboBox Style="{StaticResource errorStyle}" ... Name="privilegeLevel" ...>
    <ComboBox.Text>
        <Binding Source="{StaticResource orderData}" Path="PrivilegeLevel"
            Converter="{StaticResource privilegeLevelConverter}">
            <Binding.ValidationRules>
                <ExceptionValidationRule />
            </Binding.ValidationRules>
        </Binding>
    </ComboBox.Text>
    ...
</ComboBox>
```

- 4. Modify the definition for the numberOfTickets slider control. Apply the errorStyle style, and bind the Value property to the NumberOfTickets property of the orderData object, as shown here in bold type:

```
<Slider Style="{StaticResource errorStyle}" Height="22"
    HorizontalAlignment="Left" Margin="156,171,0,0" Name="numberOfTickets"
    VerticalAlignment="Top" Width="205" SmallChange="1"
    TickPlacement="BottomRight" Maximum="10" IsSnapToTickEnabled="True" >
    <Slider.Value>
        <Binding Source="{StaticResource orderData}" Path="NumberOfTickets">
            <Binding.ValidationRules>
                <ExceptionValidationRule />
            </Binding.ValidationRules>
        </Binding>
    </Slider.Value>
</Slider>
</StackPanel>
```

- 5. On the View menu, click Code to switch to the Code and Text Editor window displaying the TicketForm.xaml.cs file.

- 6. Change the code in the purchaseTickets_Click method, as shown here in bold type:

```
private void purchaseTickets_Click(object sender, RoutedEventArgs e)
{
    Binding ticketOrderBinding =
        BindingOperations.GetBinding(privilegeLevel, ComboBox.TextProperty);
    TicketOrder ticketOrder = ticketOrderBinding.Source as TicketOrder;
    MessageBox.Show(ticketOrder.ToString(), "Purchased");
}
```

This code displays the details of the order in the message box. (It still does not actually save the ticket order anywhere.) The static GetBinding method of the BindingOperations class returns a reference to the object to which the specified property is bound. In this case, the GetBinding method retrieves the object bound to the Text property of the title combo box. This should be the same object referred to by the orderData resource. In fact, the code could have queried any of the bound properties of the eventList, customerReference, privilegeLevel, or numberOfTickets controls to retrieve the same reference. The reference is returned as a Binding object. The code then casts this Binding object into a TicketOrder object before displaying its details.

You can now run the application again and see how the validation performs.

## Run the application, and test the validation

- 1. On the Debug menu, click Start Without Debugging to build and run the application.

- 2. In the Privilege Level combo box, click Premium.

- 3. Set the Tickets slider to 5.

The CheckPrivilegeAndNumberOfTickets method in the TicketOrder class generates an exception because the privilege level and the number of tickets do not match. The Tickets slider is highlighted with a red border. Rest the mouse pointer on the Tickets slider, and verify that the ScreenTip text "Too many tickets for this privilege level" appears.

- 4. In the Privilege Level combo box, click Executive.

Although the privilege level is now sufficient to enable the customer to order 5 tickets, the slider remains highlighted.

- 5. Set the Tickets slider to 6.

Verify that the red highlighting disappears. The validation occurs only when you change the value in a control, not when you change the value of a different control.

- 6. In the Privilege Level combo box, click Standard.

The combo box is highlighted. If you hover the mouse cursor over the combo box, it should display the message “Privilege level too low for this number of tickets.”

- 7. Set the Tickets slider to 5.

The slider control is now also highlighted.

- 8. On the File menu, click Purchase.

A message box appears, displaying the privilege level (Standard) and the number of tickets (5) for the order. Additionally, the event and customer reference are both blank. Although the form contains erroneous and missing data, you can still make the purchase!

- 9. Click OK, and then type C1234 in the customerReference text box, but do not click away from this text box.

- 10. On the File menu, click Purchase again.

The message box does not include the customer reference. This happens because the customerReference text box on the form has not lost the focus. Remember from earlier that data binding validation for a text box occurs only when the user clicks another control on the form. The same applies to the data itself; by default, it is copied to the orderDetails object only when the text box loses the focus. In fact, it is the act of copying the data from the form to the orderDetails object that triggers the validation.

- 11. Click OK, and then click the Event combo box and select Little Mudford Festival.

- 12. On the File menu, click Purchase.

This time, the message box displays all the details from the form.

- 13. Click OK, close the application, and return to Visual Studio 2010.

You can see from this exercise that although the validation successfully cross-checks the Privilege Level and Tickets controls, there is still more work to be done before the application is usable.

## Changing the Point at Which Validation Occurs

The issues with the application are that the validation is performed at the wrong time, is inconsistently applied, and does not actually prevent the user from providing inconsistent data. You just need an alternative approach to handling the validation. The solution is to check the user’s input only when the user attempts to make the purchase. This way, you can ensure the user has finished entering all the data and that it is consistent. If there are any problems, you can display an error message and prevent the data from being used until the problems have been corrected. In the following exercise, you will modify the application to postpone validation until the user attempts to purchase tickets.

## Validate data explicitly

- 1. Return to the Design View window displaying TicketForm.xaml. In the XAML pane, modify the binding for the privilegeLevel combo box and set the UpdateSourceTrigger property to “Explicit”, as shown in bold type here:

```
<ComboBox ... Name="privilegeLevel" ... >
    ...
    <ComboBox.Text>
        <Binding Source="{StaticResource orderData}" Path="PrivilegeLevel"
                 Converter="{StaticResource privilegeLevelConverter}"
                 UpdateSourceTrigger="Explicit" >
        </Binding>
    </ComboBox.Text>
</ComboBox>
```

The UpdateSourceTrigger property governs when the information entered by the user is sent back to the underlying TicketOrder object and validated. Setting this property to “Explicit” postpones this synchronization until your application explicitly performs it by using code.

- 2. Modify the bindings for the eventList, customerReference, and numberOfTickets controls to set the UpdateSourceTrigger property to “Explicit”:

```
<ComboBox ... Name="eventList" ... >
    <ComboBox.Text>
        <Binding Source="{StaticResource orderData}" Path="EventName"
                 UpdateSourceTrigger="Explicit" >
        </Binding>
    </ComboBox.Text>
</ComboBox>
...
<TextBox ... Name="customerReference" ... >
    <TextBox.Text>
        <Binding Source="{StaticResource orderData}" Path="CustomerReference"
                 UpdateSourceTrigger="Explicit" >
        </Binding>
    </TextBox.Text>
</TextBox>
...
<Slider ... Name="numberOfTickets" ... >
    <Slider.Value>
        <Binding Source="{StaticResource orderData}" Path="NumberOfTickets"
                 UpdateSourceTrigger="Explicit" >
```
