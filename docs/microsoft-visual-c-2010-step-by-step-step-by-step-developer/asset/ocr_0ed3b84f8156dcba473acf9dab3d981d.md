are converting back to a value of the appropriate type for the class. In this case, the ConvertBack method converts the data from a string (displayed in the Text property in the combo box) to the corresponding Title value.

+   5. On the Build menu, click Build Solution. Verify that the solution compiles correctly, and correct any errors and rebuild the solution if necessary.

> Bind the combo box and slider controls on the form to the properties in the TicketOrder class.

+   1. Return to the Design View window displaying the TicketForm.xaml file.

+   2. In the XAML pane, add a PrivilegeLevelConverter object as a resource to the window, and specify a key value of privilegeLevelConverter, as shown in bold type here:

```
<Window.Resources>
    <ticketOrder:TicketOrder x:Key="orderData" />
    <ticketOrder:PrivilegeLevelConverter x:Key="privilegeLevelConverter" />
</Window.Resources>
```

+   3. Locate the definition of the privilegelevel combo box control, and style the control by using the errorStyle style. After the list of combo box items, add the XAML code shown next in bold type to bind the Text property of the combo box to the Title property in the orderData object, specifying the titleConverter resource as the object providing the converter methods:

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

+   4. Modify the definition for the numberOfTickets slider control. Apply the errorStyle style, and bind the Value property to the NumberOfTickets property of the orderData object, as shown here in bold type:

```
<Slider Style="{StaticResource errorStyle}" Height="22"
    HorizontalAlignment="Left" Margin="156,171,0,0", Name="numberOfTickets"
    VerticalAlignment="Top" Width="205" SmallChange="1"
    TickPlacement="BottomRight" Maximum="10" IsSnapToTickEnabled="True" >
    <Slider.Value>
        <Binding Source="{StaticResource orderData}" Path="NumberOfTickets">
            <Binding.ValidationRules>
```