
...</Binding>
</Slider.Value>
</Slider>

### 3. Display the TicketForm.xaml.cs file in the Code and Text Editor window. In the purchaseTickets_Click method, add the statements shown next in bold type to the start of the method:

```
private void purchaseTickets_Click(object sender, RoutedEventArgs e)
{
    BindingExpression eventBe =
    eventList.GetBindingExpression(ComboBox.TextProperty);
    BindingExpression customerReferenceBe =
    customerReference.GetBindingExpression(TextBox.TextProperty);
    BindingExpression privilegeLevelBe =
    privilegeLevel.GetBindingExpression(ComboBox.TextProperty);
    BindingExpression numberOfTicketsBe =
    numberOfTickets.GetBindingExpression(Slider.ValueProperty);
}
```

These statements create BindingExpression objects for each of the four controls with binding validation rules. You will use these objects in the next step to propagate the values on the form to the TicketOrder object and trigger the validation rules.

### 4. Add the statements shown next in bold type to the purchaseTickets_Click method after the code you added in the preceding step:

```
private void purchaseTickets_Click(object sender, RoutedEventArgs e)
{
    ...
    eventBe.UpdateSource();
    customerReferenceBe.UpdateSource();
    privilegeLevelBe.UpdateSource();
    numberOfTicketsBe.UpdateSource();
    ...}
```

The UpdateSource method of the BindingExpression class synchronizes data in an object with the controls that reference the object through bindings. It sends the values in the bound properties of controls on the form back to the TicketOrder object. When this occurs, the data is also validated.

The statements you added in the step update the properties in the TicketOrder object with the values entered by the user on the form, and they validate the data as they do so. The BindingExpression class provides a property called HasError that indicates whether the UpdateSource method was successful or whether it caused an exception.

### 5. Add the code shown next in bold type to the purchaseTickets_Click method to test the HasError property of each BindingExpression object and display a message if the validation fails. Move the original code that displays the customer details to the else part of the if statement.

```
private void purchaseTickets_Click(object sender, RoutedEventArgs e)
{
    ...
    if (eventLevel.HasError || customerReference.HasError ||
        privilegeLevel.HasError || numberOfTickets.HasError)
    {
        MessageBox.Show("Please correct errors", "Purchase aborted");
    }
    else
    {
        Binding ticketOrderBinding =
            BindingOperations.GetBinding(privilegeLevel, ComboBox.TextProperty);
        TicketOrder ticketOrder = ticketOrderBinding.Source as TicketOrder;
        MessageBox.Show(ticketOrder.ToString(), "Purchased");
    }
}
```

### Test the application again

- 1. On the Debug menu, click Start Without Debugging to build and run the application.

- 2. When the Ticket Orders form appears, on the File menu, click Purchase.
  Verify that the Purchase aborted message box appears with the text "Please correct errors" and that the Event, Customer Reference, and Tickets controls are highlighted.

  > Note The Privilege Level is not highlighted because it defaults to Standard, as described earlier in this chapter.

- 3. Click OK and return to the Ticket Orders form. Hover the mouse cursor over each highlighted control in turn, and verify that the messages thrown by the ApplicationException exception for each property in the underlying TicketOrder object appear as ToolTips.

- 4. In the Event combo box, select Little Mudford Festival. In the Customer Reference text box, type C1234. In the Privilege Level combo box, select Premium. Set the Tickets slider to 8, and then on the File menu click Purchase.
  Verify that the Purchase aborted message box appears again, but that this time only the Tickets slider is highlighted.

- 5. Click OK, and hover the mouse cursor over the Tickets control.
  Verify that the ToolTip displays the message "Too many tickets for this privilege level".

- 6. In the Privilege Level combo box, select Premium Executive, and then on the File menu click Purchase.

  Verify that a Purchased message box now appears displaying the text "Event: Little Mudford Festival Customer: C1234 Privilege: PremiumExecutive Tickets: 8" and that none of the controls on the form are highlighted. The data is now complete and consistent.

- 7. Experiment with other combinations of values, and verify that the validation works as expected. When you have finished, close the form and return to Visual Studio.

In this chapter, you saw how to perform basic validation by using the default exception validation rule processing provided by using data binding. You learned how to define your own custom validation rules if you want to perform more complex checks.

