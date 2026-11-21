
![](img/57f8685d8b653269d84a489497e4dd61_262_0.png)

Figure 8-15 Controls bound via a data source

This is another reason it's important to be able to read the XAML for a window, so you can see how objects like this are added and configure them if you need to. In our case, we need to know the name of the CollectionViewSource, which is orderViewSource. We need to add an Order object to the CollectionViewSource so that the controls that are bound to it have a place to save data that the user enters. Press F7 to see the code that VS added to the Window Loaded event handler, as follows:

```
C#:
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    System.Windows.Data.CollectionViewSource
    orderViewSource =
    (System.Windows.Data.CollectionViewSource)
    (this.FindResource("orderViewSource"));
    // Load data by setting the
    // CollectionViewSource.Source property:
    // orderViewSource.Source = [generic data source]
}
```

```
VB:
Private Sub Window_Loaded(
    ByVal sender As System.Object,
    ByVal e As System.Windows.RoutedEventArgs) Handles MyBase.Loaded

    Dim OrderViewSource As System.Windows.Data.CollectionViewSource
        = CType(Me.FindResource("OrderViewSource"),
        System.Windows.Data.CollectionViewSource)
    'Load data by setting the CollectionViewSource.Source property:
    'OrderViewSource.Source = [generic data source]
End Sub
```

The preceding skeleton code gives a reference to OrderViewSource, but that's all. The commented portion of the code suggests how you might populate that control. However, we aren't interested in populating OrderViewSource with data because the purpose of this screen is to insert a new record. Instead, the proper approach is to bind an empty object. Later, you'll see how to pull the data from that object after the user fills in the form and clicks on the Save button. In addition to assigning a blank Order object to OrderViewSource, we need to populate the ComboBox that holds the list of customers and their IDs. The following code is a revision to the Window_Loaded event handler that assigns a blank Order object to the OrderViewSource and binds customers to the ComboBox holding customers:

```
C#:
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    var orderViewSource =
        FindResource("orderViewSource") as CollectionViewSource;
    orderViewSource.Source =
        new List<Order>
        {
            new Order
            {
                OrderDate = DateTime.Now
            }
        };

    customerIDComboBox.ItemsSource =
        from cust in new MyShopDataContext().Customers
        select cust;
}
```

```
VB:
Private Sub Window_Loaded(
    ByVal sender As System.Object,
    ByVal e As System.Windows.RoutedEventArgs) Handles MyBase.Loaded
Dim OrderViewSource As CollectionViewSource =
    CType(FindResource("OrderViewSource"), CollectionViewSource)
OrderViewSource.Source =
    New List(Of Order) From
    {
        New Order With
        {
            .OrderDate = DateTime.Now
        }
    }
CustomerIDComboBox.ItemsSource =
    From cust In New MyShopDataContext().Customers
End Sub
```

The previous re-write of Window_Loaded accomplishes two things: assigning an order to orderViewSource and populating customerIDComboBox with customers. The Order object assigned to the Source property of orderViewSource is empty, except assigning today’s date to OrderDate, demonstrating how you can set default values. When the user fills out the form on the page, WPF will populate this Order with data because it is data bound, through orderViewSource, to the controls on the screen. This section showed you how the data is assigned to the controls, but some controls require even more attention to ensure they display the data correctly. The next section expands upon what you must do to get the ComboBox to work.

## Configuring a ComboBox

A couple of the particularly more complex controls to configure are ComboBox and ListBox. The reason is that they have a few different properties that must be set to ensure that whatever is selected can be read and correctly referenced back to the original data source. This section doesn’t try to teach you about WPF binding because there are entire books with multiple chapters related to the subject. Instead, you’ll learn an essential skill for helping you figure out how to set the right properties on a ComboBox control. In so doing, you’ll get a better feel for the features of VS that help you perform the task of setting up controls.

The previous example assigns the results of a LINQ query for Customer objects to the customerIDComboBox, but this is only the first step to getting the combo box to work properly; you must specify which property of Customer must display, which property of Customer maps to Order, and which property of Order to bind the selected item to. To do this binding, open the NewOrder.xaml file in the Designer, select the combo box, and set the properties as specified in Table 8-2.

The following XAML shows the results of the settings you should make in the Properties window, based on Table 8-2:

```
<ComboBox DisplayMemberPath="Name"
    SelectedValuePath="CustomerID"
    SelectedValue="{Binding CustomerID}"
    Grid.Column="1" Grid.Row="1"
    Height="23" HorizontalAlignment="Left"
    Margin="3" Name="customerIDComboBox"
    VerticalAlignment="Center" Width="120">
</ComboBox>
```

DisplayMemberPath and SelectedValuePath are names of the properties from the Customer objects bound to the ComboBox. However, the SelectedValue syntax uses a binding expression, where Path identifies the property of the Order that will be assigned to with SelectedValuePath. The binding for SelectedValue is based on the Order object that was assigned to the Source property of the orderViewSource in Window_Loaded. Coming full circle, the orderViewSource is what the default binding of the containing Grid layout is based on; it was set when dragging and dropping the Order data source onto the Design surface.

Now you have an input form that displays data, allowing the user to enter new order information. After the user fills in the form, you need to save the data, which is discussed next.

## Reading and Saving Data

Next, you'll want to save the order when a user clicks Save. To do this, add a Button control to the form, set its Content property to Save, and set its Name property to SaveButton, which you learned how to do earlier in this chapter. Then double-click Save to create a Click event handler like this:

```
C#:
private void SaveButton_Click(object sender, RoutedEventArgs e)
{
    CollectionViewSource orderViewSource =
    FindResource("orderViewSource") as CollectionViewSource;

    List<Order> ordList =
    orderViewSource.Source as List<Order>;
    Order ord = ordList.FirstOrDefault();

    var ctx = new MyShopDataContext();
    ctx.Orders.InsertOnSubmit(ord);
    ctx.SubmitChanges();

    MessageBox.Show("Order Saved!");
}
```

```
VB:
Private Sub SaveButton_Click(
    ByVal sender As System.Object,
    ByVal e As System.Windows.RoutedEventArgs)
    Handles SaveButton.Click

    Dim OrderViewSource As CollectionViewSource =
    CType(FindResource("OrderViewSource"), CollectionViewSource)
```
