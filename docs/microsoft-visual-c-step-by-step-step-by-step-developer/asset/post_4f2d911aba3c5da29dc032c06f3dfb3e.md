

- 6. In Solution Explorer, in the Customers project, double-click the MainPage.xaml file to display the user interface for the application in the Design View window.

- 7. In the XAML pane, locate the markup for the id TextBox control. Modify the XAML markup that sets the Text property for this control as shown here in bold:

```
<TextBox Grid.Row="1" Grid.Column="1" x:Name="id" ... Text="{Binding CustomerID}" ... />
```

The syntax Text="{Binding Path}" specifies that the value of the Text property will be provided by the value of the Path expression at runtime. In this case, Path is set to CustomerID, so the value held in the CustomerID expression will be displayed by this control. However, you need to provide a bit more information to indicate that CustomerID is actually a property of a Customer object. To do this, you set the DataContext property of the control, which you’ll do shortly.

- 8. Add the following binding expressions for each of the other text controls on the form. Apply data binding to the TextBox controls in the CustomersTabularView and customers ColumnView Grid controls, as shown in bold in the following code. (The ComboBox controls require slightly different handling, which you’ll address in the section “Using data binding with a ComboBox control” later in this chapter.)

```
<Grid x:Name="customersTabularView" ...>
...
<TextBox Grid.Row="1" Grid.Column="5" x:Name="firstName" ... Text="{Binding FirstName}" ... />
<TextBox Grid.Row="1" Grid.Column="7" x:Name="lastName" ... Text="{Binding LastName}" ... />
...
<TextBox Grid.Row="3" Grid.Column="3" Grid.ColumnSpan="5" x:Name="email" ... Text="{Binding EmailAddress}" ... />
...
<TextBox Grid.Row="5" Grid.Column="3" Grid.ColumnSpan="3" x:Name="phone" ... Text="{Binding Phone}" ... />
...
<Grid x:Name="customersColumnarView" Margin="10,20,10,20" Visibility="Collapsed">
...
<TextBox Grid.Row="0" Grid.Column="1" x:Name="cid" ... Text="{Binding CustomerID}" ... />
<TextBox Grid.Row="2" Grid.Column="1" x:Name="firstName" ... Text="{Binding FirstName}" ... />
<TextBox Grid.Row="3" Grid.Column="1" x:Name="lastName" ... Text="{Binding LastName}" ... />
...
<TextBox Grid.Row="4" Grid.Column="1" x:Name="cEmail" ... Text="{Binding EmailAddress}" ... />
...
<TextBox Grid.Row="5" Grid.Column="1" x:Name="cPhone" ... Text="{Binding Phone}" ... />
...
</Grid>
```

Notice how the same binding expression can be used with more than one control. For example, the expression {Binding Customer} is referenced by the Id and Cid TextBox controls, which causes both controls to display the same data.

- 9. In Solution Explorer, expand the MainPage.xaml file, and then double-click the MainPage.xaml.cs file to display the code for the MainPage.xaml form in the Code and Text Editor window.

- 10. Add the statement shown in bold to the MainPage constructor:

```
public MainPage()
{
    this.InitializeComponent();
    Customer customer = new Customer
    {
        CustomerID = 1,
        Title = "Mr.",
        FirstName = "John",
        LastName = "Sharp",
        EmailAddress = "john@contoso.com",
        Phone = "111-1111"
    };
}
```

This code creates a new instance of the Customer class and populates it with some sample data.

- 11. After the code that creates the new Customer object, add the following statement shown in bold:

```
Customer customer = new Customer
{
    ...
};
this.DataContext = customer;
```

This statement specifies the object to which controls on the MainPage form should bind. In each of the controls, the XAML markup Text="{Binding Path}" will be resolved against this object. For example, the Id TextBox and Cid TextBox controls both specify Text="{Binding CustomerID}", so they will display the value found in the CustomerID property of the Customer object that the form is bound to.

> Note In this example, you’ve set the DataContext property of the form, so the same data binding automatically applies to all the controls on the form. You can also set the DataContext property for individual controls if you need to bind specific controls to different objects.

- 12. On the **Debug** menu, select **Start Debugging** to build and run the app.