- If you want to continue to the next chapter
  - Keep Visual Studio 2010 running, and turn to Chapter 25.

- If you want to exit Visual Studio 2010 now
  - On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

### Chapter 24 Quick Reference

| To | Do this |
|---|---|
| Use data binding to bind a property of a control on a form to a property of another control on the same form | In the XAML code for the property of the control, create a binding. Reference the control containing the property to bind to by using the ElementName tag, and the property to bind to by using the Path tag. For example:<br><TextBox ...><br>    <TextBox.Text><br>        <Binding ElementName="numberOfTickets"<br>                 Path="Value" /><br>    </TextBox.Text><br></TextBox> |
| Use data binding to bind a property of a control on a form to a property of an object | In the XAML code for the property of the control, specify a binding source identifying the object and the name of the property in the object to bind to. For example:<br><TextBox ...><br>    <TextBox.Text><br>        <Binding Source="{StaticResource orderData}"<br>                 Path="ForeName" /><br>    </TextBox.Text><br></TextBox> |
| Enable a data binding to validate data entered by the user | Specify the Binding.ValidationRules element as part of the binding. For example:<br><Binding Source="{StaticResource orderData}"<br>Path="Forename" ><br><Binding.ValidationRules><br><ExceptionValidationRule/><br></Binding.ValidationRules><br></Binding> |
| Display error information in a nonintrusive manner | Define a style that detects a change to the Validation.HasError property of the control, and then set the ToolTip property of the control to the message returned by the exception. Apply this style to all controls that require validation. For example:<br><Style x:Key="errorStyle" TargetType="Control"><br><Style.Triggers><br><Trigger Property="Validation.HasError"<br>Value="True"><br><Setter Property="ToolTip"<br>Value="{Binding RelativeSource=<br>{x:Static RelativeSource.Self},<br>Path=(Validation.Errors)[0].ErrorContent}" /><br></Trigger><br></Style.Triggers><br></Style> |
| Validate all the controls on a form under programmatic control rather than when the user moves from control to control | In the XAML code for the binding, set the UpdateSourceTrigger property of the binding to 'Explicit' to defer validation until the application requests it. To validate the data for all controls, create a BindingExpression object for each bound property of each control and call the UpdateSource method. Examine the HasError property of each BindingExpression object. If this property is true, the validation failed. |

## Part V
### Managing Data

- In this part:
- Querying Information in a Database ........................ 535
- Displaying and Editing Data by Using the Entity Framework and Data Binding........................ 565

## Chapter 25
### Querying Information in a Database

After completing this chapter, you will be able to:

- Fetch and display data from a Microsoft SQL Server database by using Microsoft ADO.NET.
- Define entity classes for holding data retrieved from a database.
- Use LINQ to SQL to query a database and populate instances of entity classes.
- Create a custom DataContext class for accessing a database in a typesafe manner.

In Part IV of this book, “Building Windows Presentation Foundation Applications,” you learned how to use Microsoft Visual C# to build user interfaces and present and validate information. In Part V, you will learn about managing data by using the data access functionality available in Microsoft Visual Studio 2010 and the Microsoft .NET Framework. The chapters in this part of the book describe ADO.NET, a library of objects specifically designed to make it easy to write applications that use databases. In this chapter, you will also learn how to query data by using LINQ to SQL—extensions to LINQ based on ADO.NET that are designed for retrieving data from a database. In Chapter 26, “Displaying and Editing Data by Using the Entity Framework and Data Binding,” you will learn more about using ADO.NET and LINQ to SQL for updating data.

> **Important** To perform the exercises in this chapter, you must have installed Microsoft SQL Server 2008 Express. This software is available on the retail DVD with Microsoft Visual Studio 2010 and Visual C# 2010 Express and is installed by default.

> **Important** It is recommended that you use an account that has Administrator privileges to perform the exercises in this chapter and the remainder of this book.

### Querying a Database by Using ADO.NET

The ADO.NET class library contains a comprehensive framework for building applications that need to retrieve and update data held in a relational database. The model defined by ADO.NET is based on the notion of data providers. Each database management system (such as SQL Server, Oracle, IBM DB2, and so on) has its own data provider that implements an abstraction of the mechanisms for connecting to a database, issuing queries, and updating the data. By using these abstractions, you can write portable code that is independent of the
