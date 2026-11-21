
| Control | Property | Value |
| :--- | :--- | :--- |
| comboBox1 | Name | suppliersList |
| | Height | 23 |
| | Width | Auto |
| | Margin | 40,16,42,0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Stretch |
| listView1 | Name | productsList |
| | Height | Auto |
| | Width | Auto |
| | Margin | 40,44,40,60 |
| | VerticalAlignment | Stretch |
| | HorizontalAlignment | Stretch |
| button1 | Name | saveChanges |
| | Content | Save Changes |
| | IsEnabled | False (clear the check box) |
| | Height | 23 |
| | Width | 90 |
| | Margin | 40,0,0,10 |
| | VerticalAlignment | Bottom |
| | HorizontalAlignment | Left |

The Supplier Information form should look like this in the Design View window:

![](img/d9ef2aad03011fc9c19e1bfdac39751d_605_0.png)

- 7. In the XAML pane, add the Window.Resources element shown next in bold type to the Window element, above the Grid element:

```
<Window x:Class="Suppliers.SupplierInfo"
    ...>
    <Window.Resources>
        <DataTemplate x:Key="SuppliersTemplate">
            <StackPanel Orientation="Horizontal">
                <TextBlock Text="{Binding Path=SupplierID}" />
                <TextBlock Text=" : " />
                <TextBlock Text="{Binding Path=CompanyName}" />
                <TextBlock Text=" : " />
                <TextBlock Text="{Binding Path=ContactName}" />
            </StackPanel>
        </DataTemplate>
    </Window.Resources>
    <Grid.Resources>
        ...
    </Grid>
</Window>
```

You can use a DataTemplate to specify how to display data in a control. You will apply this template to the suppliersList combo box in the next step. This template contains five TextBlock controls organized horizontally by using a StackPanel. The first, third, and fifth TextBlock controls will display the data in the SupplierID, CompanyName, and ContactName properties, respectively, of the Supplier entity object to which you will bind later. The other TextBlock controls just display a “:” separator.

- 8. In the XAML pane, modify the definition of the suppliersList combo box and specify the IsSynchronizedWithCurrentItem, ItemsSource, and ItemTemplate properties, as shown next in bold type:

```
<ComboBox ... Name="suppliersList" IsSynchronizedWithCurrentItem="True"
    ItemsSource="{Binding}" ItemTemplate="{StaticResource SuppliersTemplate}" />
```

> Tip If you prefer, you can also set these properties by using the Properties window for the suppliersList combo box.

You will display the data for each supplier in the suppliersList control. Recall from Chapter 25 that LINQ to SQL used Table<T> collection classes to hold the rows for a table. The Entity Framework follows a similar approach, but it holds the rows in an ObjectSet<T> collection class. Setting the IsSynchronizedWithCurrentItem property ensures that the SelectedItem property of the control is kept synchronized with the current item in the collection. If you don’t set this property to True, when the application starts up and establishes the binding with the collection, the combo box will not automatically display the first item in this collection.

ItemsSource currently has an empty binding. In Chapter 24, you defined an instance of a class as a static resource and specified that resource as the binding source. If you do not specify a binding source, WPF binds to an object specified in the DataContext property of the control. (Do not confuse the DataContext property of a control with a DataContext object used by LINQ to SQL to communicate with a database; it is unfortunate that they happen to have the same name.) You will set the DataContext property of the control to an ObjectSet<Supplier> collection object in code.

The ItemTemplate property specifies the template to use to display data retrieved from the binding source. In this case, the suppliersList control will display the SupplierID, CompanyName, and ContactName fields from the binding source.

- 9. Modify the definition of the productsList ListView, and specify the IsSynchronizedWithCurrentItem and ItemsSource properties:

```
<ListView ... Name="productsList" IsSynchronizedWithCurrentItem="True" ItemsSource="{Binding}" />
```

The Supplier entity class contains an EntityCollection<Product> property that references the products the supplier can provide. (The EntityCollection<T> class is very similar to the EntitySet<T> class in LINQ to SQL.) You will set the DataContext property of the productsList control to the Products property of the currently selected Supplier object in code. In a later exercise, you will also provide functionality enabling the user to add and remove products. This code will modify the list of products acting as the binding source. Setting the IsSynchronizedWithCurrentItem property to True ensures that the newly created product is selected in the list when the user adds a new one or that an existing item is selected if the user deletes one. (If you set this property to False, when you delete a product, no item in the list will be selected afterwards, which can cause problems in your application if your code attempts to access the currently selected item.)

- 10. Add the ListView.View child element shown next in bold type, which contains a GridView and column definitions, to the productsList control. Be sure to replace the closing delimiter (>) of the ListView element with an ordinary delimiter (>) and add a terminating </ListView> element.

```
<ListView ... Name="productsList" ...>
    <ListView.View>
        <GridView>
            <GridView.Columns>
                <GridViewColumn Width="75" Header="Product ID">
                    <DisplayMemberBinding="{Binding Path=ProductID}" />
                </GridViewColumn>
                <GridViewColumn Width="225" Header="Name">
                    <DisplayMemberBinding="{Binding Path=ProductName}" />
                </GridViewColumn>
                <GridViewColumn Width="135" Header="Quantity Per Unit">
                    <DisplayMemberBinding="{Binding Path=QuantityPerUnit}" />
                </GridViewColumn>
                <GridViewColumn Width="75" Header="Unit Price">
                    <DisplayMemberBinding="{Binding Path=UnitPrice}" />
                </GridViewColumn>
            </GridView.Columns>
        </GridView>
    </ListView.View>
</ListView>
```

You can make a ListView control display data in various formats by setting the View property. This Extensible Application Markup Language (XAML) code uses a GridView component. A GridView displays data in a tabular format; each row in the table has a fixed set of columns defined by the GridViewColumn properties. Each column has its own header that displays the name of the column. The DisplayMemberBinding property of each column specifies the data that the column should display from the binding source.

The data for the UnitPrice column is a Decimal property in the Product entity class. WPF will convert this information to a string and apply a default numeric format. Ideally, the data in this column should be displayed as a currency value. You can reformat the data in a GridView column by creating a converter class. You first encountered converter classes in Chapter 24 when converting an enumeration to a string. This time, the converter class will convert a decimal? value to a string containing a representation of a currency value.

- 11. Switch to the Code and Text Editor window displaying the SupplierInfo.xaml.cs file. Add the PriceConverter class shown next to this file, after the SupplierInfo class:

```
[ValueConversion(typeof(string), typeof(Decimal))]
class PriceConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter,
        System.Globalization.CultureInfo culture)
    {
        if (value != null)
            return String.Format("{0:C}", value);
        else
            return "";
    }

    public object ConvertBack(object value, Type targetType, object parameter,
        System.Globalization.CultureInfo culture)
    {
        throw new NotImplementedException();
    }
}
```

The Convert method calls the String.Format method to create a string that uses the local currency format of your computer. The user will not actually modify the unit price in the list view, so there is no need to implement the ConvertBack method to convert a string back to a Decimal value.

- 12. Return to the Design View window displaying the SupplierInfo.xaml file. Add the following XML namespace declaration to the Window element, and define an instance of the PriceConverter class as a Window resource, as shown next in bold type:

```
<Window x:Class="Suppliers.SupplierInfo"
    ...
    xmlns:app="clr-namespace:Suppliers"
    ...>
<Window.Resources>
    <app:PriceConverter x:Key="priceConverter" />
```