Verify that the form occupies the full screen and displays the details for the customer John Sharp, as shown in the following image:

![](img/9e8943a8ec32fe260d556824a524bdf0_718_0.png)

- 13. Resize the app window to display it in the narrow view. Verify that it displays the same data, as illustrated here:

![](img/9e8943a8ec32fe260d556824a524bdf0_718_1.png)

The controls displayed in the narrow view are bound to the same data as the controls displayed in the full-screen view.

- 14. In the narrow view, change the email address to john@treyresearch.com.

- 15. Expand the app window to switch to the wide view. Notice that the email address displayed in this view has not changed.

- 16. Return to Visual Studio and stop debugging.

- 17. In Visual Studio, display the code for the Customer class in the Code and Text Editor window and set a breakpoint in the set property accessor for the EmailAddress property.

- 18. On the Debug menu, select Start Debugging to build and run the application again.

- 19. When the debugger reaches the breakpoint for the first time, press F5 to continue running the app.

- 20. When the UI for the Customers app appears, resize the application window to display the narrow view and change the email address to john@treyresearch.com.

- 21. Expand the app window back to the wide view.

The debugger doesn’t reach the breakpoint in the set accessor for the EmailAddress property. The updated value is not written back to the Customer object when the email TextBox loses the focus.

- 22. Return to Visual Studio and stop debugging.

- 23. Remove the breakpoint in the set accessor of the EmailAddress property in the Customer class.

## Modifying data by using data binding

In the previous exercise, you saw how easily data in an object can be displayed by using data binding. However, data binding is a one-way operation by default, and any changes you make to the displayed data are not copied back to the data source. In the exercise, you saw this when you changed the email address displayed in the narrow view; when you switched back to the wide view, the data had not changed.

You can implement bidirectional data binding by modifying the Mode parameter of the Binding specification in the XAML markup for a control. The Mode parameter indicates whether data binding is one-way or two-way. This is what you’ll do next.

- 1. Display the MainPage.xaml file in the Design View window and modify the XAML markup for each of the TextBox controls as shown in bold in the following code:

```
<Grid x:Name="customersTabularView" ...>
    ...
    <TextBox Grid.Row="1" Grid.Column="1" x:Name="id" ...
        Text="{Binding CustomerID, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="1" Grid.Column="5" x:Name="firstName" ...
        Text="{Binding FirstName, Mode=TwoWay}" .../>
    <TextBox Grid.Row="1" Grid.Column="7" x:Name="lastName" ...
        Text="{Binding LastName, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="3" Grid.Column="3" Grid.ColumnSpan="5"
        x:Name="email" ... Text="{Binding EmailAddress, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="5" Grid.Column="3" Grid.ColumnSpan="3"
        x:Name="phone" ... Text="{Binding Phone, Mode=TwoWay}" .../>
</Grid>
<Grid x:Name="customersColumnarView" Margin="10,20,10,20" ...>
    ...
    <TextBox Grid.Row="0" Grid.Column="1" x:Name="cid" ...
        Text="{Binding CustomerID, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="2" Grid.Column="1" x:Name="cfirstName" ...
        Text="{Binding FirstName, Mode=TwoWay}" .../>
    <TextBox Grid.Row="3" Grid.Column="1" x:Name="clastName" ...
        Text="{Binding LastName, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="4" Grid.Column="1" x:Name="cEmail" ...
        Text="{Binding EmailAddress, Mode=TwoWay}" .../>
    ...
    <TextBox Grid.Row="5" Grid.Column="1" x:Name="cPhone" ...
        Text="{Binding Phone, Mode=TwoWay}" .../>
</Grid>
```

The Mode parameter to the Binding specification indicates whether data binding is one-way (the default) or two-way. Setting Mode to TwoWay causes any changes made by the user to be passed back to the object that a control is bound to.

- 2. On the Debug menu, select Start Debugging to build and run the app again.

- 3. With the app in the wide view, change the email address to john@treyresearch.com, and then resize the window to display the app in the narrow view.

Despite the change in the data binding to two-way mode, the email address displayed in the narrow view hasn't been updated; it's still john@contoso.com.

- 4. Return to Visual Studio and stop debugging.

