```
```xml
<Window.Resources>
    <my:AdventureWorksPurchasingDataSet
        x:Key=" adventureWorksPurchasingDataSet"
    />
    <CollectionViewSource
        x:Key="purchaseOrderHeaderViewSource"
        Path=PurchaseOrderHeader, Source="{Binding
        Source=
        {StaticResource adventureWorksPurchasingDataSet}" />
    </Window.Resources>
    <Grid DataContext="{StaticResource purchaseOrderHeaderViewSource}">
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="150" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>
        <ListBox Grid.Column="0" Margin="5"
            X:Name="listBoxPurchaseOrders"
            VerticalAlignment="Stretch"
            DisplayMemberPath="PurchaseOrderID"
            ItemsSource="{Binding}"
        />
    </Grid>
</Window>
```
```

If we run the application at this stage, we see that we have a list of all the purchase order IDs displayed in our list box (see Figure 13.43).

![](bbox=[0.19, 0.5, 0.81, 0.76])

FIGURE 13.43 A data bound drop-down within a DataGridView.

Now every time we select a purchase order ID in the list box, we want to see its line items in the right column of our window. This is another, easy drag-and-drop operation requiring no hand-coding on our part. Grab the PurchaseOrderDetail data source column that sits under the PurchaseOrderHeader data source, and drag it over into the rightmost column of our WPF window. (Figure 13.44 shows the result within our WPF designer of this drag-and-drop action.) This has the net effect of creating a DataGrid control bound to the PurchaseOrderDetail rows that